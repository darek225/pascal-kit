# Playbook: tuning a GTX 1070 Ti for inference

Every setting below was measured on the hardware of record (EVGA GTX 1070 Ti, Ryzen 7 1700X, 32 GB mixed DDR4, Ubuntu 24.04). Gains are stated against the same machine before the change, same harness, unless a section says otherwise. Settings that failed their gate are listed with the reason, because the stopping points are half the value.

## Driver: pin the 580 branch

Use driver 580.x (the test machine runs 580.196.07). The 590 branch dropped Pascal support. Do not let an unattended driver upgrade move the branch; a Pascal card on a current driver is a card with no driver.

## GPU overclock: +200 core / +650 memory, and where the ladder stopped

Final setting: core offset +200 MHz, memory offset +650 MHz, power limit at the card maximum of 217 W. Banked gain: about +7% fast-seat decode against the zero-offset control.

How it got there, because the method is the reusable part:

- Climb one variable at a time. At each step run a 15 minute decode soak, a temperature-0 determinism pair, and an Xid check (kernel log delta must be 0).
- Memory ladder: +550, +600, +650 all clean. +700 was the fastest step of the day (34.60 tok/s) and was rejected anyway: the soak window produced 3 Xid lines (Xid 13 graphics exceptions). Fast and slightly corrupt loses to slightly slower and exact.
- Core ladder at memory +650: +175 and +200 clean. +225 passed its short steps, then degraded under sustained load: the closing determinism pair of a 15 minute soak split (one output diverged at a near-tie token), and a later cool-state probe faulted with an Xid 13 warp exception on the same SM unit that faulted at +250. Rejected. +250 failed immediately (Xid 13 plus Xid 43, the server channel died). 
- A determinism split is a stop condition even when the text reads fine. The divergent outputs at +225 were coherent prose with single-word differences at near-ties, which is exactly how marginal silicon announces itself before it starts faulting.

Power note: in this workload the card never drew more than about 164 W even at the 217 W limit. Decode here is clock and bandwidth bound, not power bound. The max limit is headroom, not speed.

## llama.cpp production configuration

The production build is the DP4A ported build (see the kit README). On top of stock flags, three settings carry the record numbers:

- **Expert cache: `-cmoe` with 2000 MiB cache and 0.99 CPU share.** On Qwen4-35B-A3B (a mixture-of-experts model whose experts live in system RAM on an 8 GB card), this bought +12.1% decode at short context (24.92 to 27.94 tok/s, same-script pair) and was neutral at 64k depth. Quality spot check and needle both clean. A 4000 MiB cache does not fit at production shape on 8 GB (cache buffer plus dense weights plus 128k KV exceeds the card); 2000 MiB is the right size here.
- **`--ubatch-size 2048`.** The single largest prefill win in the program: +88% at 8k prompt tokens (253.3 to 476.3 tok/s) and +64% at 32k (202.0 to 331.9 tok/s) against the 512 default class. 4096 measured the same as 2048, so 2048 is the plateau; take the smaller setting.
- **KV cache q8_0 at context 131072.** FP16 KV passes a needle at 64k with faster depth decode but runs out of memory at full 128k context on 8 GB. q8_0 is the largest KV format that holds the full context on this card, and it passes the 127,920-token needle.

Speculative decoding was tested twice on the smart seat (ngram-simple, ngram-map-k) and lost or washed both times, including under the expert cache. On this stack the drafted tokens' expert unions are cache-cold by construction, so verification costs more than the accepted tokens save. The fast seat is the exception: its MTP variant with draft-mtp is a clear win (quality 4.67/6 vs 3.83/6 for the base file, decode512 up about 29%), because the dense model's weights are already GPU-resident. See the presets file.

## RAM: 2800 MT/s is what a mixed 4-stick kit gives you

The test machine runs 4 mixed 8 GB sticks (two vendors). DDR4-2933 failed to train three times; 2800 MT/s trained and holds. Per-pair speeds are impossible: one memory clock domain serves all four slots.

Measured copy bandwidth at 2800: 33.42 GB/s, which is 75% of the 44.8 GB/s theoretical peak. That is a property of the mixed kit on this controller, not a setting to fix. It matters because the MoE expert path streams from RAM: RAM bandwidth, not CPU clock, is the ceiling for the CPU-side expert work. Dropping the CPU from 4000 to 3800 MHz cost about 1% decode. Spend effort on the memory side first.

CPU affinity: spread across physical cores 0-7. Confining the server to one CCX (cores 0-3) cost 15.6% and was reverted the same session.

## OS settings that survived measurement

- `vm.swappiness` 60 to 10, `vm.vfs_cache_pressure` 100 to 50 (persisted in sysctl). Under cache pressure the loss mode is eviction of the memory-mapped weights; these settings slow that down.
- NVMe readahead 256 to 8192 sectors: cold load of the smart seat fell from 68.8 s to 50.5 s. 32768 measured identical; 8192 is the knee.
- Transparent huge pages: `always`, with the mmap path. (Measured finding: THP does not back the file-mapped weight mappings themselves; the win is on the anonymous side, KV and activation arenas.)
- Root filesystem mounted `noatime`.

## A platform note on correctness screens

On this overclocked card, a full run of llama.cpp's backend-ops suite (24,944 cases) drops roughly one marginal case per run, and it does so on the stock build too: a stock control build scored 24,943/24,944, dropping a different case than the ported build dropped. The implicated cases pass repeatedly in isolation. Treat a single marginal backend-ops failure under sustained load on OC'd Pascal as a platform property until a stock control says otherwise; do not attribute it to whichever kernel change you are testing, and do not ignore a second one.

## What did not work, briefly

- Speculative decoding on the MoE smart seat (above).
- FP16 KV at full context: out of memory on 8 GB.
- Parallel slots on the smart seat: two parallel streams collapsed aggregate throughput to about 2 tok/s in both expert modes. The smart seat serves one stream at a time.
- GPU voltage: cannot be raised under Linux on this card (signed VBIOS cap). Closed by research, not by experiment.
