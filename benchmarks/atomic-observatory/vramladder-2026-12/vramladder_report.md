# Atomic Observatory: Qwen4 on consumer hardware

**Publication track:** owner report / manual editorial review  
**Contributor:** Henkster72  
**Benchmark source:** Atomic Observatory, sanitized local benchmark records  
**Report date:** 2026-12-17  
**Source index SHA-256:** `ab4d6c1bccc746dddd834a8b53cd0e43416b10f272d13247dd5091cf13192b21`  
**Exported measurement rows:** 145

## Summary

Atomic Observatory has measured Qwen4-35B-A3B inference on two consumer systems, including an MSI MPG Trident A desktop with an RTX 3060 12 GB and a Zephyrus G14 laptop with an RTX 2060 Max-Q 6 GB. The MSI runs use a hybrid layout: the GPU holds active compute, some experts and Q8 KV; other expert weights and model data use system RAM. These are not GPU-only runs.

The MSI record set includes successful populated prompts through 260,083 tokens on a 262,144-token profile. Its strongest long-context rates are lower than short-context rates: the Swift GSQ-RCO IQ3_XXS retrieval run measured 884.3 prompt tokens/s and 30.2 generated tokens/s at 260,083 input tokens. It generated only 35 tokens in one run, so this is a long-context demonstration, not a sustained decode average.

The report also contains a matched, single-screen MTP comparison on original GSQ-RCO: at 4,096 input tokens and 256 generated tokens, MTP0 measured 79.4 tok/s and MTP3 measured 129.1 tok/s. That 1.63× difference is screening evidence only; it is not included in conventional performance ranges and does not establish equivalent answer quality.

## Hardware and active runtime

| System | Hardware at measurement | Notes |
|---|---|---|
| MSI MPG Trident A | Intel Core i5-12400F, 6 cores / 12 threads; RTX 3060 12 GiB; 64 GiB DDR4-3200; Debian 13; NVIDIA 550.163.01 / CUDA 12.4 | PCIe generation and negotiated link width were not recorded. |
| Zephyrus G14 | AMD Ryzen 9 4900HS, 8 cores / 16 threads; RTX 2060 Max-Q 6 GiB; 15 GiB RAM; RustingStrata Vulkan | Historical, separate system; not comparable to MSI. |

The live MSI runtime identity was checked on 2026-12-17: RustingStrata `1.8.2-dynamic-kv-qsa377-pr400`, commit `b3cf97ccb5f3e1d2c16cc3461d5fafd651e9805b`. The active profile declares 262,144 context capacity, Q8 GPU KV, dynamic KV growth, MTP1, six threads and 4,096-token chunks. The service health check returned `ok` during publication preparation. No service or inference settings were changed.

The current active production artifact is not the same GGUF as the Swift abliterated model in the historical matched performance rows below. Do not attribute those historical rates to the active production artifact.

## Comparative performance

All rates are measured tok/s from the listed local runs. They are separate workloads and are not averaged together. Prompt length, generated-token budget, engine, quantization and MTP settings differ unless the row says they are paired.

| Configuration and source | Populated input | Prompt tok/s | Decode tok/s | Output / repetitions | Evidence |
|---|---:|---:|---:|---|---|
| RustingStrata 1.5.2, Qwen4 Heretic Q4_K_M, MSI | 4,096 | 1,632.1 | 76.1 | 4,096 tokens; repetitions unavailable for this context row | BENCH-RS-152 |
| RustingStrata 1.5.2, Qwen4 Heretic Q4_K_M, MSI | 65,536 | 1,059.9 | 72.9 | 4,096 tokens; repetitions unavailable | BENCH-RS-152 |
| RustingStrata 1.5.2, Qwen4 Heretic Q4_K_M, MSI | 120,000 | 815.6 | 70.7 | 4,096 tokens; repetitions unavailable | BENCH-RS-152 |
| RustingStrata 1.7.0 main, same Heretic Q4_K_M, MTP0 | 4,096 | 1,726.1 | 76.2 | 512 tokens; 3 repetitions | BENCH-RS-170 |
| RustingStrata 1.7.0 main, same Heretic Q4_K_M, MTP0 | 32,768 | 1,380.2 | 74.0 | 512 tokens; 3 repetitions | BENCH-RS-170 |
| RustingStrata 1.8.1, original GSQ-RCO IQ3_XXS + Q8 PLE, MTP1 | 32,768 | 1,344.7 | 93.3 | 128 tokens; 2 repetitions | BENCH-RS-181 scoped screen |
| RustingStrata 1.8.2, original GSQ-RCO IQ3_XXS + Q8 PLE, calibrated MTP2 | 32,768 | 1,371.5 | 88.2 | 128 tokens; 2 repetitions | BENCH-RS-182 scoped screen; not promoted |
| RustingStrata 1.8.2, Swift abliterated GSQ-RCO IQ3_XXS, MTP1 | 30,091 | 1,315.8 | 82.5 | 35 tokens; one retrieval request | MODEL-EVAL-016 |
| RustingStrata 1.8.2, same Swift GGUF, MTP1 | 130,694 | 1,025.7 | 66.5 | 35 tokens; one retrieval request | MODEL-EVAL-016 |
| RustingStrata 1.8.2, same Swift GGUF, MTP1 | 260,083 | 884.3 | 30.2 | 35 tokens; one retrieval request; sampled VRAM 11,342 MiB | MODEL-EVAL-016, single run |

The v1.5.2-to-v1.7.0 Heretic comparison reported 4K prefill rising from 1,588.2 to 1,726.1 tok/s (+8.7%), while decode was effectively flat (76.4 to 76.2 tok/s). At 32K, prefill rose from 1,335.8 to 1,380.2 tok/s (+3.3%), while decode changed from 74.2 to 74.0 tok/s. Those rows used the same Q4_K_M model and MTP0, with three repetitions; they describe a prefill improvement, not a decode gain.

For Swift versus the paired original GSQ reference, 32K decode was 82.5 versus 79.2 tok/s, and 128K decode was 66.5 versus 68.2 tok/s. These are one-request 35-token retrieval measurements. The differences are small, not repeated performance estimates, and do not support a general claim that the Swift variant is faster.

## MTP and conventional decoding

BENCH-GSQ-MTP-001 compared the same original Qwen4 GSQ-RCO IQ3_XXS + Q8 PLE, RustingStrata 1.7.0 main, Q8 GPU KV, six threads and 4,096-token chunks. The uncalibrated 4K screen generated 256 tokens; its surviving record does not state repetitions.

| MTP heads | Decode tok/s | Draft acceptance | Status |
|---:|---:|---:|---|
| 0 | 79.4 | 0/0 | Screening only |
| 1 | 110.0 | 768/768 | Screening only |
| 2 | 122.3 | 1,020/1,020 | Screening only |
| 3 | 129.1 | 1,152/1,152 | Screening only |
| 4 | 117.7 | 1,224/1,224 | Screening only |

The 8K rows show the same ordering (79.1, 109.1, 121.7, 128.3 and 116.9 tok/s for MTP0–4). These short screening prompts appear favorable to drafting; acceptance counts must be interpreted in the context of that controlled workload. RustingStrata records MTP explicitly. The repochad-bench schema does not expose a dedicated MTP field, and speculative rows are excluded from VRAM Ladder's conventional ranges. The separate table follows the site's [RTX 5070 report format for runs with a drafter](https://vramladder.com/gpu/rtx-5070/qwen4-35b-a3b/), which identifies workload, draft model, decode speed, context and same-source baselines where available. Request a separate owner-report/review entry for these results.

## Long context and memory behavior

The following context capacities and successful populated prompts are different quantities:

| Evidence | Engine capacity | Successfully populated input | Measured result | Status |
|---|---:|---:|---|---|
| Qwen4 Heretic Q4_K_M context series | 131,072 | 4,096; 8,192; 16,384; 32,768; 65,536; 98,304; 120,000 | Decode 76.1; 75.8; 75.3; 74.2; 72.9; 71.6; 70.7 tok/s respectively | RustingStrata 1.5.2; 4,096-token generation; later context rows are descriptive |
| Original GSQ-RCO 1.8.2 candidate | 131,072 | 110,000 | Calibrated MTP2: 918.9 / 82.2 tok/s at 512 output; 930.6 / 95.6 at 4,096 output | Each finalist row one repetition |
| Original GSQ-RCO static Q8 KV | 262,144 | 249,964; separate 250,000-token acceptance | At 249,964: 805.1 prefill / 26.2 decode tok/s for a one-token `READY`; at 250,000: 812.0 / 83.2 tok/s for 128 output tokens | Different runs and output budgets; do not combine |
| Swift GSQ-RCO 1.8.2 retrieval | 262,144 profile capacity | 260,083 | 884.3 prefill / 30.2 decode tok/s, 35 output tokens | Single run; sampled peak VRAM 11,342 MiB |

For the original GSQ model, the 1.8.2 MTP matrix sampled about 11.27–11.31 GiB VRAM at short contexts and 32.1–32.4 GiB process RAM at 110K. A separate static 256K acceptance recorded 11,468 MiB peak VRAM and about 15.26 GiB process RSS high-water. These are measurements from different run series, not one memory curve. PLE placement was not consistently recorded. Shared PLE is Q8; KV is recorded as Q8 on GPU in the matching manifests. Expert placement is hybrid: the RTX 3060 did not hold every expert, and remaining weights use system RAM. Exact placement for every PLE tensor is unavailable.

A same-campaign 110K placement screen measured calibrated MTP1 with GPU Q8 KV at 877.1 prefill / 82.2 decode tok/s and host Q8 KV at 870.9 / 30.7 tok/s (512 output tokens, one run each). Draft acceptance was 1,165/1,295 for GPU KV and 673/778 for host KV. These are screening values; they show why memory placement belongs beside the speed figure.

The dynamic KV campaign first recorded an allocation failure, then a corrected RustingStrata 1.8.2 candidate completed 128K and 250K tests. Against static Q8 KV at 250K, dynamic prefill/decode was 902.9/60.75 versus 913.4/63.67 tok/s; the dynamic series also recorded swap counter growth, so it did not meet the no-swap criterion and was not promoted in that campaign. This historical candidate result is distinct from the currently active dynamic profile, which uses a later build. Do not treat 262,144 configured capacity as a successful test at every token count.

## Historical coverage

The current Observatory index contains 126 normalized experiment/run records, 48 canonical model identities, 54 model/quantization pairs and 13 explicit quantization labels. Seven registered engine identities have 13 distinct label/version/backend signatures. Sixty-two run records contain measured prefill and decode values. Forty-seven contain at least one pair marked selected for comparison and not screening-only; these were reviewed as locally usable technical evidence. Local review is not independent validation. Some model/quantization pairs have an unavailable quantization label.

The represented history includes RustingStrata 1.4.4, 1.4.6, 1.5.2, 1.7.0, 1.8.1 and 1.8.2 candidates; llama.cpp CUDA; a llama.cpp TurboQuant fork; experimental llama.cpp MTP; Ollama; and HotRod. Models include Qwen4/Qwen3.6/Qwen3.8, Gemma 3/4, DeepSeek, ClinSeek, Inkling 2 Mini, Flint and other recorded variants. Qwen3.8/3.6, Gemma, Ollama and HotRod history is retained in the sanitized export where performance rows are available; differing prompt lengths and runtimes make most cross-engine comparisons non-comparable.

The Zephyrus Qwen4 Q3_K_S Vulkan series ran on an RTX 2060 Max-Q 6 GB with RustingStrata 1.5.2 and MTP off. It measured median decode of 45.2, 44.9, 44.0 and 42.6 tok/s at 4K, 8K, 16K and 32K, three runs per depth. This is separate hardware and quantization; it is not an MSI comparison.

Representative engine-history rows outside the Qwen4 MSI series include RustingStrata CUDA 1.4.6 on Gemma 4 QAT Q4_0 at 4,109 prompt tokens (89.56 prefill / 18.97 decode tok/s, 121 output tokens, one observed sample) and llama.cpp CUDA on Gemma 4 QAT Q4_0 (selected 4,109-prompt sample 1,351.90 / 55.13 tok/s). Their sampling, build and run conditions differ, so this is not a controlled engine ranking. The sanitized CSV retains additional llama.cpp/TurboQuant, Ollama and HotRod historical entries where measured fields survived import; historical model names and quant labels remain as recorded.

The main model artifacts and source attribution are:

- Qwen4 Heretic Q4_K_M: [`synthetic0x/Qwen4-35B-A3B-Heretic-GGUF`](https://huggingface.co/synthetic0x/Qwen4-35B-A3B-Heretic-GGUF), GGUF SHA-256 `412000bbbca3f164ba0912a88ee0b6e24758221f40274ca7c73871738c2276d5`.
- Original Qwen4 GSQ-RCO IQ3_XXS: [`ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF`](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF), GGUF SHA-256 `6c9edd5ee7913f23bb57160408b0f9c7acf9d92354b84dcaba7bdbc0a0e5b033`; Q8 PLE SHA-256 `537fac733dd303202d4d13e517fd27eb0726b4e6452a45ae6540fa5db067ba0e`.
- Swift abliterated Qwen4 GSQ-RCO IQ3_XXS, revision `0cac4c99d0b022e50f006acfd3613e59f3752ee2`: [`SC117/Swift-Qwen4-35B-A3B-abliterated-GSQ-RCO-GGUF`](https://huggingface.co/SC117/Swift-Qwen4-35B-A3B-abliterated-GSQ-RCO-GGUF), GGUF SHA-256 `8e7af66705ab4f3c015f88d12c2bb7ba48295af4ef6e182efb821cb53f0f42b5`.

Sizes of the historical GGUF artifacts were not retained in the normalized source records and are left unknown in this export. The source links and SHA-256 values identify the measured model revisions without copying model files.

## VRAM Ladder compatibility and submission status

The official `repochad-bench` 0.2.0 wheel was downloaded and inspected before installation, then installed in an isolated Python environment. Its source confirms that the client itself runs `llama-bench`, labels the engine `llama.cpp`, extracts model identity from GGUF metadata and supports upload payload schema 1. It cannot honestly import a RustingStrata record or override engine attribution. The payload has no dedicated MTP field. The CLI accepts depths above 8K, but the documented conventional run uses only empty and 8K context; higher-depth data belongs in an owner report. Custom GGUF files can be measured, but this client has no separate catalog-registration operation or arbitrary model-variant override.

No existing Observatory row is eligible for automated submission: none proves the full documented set of PP512, TG128, depths 0 and 8,192, three repetitions and speculative decoding off under llama.cpp. No new standardized run was performed because Atomic Chat was actively using the MSI GPU and no local `llama-bench` was installed. We did not stop or change the running service to create a submission.

VRAM Ladder's methodology states that declared speculative-drafter results stay out of conventional ranges and may be reviewed separately. Public reports and exact upload records are linked from catalog pages; reports can include missing settings or source links. Its privacy page directs corrections and missing sources to the contact options on RepoChad's official YouTube channel. This report is prepared for that manual editorial route. No submission ID or catalog inclusion is claimed.

### Requested owner-report action

Please review the attached Atomic Observatory report for a separate RustingStrata/advanced-inference owner-report entry on Qwen4-35B-A3B. The report keeps conventional no-drafter figures separate from RustingStrata MTP screening results and labels the actual input sizes, output budgets, engine, quantization and memory placement. It includes sanitized machine-readable evidence with no prompts, responses, raw logs or local paths.

**Sources and attribution:** Atomic Observatory is the benchmark-data source; [RustingStudio](https://github.com/RustingStudio/RustingStrata) develops RustingStrata; [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) develops llama.cpp; model artifacts are attributed to their published GGUF repositories above; contributor Henkster72. The public bundle records source run IDs and model/engine hashes for traceability.

## Reproduction and data limits

The sanitized CSV contains the allowlisted measurement rows and explicit evidence tiers. The JSON export contains source IDs, run status, engine/model attribution and safe metrics. Unavailable measurements remain blank; no missing values are reconstructed. Prompt/response text, chat records, raw request logs, local paths and deployment endpoints are excluded. The exported data does not establish answer quality; aggressive IQ3_XXS quantization may change quality, and no equivalent quality claim is made.

Reported power, energy per token, hardware price/performance and euro efficiency are **not measured**. TTFT and total wall time are absent for most benchmark matrices. The measurements do not support performance-per-watt or performance-per-euro claims.

The existing RustingStrata artifacts can be reproduced only with their exact model/PLE revisions, engine build/commit, configuration and source workload. The controlled source text is not part of this public package; the run records retain hashes locally. Do not reconstruct it from outputs.
