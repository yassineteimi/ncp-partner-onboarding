# Inference with NVIDIA Dynamo

!!! success "Ran on the Paris L4, 2 December 2026"
    Dynamo v1.5.1 served Qwen3-0.6B on one L4, aggregated (prefill and decode on the same
    GPU): first token in 63 ms at the median, about 170 tokens/s per request. Disaggregated
    serving, KV-aware routing and the Planner are designed below, not run yet.

=== "In short"

    ### Why inference matters to a partner

    Training fills GPUs in large blocks for weeks. Inference is the steady business:
    every chat, search or agent call is a request that must answer fast. A partner that
    only rents GPU hours competes on price; a partner that serves **tokens** competes on
    latency, throughput and cost per token, and those depend on how the serving layer
    uses the GPUs.

    ### The problems Dynamo addresses

    | Problem | What goes wrong without it | What Dynamo does |
    |---|---|---|
    | **Prefill and decode fight on the same GPU** | Reading a long prompt (prefill) is compute-heavy; generating tokens one by one (decode) is memory-bandwidth-heavy. On one GPU, a long prompt stalls everyone's token stream | Runs them as separate worker pools (*disaggregated serving*), each sized and scaled on its own |
    | **The same prompt prefix is recomputed** | System prompts and multi-turn chats repeat the same opening; each worker rebuilds the same KV cache | A **KV-cache-aware router** sends a request to the worker that already holds its prefix |
    | **KV cache outgrows GPU memory** | Fewer concurrent sessions fit in HBM; old context is thrown away and recomputed | The **KV Block Manager** moves cache blocks down to CPU memory or storage and back |
    | **Moving KV cache between GPUs is slow** | Disaggregation only pays if prefill can hand its cache to decode quickly | **NIXL** transfers it over the fastest path: NVLink inside a server, RDMA between servers |
    | **Traffic changes all day** | Fixed pools either waste GPUs or miss latency targets | The **Planner** scales prefill and decode workers against latency targets |

    ### Architecture

    ```mermaid
    flowchart LR
      client["Client<br/>OpenAI-compatible API"] --> fe["Frontend<br/>HTTP, tokenisation"]
      fe --> router["Router<br/>KV-cache-aware"]
      router --> prefill["Prefill workers<br/>vLLM, SGLang or TRT-LLM"]
      router --> decode["Decode workers"]
      prefill -- "KV cache via NIXL<br/>NVLink or RDMA" --> decode
      decode --- kvbm["KV Block Manager<br/>GPU, CPU memory, storage"]
      planner["Planner<br/>scales the pools"] -.-> prefill
      planner -.-> decode
      subgraph k8s["On Kubernetes"]
        op["Dynamo operator<br/>DynamoGraphDeployment"]
        sched["KAI Scheduler, Grove<br/>gangs and topology"]
      end
      op -.-> fe
      op -.-> prefill
      op -.-> decode
      sched -.-> prefill
    ```

    - **One object describes the service.** A `DynamoGraphDeployment` lists the components
      (frontend, workers, prefill, decode, planner) and the operator creates the pods.
    - **Backend-agnostic.** The worker runs vLLM, SGLang or TensorRT-LLM; clients only see
      an OpenAI-compatible API, so existing applications work unchanged.
    - **Fits the platform already built.** Pods can be scheduled by KAI in a tenant's
      queue, and a component can carry a topology constraint, so prefill and decode land
      where NVLink or the fabric connects them.

    ### What it gives a partner like Nordhaven

    - **Sell inference, not only GPU hours:** a managed, OpenAI-compatible endpoint per
      tenant, on the same fleet, quotas and monitoring as training.
    - **More tokens per GPU, so a lower cost per token:** prefix reuse and disaggregation
      remove repeated and interfering work.
    - **Latency tiers:** separate prefill and decode pools, scaled against latency targets,
      let a partner sell different service levels.
    - **Use of the fabric it paid for:** KV cache moves over NVLink and RDMA, so the
      Spectrum-X or InfiniBand investment serves inference too.
    - **Mapped onto Nordhaven's pools:** aggregated serving of small models on the Paris
      L4s; disaggregated prefill and decode across the two NVLink-connected H200s in Finland.

    ### What ran (Paris L4, 2 December)

    | Check | Result |
    |---|---|
    | Deploy to ready | 4 min 55 s, 2 min 36 s of it pulling the 9.6 GB runtime image once |
    | Who scheduled it | KAI, in team-a's queue, like every GPU tenant |
    | Time to first token | 63 ms median one request at a time, 76 ms at four in parallel |
    | Generation speed | about 171 tokens/s per request alone, 167 each at four in parallel (about 670 in total) |
    | API | OpenAI-compatible: `/v1/models` lists `Qwen/Qwen3-0.6B` |

    ### In one sentence

    Dynamo turns GPUs into an inference service: it splits prompt reading from token
    generation, reuses and moves KV cache over NVLink and RDMA, and scales each part to
    latency targets, which lets a partner sell tokens at a lower cost per token instead
    of raw GPU hours.

=== "Run evidence"

    ### Setup

    - Dynamo v1.5.1: the `dynamo` Application installs the operator only, namespace-scoped
      to `team-a` so all eight webhooks stay out of other namespaces; its six CRDs are in
      Git, applied one wave earlier, server-side (the largest is 1.6 MB). The chart's own
      etcd, NATS, Grove and KAI stay off.
    - The model is a workload, applied during the run (`make dynamo-deploy`):
      Qwen3-0.6B, Dynamo's frontend and one vLLM worker, aggregated, both on the L4 so the
      runtime image is pulled once. The worker sets `schedulerName: kai-scheduler` and
      team-a's queue label itself; the operator's own KAI integration needs Grove.
    - Checked before the run: chart render, digests, webhook scope, the deployment against
      the v1beta1 CRD schema, a server-side dry run of the CRDs on Paris
      (`make dynamo-check DRY_RUN=server`).

    ### Results, Paris L4, 2 December (UTC)

    ```{ .sh .terminal }
    $ make dynamo-deploy
    ...
    ready_at=2026-12-02T22:00:27Z pods_ready=       2/       2
    ...
    == worker scheduling
    POD                                                    SCHEDULER           QUEUE    NODE
    qwen3-agg-frontend-6674cccb84-z9hwb                    default-scheduler   <none>   eu1-par-gpu-01
    qwen3-agg-vllmdecodeworker-7d23cbce-694c459786-65ksn   kai-scheduler       team-a   eu1-par-gpu-01
    ...
    ```

    Full output: [dynamo-deploy-20261202T215903Z.txt](https://github.com/yassineteimi/ncp-partner-onboarding/blob/main/docs/artifacts/inference/dynamo-deploy-20261202T215903Z.txt).
    The model service was applied at 21:55:32 ([first run](https://github.com/yassineteimi/ncp-partner-onboarding/blob/main/docs/artifacts/inference/dynamo-deploy-20261202T215531Z.txt)):
    4 min 55 s to both pods Ready. The second pod reused the image in 1 s.

    ```{ .sh .terminal }
    $ make dynamo-test
    ...
    == latency
    concurrency 1, 8 requests: time to first token p50 63 ms, max 138 ms; decode 171.4 tokens/s per request
    concurrency 4, 16 requests: time to first token p50 76 ms, max 164 ms; decode 167.2 tokens/s per request
    ...
    name, driver_version, memory.used [MiB], memory.total [MiB], utilization.gpu [%]
    NVIDIA L4, 595.91.07, 21594 MiB, 23034 MiB, 0 %
    ```

    Full output: [dynamo-test-20261202T220036Z.txt](https://github.com/yassineteimi/ncp-partner-onboarding/blob/main/docs/artifacts/inference/dynamo-test-20261202T220036Z.txt).
    The 21.6 GB in use is vLLM's preallocation for the KV cache, not the model's size.

    ### Issues met

    | Issue | Cause | Fix |
    |---|---|---|
    | First L4 refused at boot | Scaleway's L4 images now ship NVIDIA 595.91.07; the Paris bootstrap refused any driver ([log](https://github.com/yassineteimi/ncp-partner-onboarding/blob/main/docs/artifacts/par/l4-image-driver-20261202.txt)) | Paris takes the provider's driver, like Finland ([ADR 0002](adr/0002-driver-ownership.md)); the next L4 was schedulable 2 min 46 s after the order |
    | `dynamo-deploy` exited after applying | Its wait loop's `grep` returned 1 while no pod was ready, and `pipefail` ended the script | `|| true` on that count; the pods were unaffected |
    | Two CRDs OutOfSync in Argo CD | Client-side diff of 1 MB+ schemas against what the API server stores | Server-side diff on the `dynamo` Application |

    ### Limits

    - One L4, aggregated serving: no disaggregation, KV-aware routing, KV Block Manager or
      Planner yet; those need two or more GPUs and are the next step.
    - Latency was measured from a laptop through `kubectl port-forward`, so it includes
      that hop; tokens per second count streamed chunks, about one token each.
    - Qwen3-0.6B is a small model chosen to fit the L4; it shows the serving path, not
      large-model performance.
