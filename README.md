# Pascal Inference Kit (working title)

Maximum inference performance on NVIDIA Pascal hardware, measured on real workloads, with the artifacts to reproduce it.

Pascal (the GTX 10 series, Tesla P40, and other sm_61 parts) is the last GPU generation NVIDIA shipped before tensor cores. Inference engines are dropping it: current drivers past the 580 branch no longer support it, and newer engines set their kernel floor at sm_80. This kit is the counter-record. It collects the kernel work, engine ports, and tuning that keep a Pascal card competitive, every number measured on the hardware below and reproducible from the artifacts linked here.

## Hardware of record

| Component | Detail |
|---|---|
| GPU | EVGA GeForce GTX 1070 Ti, sm_61, 8 GB, +200 MHz core / +650 MHz memory, 217 W power limit |
| CPU | AMD Ryzen 7 1700X |
| RAM | 32 GB DDR4, 4 mixed sticks, running at 2800 MT/s |
| Driver | NVIDIA 580.196.07 (pinned; the 590 branch dropped Pascal) |
| CUDA | 12.8 |
| OS | Ubuntu 24.04 |

## The three engines

**llama.cpp with the DP4A port: released.** Kenneth Perry's DP4A kernel series (native DP4A flash attention plus DP4A MMQ matmul with lop3 unpackers), forward-ported to current llama.cpp and verified on hardware. Release: https://github.com/darek225/llama-cpp-dp4a-pascal. The series is being filed upstream in slices; slice 1 (flash attention) is ggml-org/llama.cpp PR #35698, in flight. This is the engine in daily use on the test machine.

**Strata: trialed, in use alongside llama.cpp.** Strata's system design (a built-in draft head for speculative decoding (MTP, multi-token prediction), profile-driven expert residency, int8 block-streamed KV) gives it a large deep-context advantage on this hardware. It serves deep-context sessions alongside llama.cpp. Its numbers are in the table below.

**Magnitude: native Pascal port, preliminary results.** Magnitude's CUDA path refuses Pascal (its kernel floor is sm_80), so before this port it ran on this card only through its Vulkan fallback. The port re-forms the kernels that exceed Pascal's 49,152-byte shared-memory-per-block ceiling so the native CUDA path loads and serves a full model end to end. Its numbers are in the table below. They are preliminary: one intermittent nonfinite failure in short-prompt sampling under chained drafting is still open (narrowed to a single write site), and a final gate re-run follows the fix. The port is a patch set against Magnitude's Apache-2.0 tree; see MAGNITUDE-LICENSE.md for the shipping format. Port record and results: https://github.com/darek225/magnitude-pascal-port

## Benchmarks

All figures measured on the hardware of record. Each row names its engine, model, and configuration. Rows marked PENDING have not been measured yet and are not estimated.

### The large model: Qwen4-35B-A3B UD-Q4_K_M

| Engine and config | Short decode | Decode at ~128k | Prefill at ~128k | Quality battery | Needle at ~128k |
|---|---|---|---|---|---|
| llama.cpp, DP4A ported build, -cmoe 2000/0.99, ubatch 2048, KV q8_0, ctx 131072 | 30.93 tok/s (15 min soak mean, 52 runs, cv 1.41%) | 23.24 tok/s at 127.9k | 174.47 tok/s average | 5.0 / 6 | PASS at 127,920 tokens |
| Strata 0.2.40 / engine 0.1.91, same GGUF | 39.3 tok/s | 36.5 tok/s at 128k | 424 to 515 tok/s | 4.67 / 6 | PASS |
| Magnitude, native Pascal build (preliminary) | 10.1 tok/s (15 min soak mean) | 8.40 tok/s at 128k | 21.2 tok/s at 128k | PASS (5.0 / 6) | PASS at 128k |

Notes on the Strata row: Strata is not bit-deterministic at temperature 0 (2 of 3 repeated runs identical in our test), where the llama.cpp build is. The 4.67 quality score came from a single full run; a five-run follow-up scored [5.0, 5.0, 4.67, 5.0, 5.0], so the gap is one formatting check flipping once, not a stable deficit. Strata's depth curve is nearly flat (short to 128k costs it about 7%); llama.cpp loses about 25% over the same range. That flat curve is the deep-context advantage that makes running both engines worthwhile.

Notes on the Magnitude row: outputs from the model are unaffected by the port; the battery score sits in line with the other rows, and its outputs track the reference build. Decode at 64k context measured 8.77 tok/s. The soak figure was measured with a mitigation fitted for one path of the open defect; the unguarded build does not yet complete the same soak cleanly, which is the defect described in the Magnitude paragraph above. Its absolute speeds are roughly a quarter of Strata's on this card; the port's purpose is the native CUDA path itself and the formats it unlocks (Magnitude's Elastic Quants are next in the queue), not the production seat.

### What the DP4A port itself bought (llama.cpp, stock vs ported build, same session)

| Measure, Qwen4-35B-A3B UD-Q4_K_M | Stock | With DP4A port | Delta |
|---|---|---|---|
| decode512 | 24.38 tok/s | 26.19 tok/s | +7.4% |
| Needle at 64k, decode at depth | 17.32 tok/s | 24.22 tok/s | +39.8% |
| Quality battery | 5.0 / 6 | 5.0 / 6 | tied |

Determinism pair on the ported build: identical, hash 960e658b2f8b21f3. Full method and tables: see the DP4A release BENCHMARKS.md.

### The small model: Ornith-1.5-9B-MTP Q4_K_M

| Engine | Decode512 |
|---|---|
| llama.cpp, ported build, draft-mtp | 41.31 tok/s |
| Magnitude 0.3.51, Vulkan fallback | 9.85 / 9.82 / 6.97 tok/s across three legs |

The Magnitude row is labeled BASELINE TO BEAT. It proves the engine runs on Pascal through Vulkan; it does not measure the engine. The native port exists to replace this row.

### The three-way

When the Magnitude native build lands, all three engines get measured on one identical suite (decode at short and deep context, prefill, the quality battery, needles) on this machine, and this table becomes the record. Status: PENDING.

## The playbook

The tuning that produced these numbers (driver pin, the GPU overclock ladder and where it stopped, the llama.cpp production configuration, RAM and OS settings) is in [PLAYBOOK.md](PLAYBOOK.md). Copy-paste llama.cpp presets are in [presets/llama-cpp-presets.md](presets/llama-cpp-presets.md).

## Attribution

- The original DP4A kernels are the work of **Kenneth Perry (s1mply-parad0x1cal)**. Darek Anderson forward-ported the series to current llama.cpp and ran the verification. The release repo keeps his authorship on the kernel commits.
- llama.cpp is by **ggml-org** and contributors, MIT licensed.
- Strata and Magnitude are credited to their respective projects. The Magnitude port works from Magnitude's Apache-2.0 source; see MAGNITUDE-LICENSE.md for the terms that shape how the port ships.

## Sources

Every number above comes from a measurement record, not a summary: the DP4A release repo (README.md and BENCHMARKS.md, including the record run #2 entry in its Table 6). Where a figure is a single-run observation rather than a sustained-run average, the table says so.
