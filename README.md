# Qwen4-35B-A3B on Strata (SYCL) — Intel Arc Pro B70 recipe

A single-file recipe book for running **Qwen4-35B-A3B GSQ-RCO Q4_K_S** on a
headless Strata server with the **SYCL** backend on an **Intel Arc Pro B70
(32 GB)**, and for registering it in OpenCode as the default model.

This is the exact configuration that proved itself as the "golden standard"
on the reference machine: working, fast, and stable under long agent sessions.
Everything you need is in this one file: the Strata profile, the systemd unit,
the OpenCode registration snippet, the benchmarks, and the pitfalls we hit.

Two placeholders are used everywhere:

- `$HOME` — the home directory of the user running Strata;
- `REPLACE_WITH_YOUR_API_KEY` — the API secret you choose for the server.

## Why this configuration

- On the B70, **GSQ-RCO Q4_K_S** was faster than both other candidates
  (UD-Q4_K_XL and IQ3_XXS) in prefill and decode, uses less VRAM than
  UD-Q4_K_XL, and keeps a higher bits-per-weight (4.5) than IQ3_XXS (3.25).
- Local LLM Leaderboard (OpenEvals, 2026-12-24): Q8_0 61.65 (does not fit
  in 32 GB VRAM), GSQ-RCO IQ3_XXS 60.95, UD-Q4_K_XL 59.2, GSQ-RCO Q4_K_S 59.1 —
  all within confidence intervals, so speed decided the choice.
- The official Strata recommendation for Intel Arc (SYCL) is UD-Q4_K_XL;
  the benchmarks below show why this recipe departs from it.

## Hardware reference

- Intel Arc Pro B70, 32 GB VRAM
- 62 GB system RAM (the PLE table and the KV stream live in RAM)
- Strata control component 0.1.94 (bundled Python 3.12), engine `strata-q4-lite` 0.1.94

## Setup

1. Place the model pack and tokenizer in the Strata data directory
   (`packs/qwen4-35b-a3b-gsq-rco-q4_k_s`, `models/qwen4-35b-a3b/…`).
2. Save the **Strata profile** block below into `~/strata-headless/qwen4-q4ks.json`,
   then substitute the placeholders:

   ```bash
   sed -i 's|\$HOME|/home/YOUR_USER|g; s|REPLACE_WITH_YOUR_API_KEY|<secret>|' \
     ~/strata-headless/qwen4-q4ks.json
   ```

3. Save the **systemd unit** block below into `~/.config/systemd/user/strata-headless.service`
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

5. Save the **OpenCode registration** block below into
   `~/.config/opencode/opencode.json` (set your own `apiKey`), or merge the
   `providers.strata` object and the two `model` lines into an existing config.

## Strata profile

```json
{
 "exe": "component:strata-q4-lite",
 "args": [
  "--pack",
  "$HOME/.local/share/strata/Strata-data/packs/qwen4-35b-a3b-gsq-rco-q4_k_s",
  "--native",
  "$HOME/.local/share/strata/Strata-data/models/qwen4-35b-a3b/trunk40-GSQ-RCO-Q4_K_S.gguf",
  "--native-dense-gguf",
  "$HOME/.local/share/strata/Strata-data/models/qwen4-35b-a3b/trunk40-GSQ-RCO-Q4_K_S.gguf",
  "--ple-gguf",
  "$HOME/.local/share/strata/Strata-data/models/qwen4-35b-a3b/Qwen4-35B-A3B-ngram-BF16.gguf",
  "--expert-profile",
  "$HOME/.local/share/strata/Strata-data/models/qwen4-35b-a3b/expert-profile-40x256.bin",
  "--expert-cache",
  "auto",
  "--prefill",
  "4096",
  "--kv",
  "int8",
  "--spec",
  "2",
  "--max-context",
  "262144",
  "--kv-resident",
  "32768",
  "--vram-reserve-mib",
  "512",
  "--vision"
 ],
 "cwd": "$HOME/.local/share/strata/components/control/0.1.94",
 "tokenizer": "$HOME/.local/share/strata/Strata-data/packs/qwen4-35b-a3b-gsq-rco-q4_k_s/tokenizer",
 "model_name": "qwen4-35b-a3b-gsq-rco-q4_k_s",
 "arch": "qwen4exp_q4_lite",
 "log": "$HOME/strata-headless/qwen4-q4ks.engine.log",
 "lib_dirs": [],
 "port": 8792,
 "drafting": "off",
 "effort": "high",
 "thinking": "on",
 "ui_thinking_written": "on",
 "backend": "sycl",
 "qwen4_ple": "bf16",
 "qwen4_mtp": "$HOME/.local/share/strata/Strata-data/models/qwen4-35b-a3b/mtp-rt-blk40",
 "qwen4_mtp_mode": "auto",
 "qwen4_mtp_spec": 3,
 "shape_title": "Qwen Qwen4-35B-A3B",
 "ui_context_chosen": true,
 "ui_resource_baseline": {},
 "ui_resource_profile": "performance",
 "ui_vision_enabled": true,
 "ui_vision_device": "yes",
 "ui_vision_chosen": true,
 "user_args": [
  "--vram-reserve-mib",
  "512"
 ],
 "args_written": [
  "--pack",
  "$HOME/.local/share/strata/Strata-data/packs/qwen4-35b-a3b-gsq-rco-q4_k_s",
  "--native",
  "$HOME/.local/share/strata/Strata-data/models/qwen4-35b-a3b/trunk40-GSQ-RCO-Q4_K_S.gguf",
  "--native-dense-gguf",
  "$HOME/.local/share/strata/Strata-data/models/qwen4-35b-a3b/trunk40-GSQ-RCO-Q4_K_S.gguf",
  "--ple-gguf",
  "$HOME/.local/share/strata/Strata-data/models/qwen4-35b-a3b/Qwen4-35B-A3B-ngram-BF16.gguf",
  "--expert-profile",
  "$HOME/.local/share/strata/Strata-data/models/qwen4-35b-a3b/expert-profile-40x256.bin",
  "--expert-cache",
  "auto",
  "--prefill",
  "4096",
  "--kv",
  "int8",
  "--spec",
  "2",
  "--max-context",
  "262144",
  "--kv-resident",
  "32768",
  "--vram-reserve-mib",
  "512"
 ],
 "state_epoch": 2,
 "host": "127.0.0.1",
 "api_key": "REPLACE_WITH_YOUR_API_KEY",
 "vision": {
  "exe": "$HOME/.local/share/strata/components/shapes/q4_lite/engine/0.1.94-linux-x86_64-sycl/strata-vision",
  "mmproj": "$HOME/.local/share/strata/Strata-data/models/qwen4-35b-a3b/mmproj-BF16.gguf",
  "model": "$HOME/.local/share/strata/Strata-data/models/qwen4-35b-a3b/trunk40-GSQ-RCO-Q4_K_S.gguf",
  "gpu": false,
  "max_tokens": 300,
  "threads": 8
 },
 "family": "qwen4-35b-a3b"
}
```

## systemd unit

```ini
[Unit]
Description=Strata headless server (Qwen4-35B-A3B GSQ-RCO Q4_K_S)
After=network-online.target

[Service]
Type=simple
WorkingDirectory=$HOME/.local/share/strata/components/control/0.1.94
ExecStart=$HOME/.local/share/strata/components/control/0.1.94/python/bin/python3.12 -m serve.server --engine strata --config $HOME/strata-headless/qwen4-q4ks.json --host 0.0.0.0 --port 8792 --parallel 1
Restart=always
RestartSec=5
Environment=PYTHONUNBUFFERED=1

[Install]
WantedBy=default.target
```

## OpenCode registration

```json
{
  "providers": {
    "strata": {
      "name": "Strata — home server",
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "http://127.0.0.1:8792/v1",
        "apiKey": "REPLACE_WITH_YOUR_API_KEY"
      },
      "body": {
        "reasoning_effort": "high"
      },
      "models": {
        "qwen4-35b-a3b-gsq-rco-q4_k_s": {
          "name": "Qwen4 35B-A3B GSQ-RCO Q4_K_S",
          "limit": {
            "context": 240000,
            "input": 240000,
            "output": 32768
          },
          "capabilities": {
            "tools": true,
            "reasoning": {
              "supported": true,
              "effort": [
                "medium",
                "high"
              ]
            },
            "input": [
              "text",
              "image"
            ],
            "output": [
              "text"
            ]
          }
        }
      }
    }
  },
  "model": "strata/qwen4-35b-a3b-gsq-rco-q4_k_s",
  "small_model": "strata/qwen4-35b-a3b-gsq-rco-q4_k_s"
}
```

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

MIT License

Copyright (c) 2026 Mikhail Karlin

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.