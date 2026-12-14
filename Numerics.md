# Numerics

Project Neo is checked against llama.cpp rather than trusted. This page says what precision is used where, and what has
been verified.

## Precision

- **Weights are used exactly as stored.** Dequantization matches llama.cpp bit for bit for all 13 types in the file.
- **K/V cache**: int8 (`q8_0` blocks, Hadamard-rotated like llama.cpp's `q8_0` cache).
- **Single-token decode, decode experts, attention and the GDN state**: fp32 activations and fp32 accumulation.
- **Prompt reading** (windows of 17+ tokens), quantized matrices including experts: half2 by default, chosen after quality
  gates; `SOLO_GEMM_H2=0` restores the fp32 GEMM. BF16/F32 matrices stay fp32. What is fp16:
  - the weights as `d*q - m` with `q` an exact fp16 integer (`|q| <= 128`; every value of every matrix is checked at load);
  - the activations, scaled per (row, 256-value block) by a power of two into [8, 16);
  - partial sums of products, flushed to fp32 (the bound keeps every partial below 32768).

  Scales, K-quant mins (fp32 activation sums), the per-256 rescale, split-K and the outputs stay fp32.

## What has been verified

All figures below are the **0.5.0 release build** (0.5.1 uses the same engine, unchanged), as published in the README's numerics section.

| check | result |
| --- | --- |
| dequantization vs ggml `to_float` | bit-exact, every value, 2 tensors per type |
| dot products vs fp64 | within fp32 rounding |
| tokenizer vs llama.cpp | identical on 162K tokens (two texts, a prompt, a chat render with special tokens) |
| perplexity, ggml-cuda text | Project Neo 2.2014, llama.cpp 2.2022 ± 0.031 |
| perplexity, Vim `version9.txt` | Project Neo 3.3893, llama.cpp 3.3880 ± 0.052 |
| perplexity, 8192-token chunks | Project Neo 1.6921 / 2.7941 (ggml-cuda / vim9) |
| logits vs llama.cpp, 113-token prompt | KL 0 / top-1 100% |
| logits vs llama.cpp, ~8K tokens | KL 2.2e-3 / top-1 100% |
| needle retrieval | 3/3 at 43.8K tokens |
| K/V streaming vs all-on-card | bit-identical logits and texts, checked to 94K tokens and at 257K |
| loop guard `off` vs `nudge` with no detection | byte-identical, 36/36 answers |

Earlier builds' figures, for reference: the first half2 GEMM (k_gemmN) measured KL 9.3e-3 / top-1 96.5% at 113 tokens and
1.7e-3 / 99.2% at ~8K, with perplexity 2.2013 / 3.3868. The later kernels improved on that to the 0.5.0 figures above.

## Drafting and exactness

Drafted tokens are accepted only when they match the model's own choice, so the output is a sample of the model itself.
But draft windows add up their floating-point sums in a different order from single-token decoding, partly in half
precision, so **greedy text can occasionally differ** from a run without drafting. `SOLO_CALIBRATE=0` makes drafting
repeatable for A/B tests of outputs.

## What is not claimed

- The engine does not reproduce llama.cpp's logits exactly; it matches within fp32 rounding, which is what the perplexity
  and top-1 figures above measure.
- Speed benchmarks run with the loop guard off, so the numbers in [[Performance]] are the plain engine's.
