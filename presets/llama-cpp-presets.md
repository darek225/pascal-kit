# llama.cpp presets for Pascal (GTX 1070 Ti, 8 GB)

Copy-paste preset blocks for the two seats the kit's benchmarks were measured on. Both assume the DP4A ported build (they also run on stock llama.cpp; the port is where the depth numbers come from), an 8 GB card, and enough system RAM to hold the experts that do not fit in VRAM. These are llama-server preset sections in the router presets.ini format, with the equivalent command-line flags noted under each block.

## Smart seat: Qwen4-35B-A3B UD-Q4_K_M

```ini
[Qwen4-35B-A3B-UD-Q4_K_M]
model = Qwen4-35B-A3B-UD-Q4_K_M.gguf
ctx-size = 131072
n-gpu-layers = 99
flash-attn = on
cache-type-k = q8_0
cache-type-v = q8_0
cpu-moe = true
moe-cache-mib = 2000
moe-cache-cpu-share = 0.99
ubatch-size = 2048
```

Equivalent flags: `--ctx-size 131072 -ngl 99 -fa on -ctk q8_0 -ctv q8_0 -cmoe --moe-cache-mib 2000 --moe-cache-cpu-share 0.99 --ubatch-size 2048`

What this assumes and why:

- The model is 35B parameters in a 35 GB class GGUF set; it does not fit in 8 GB. The GPU holds attention and the dense parts; the experts live in system RAM and are computed there, with the 2000 MiB cache keeping the hottest experts GPU-resident. You need system RAM comfortably above the model size (the test machine has 32 GB and uses the page cache as part of the design).
- `moe-cache-mib = 2000` is sized for this card. 4000 MiB does not start at this shape on 8 GB.
- KV q8_0 is the largest format that holds the full 131072 context in 8 GB. FP16 KV runs out of memory at full context here.
- Measured on this preset (production path): 30.93 tok/s soak mean short context, 23.24 tok/s decode at 127.9k, needle PASS at 127,920 tokens, quality battery 5.0/6.

## Fast seat: Ornith-1.5-9B-MTP Q4_K_M

```ini
[Ornith-1.5-9B-MTP-Q4_K_M]
model = Ornith-1.5-9B-MTP-Q4_K_M.gguf
ctx-size = 32768
n-gpu-layers = 99
flash-attn = on
cache-type-k = q8_0
cache-type-v = q8_0
spec-type = draft-mtp
```

Equivalent flags: `--ctx-size 32768 -ngl 99 -fa on -ctk q8_0 -ctv q8_0 --spec-type draft-mtp`

What this assumes and why:

- The MTP variant of the model, with the distilled MTP head baked into the GGUF, is required; the base Ornith-1.5-9B file declares a head in its config but ships no MTP tensors. Use the MTP file.
- This is a dense 9B: the weights are GPU-resident, so MTP draft verification is cheap and converts directly to speed. Measured: decode512 41.31 tok/s through the production router, quality battery 4.67/6 (vs 3.83/6 for the base file in the same session).
- Do not generalize the draft win to the MoE seat. On Qwen4, speculative decoding lost or washed in every test, because verifying drafted tokens re-streams experts from RAM.
