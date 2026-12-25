# Strata Gold Standard

A recipe book for running **Qwen4-35B-A3B GSQ-RCO Q4_K_S** on a headless
Strata server with the **SYCL** backend on an **Intel Arc Pro B70 (32 GB)**,
and for registering it in OpenCode as the default model.

This is the exact configuration that proved itself as the "golden standard"
on the reference machine: working, fast, and stable under long agent sessions.

## What is inside

| File | Purpose |
|---|---|
| `profile/qwen4-q4ks.json` | Strata engine profile: model pack paths, engine args, context, KV, vision, PLE table |
| `systemd/strata-headless.service` | user-level systemd unit that starts the server |
| `opencode/provider-snippet.json` | the OpenCode config fragment that registers the model |

All files use `$HOME` as a placeholder for the home directory of the user
running Strata, and `REPLACE_WITH_YOUR_API_KEY` for the API secret.

## Why this configuration

- On the B70, **GSQ-RCO Q4_K_S** was faster than both other candidates
  (UD-Q4_K_XL and IQ3_XXS) in prefill and decode, uses less VRAM than
  UD-Q4_K_XL, and keeps a higher bits-per-weight (4.5) than IQ3_XXS (3.25).
- Local LLM Leaderboard (OpenEvals, 2026-12-24): Q8_0 61.65 (does not fit
  in 32 GB VRAM), GSQ-RCO IQ3_XXS 60.95, UD-Q4_K_XL 59.2, GSQ-RCO Q4_K_S 59.1 —
  all within confidence intervals, so speed decided the choice.
- The official Strata recommendation for Intel Arc (SYCL) is UD-Q4_K_XL;
  the measurement below shows why this recipe departs from it.

## Hardware reference

- Intel Arc Pro B70, 32 GB VRAM
- 62 GB system RAM (the PLE table and the KV stream live in RAM)
- Strata control component 0.1.94 (bundled Python 3.12), engine `strata-q4-lite` 0.1.94

## Setup

1. Place the model pack and tokenizer in the Strata data directory
   (`packs/qwen4-35b-a3b-gsq-rco-q4_k_s`, `models/qwen4-35b-a3b/…`).
2. Copy `profile/qwen4-q4ks.json` to `~/strata-headless/qwen4-q4ks.json`,
   then substitute the placeholders:

   ```bash
   sed -i 's|\$HOME|/home/YOUR_USER|g; s|REPLACE_WITH_YOUR_API_KEY|<secret>|' \
     ~/strata-headless/qwen4-q4ks.json
   ```

3. Copy `systemd/strata-headless.service` to `~/.config/systemd/user/`
   (substituting `$HOME` the same way), then:

   ```bash
   systemctl --user daemon-reload
   systemctl --user enable --now strata-headless.service
   loginctl enable-linger "$USER"   # keep the service alive after logout
   ```

4. Check the API:

   ```bash
   curl -s -H "Authorization: Bearer <secret>" http://127.0.0.1:8792/v1/models
   ```

5. Register the model in OpenCode: merge `opencode/provider-snippet.json`
   into `~/.config/opencode/opencode.json` (set your own `apiKey`), or copy
   the `providers.strata` block and the two `model` lines into an existing config.

## Key engine parameters

| Parameter | Value | Why |
|---|---|---|
| `--prefill` | 4096 | batch size for prefill |
| `--kv` | int8 | KV cache quantization |
| `--spec` | 2 | speculative decoding with the MTP draft (`mtp-rt-blk40`) |
| `--max-context` | 262144 | 256K context — see pitfalls |
| `--kv-resident` | 32768 | KV pages kept resident |
| `--vram-reserve-mib` | 512 | leaves ~4.8 GiB VRAM free after load |
| `qwen4_ple` | bf16 | full-precision PLE table, closer to the original model |
| vision | on, CPU reader | `mmproj-BF16.gguf`, 8 threads; good enough for occasional images |
| `effort` / `thinking` | high / on | agent-quality reasoning |

## Benchmarks (Intel Arc Pro B70, effort high)

| Prompt size | Fresh prefill | Repeat with prefix cache |
|---|---|---|
| 17,543 tokens | 2.98 s (~5.9k tok/s) | 0.09–0.11 s |
| 60,043 tokens | 9.89 s (~6.1k tok/s) | 0.12 s |

Decode on short agent/code prompts: **154–185 tok/s** (low/high effort).

For comparison, Glimmer UD-Q4_K_XL on the same machine: ~12.8 s prefill on
17.6K tokens, 111–132 tok/s decode, and **over 2 minutes** of prefill on a
60K-token session.

## Pitfalls and lessons

1. **Context ceiling.** Behavioural degradation starts around ~240K tokens,
   and OpenCode caps input at 240K anyway. A 1M context pinned ~10.3 GiB of
   RAM for the KV cache (vs ~2.6 GiB at 256K) for zero benefit — the recipe
   caps `--max-context` at 256K.
2. **VRAM headroom.** `--vram-reserve-mib 512` plus `--kv-resident 32768`
   keep ~4.8 GiB of the 32 GiB free after load; long sessions stay stable.
3. **PLE table costs RAM.** The BF16 PLE table (`Qwen4-35B-A3B-ngram-BF16.gguf`)
   fits the 62 GB reference machine but is not free; size your RAM accordingly.
4. **Linger is mandatory.** The unit runs under user systemd; without
   `loginctl enable-linger` the server dies at logout.
5. **Prefix cache matters.** Repeated long prompts cost ~0.1 s instead of
   seconds — keep session prefixes stable when you can.

## License

MIT — see [LICENSE](LICENSE).