# PrefillSpike

**Timeline the multi-modal prefill memory spike.**

Vision encoders dump thousands of tokens into the KV cache at once. Engines OOM or preempt text requests because reservation strategy is flying blind.

## Job-to-be-done
Precise KV footprint trajectory for VLM prefill vs text prefill — not coarse `nvidia-smi` polling.

## Status
Planned — BIP-100 friction #10.

## Author
[Brian Munene Mwirigi](https://brianmunene.me)

MIT
