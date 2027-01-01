# Qwen4 35B · Abliterated UD-Q5_K_XL Loop | ShaetherLm Kit for Strata on Windows

Run SC117's Qwen4-35B-A3B Abliterated UD-Q5_K_XL locally with the **Loop** adapter. Windows kit **v1.6** uses [Strata 0.2.49](https://github.com/Niko1221/Strata/releases/tag/v0.2.49) with **Control 0.1.101** and the **CUDA 13 q4-lite engine 0.1.101**.

**[Get the Windows kit v1.6 from the ShaetherLm 1.8.0 release](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.8.0)** · [SHA-256](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.8.0/ShaetherLm_Strata_Qwen4-35B-A3B-abliterated-UD-Q5_K_XL_LOOPED_Windows_Kit_v1.6.zip.sha)

The Windows app is separate: [Download ShaetherLm 1.8.0](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.8.0/ShaetherLm.1.8.0.exe).

In the release assets, select `ShaetherLm_Strata_Qwen4-35B-A3B-abliterated-UD-Q5_K_XL_LOOPED_Windows_Kit_v1.6.zip`. The ZIP contains the installer, launcher, Loop adapter and expert profile. The installer downloads Strata and the GGUF shards separately and verifies their checksums.

## Local benchmarks · UD-Q5_K_XL

**RTX 5070 Ti (16 GB VRAM) · 32 GB RAM · Windows · XHigh · 138,240-token context window**

Historical benchmark configuration: Strata 0.2.45 / engine 0.1.97 (not the current kit).

| Passes | Read (tok/s) | Generate (tok/s) | RAM (GiB) | Strata Console (click to enlarge) |
| --- | ---: | ---: | ---: | --- |
| **×1** | 1,593.0 | 73.6 | 25.0 | <a href="https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/efc831f056f4915bf6d13d5b8f6a9a26da0674de/benchmarks/qwen4-35b/ud-q5-k-xl-x1.png"><img src="https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/efc831f056f4915bf6d13d5b8f6a9a26da0674de/benchmarks/qwen4-35b/ud-q5-k-xl-x1.png" alt="UD-Q5_K_XL ×1 console" width="230"></a> |
| **×2** | 610.0 | 47.3 | 24.7 | <a href="https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/efc831f056f4915bf6d13d5b8f6a9a26da0674de/benchmarks/qwen4-35b/ud-q5-k-xl-x2.png"><img src="https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/efc831f056f4915bf6d13d5b8f6a9a26da0674de/benchmarks/qwen4-35b/ud-q5-k-xl-x2.png" alt="UD-Q5_K_XL ×2 console" width="230"></a> |

**×1** offers the highest throughput in these local tests; **×2** remains the recommended kit default, since ×3 sometimes led to repetition.

All configurations ran the same Moltbook task with occasional web browsing. Reading excludes tokens reused from cache. Generation uses the Strata Console run average. RAM shows total system usage at capture time.

## Quick start

1. Extract the ZIP to an empty writable folder on an SSD. Allow at least **75 GB free** and use 64-bit Windows with a CUDA 13-compatible NVIDIA driver.
2. Run `INSTALL.cmd`. If a download is interrupted, rerun it in the same folder.
3. Close any other model server using the GPU. Run `START.cmd` and wait for `ready`.
4. In [ShaetherLm](https://github.com/sebast242-creator/ShaetherLm), select **Compatible API** and connect to `http://127.0.0.1:8195/v1`. The model ID is `qwen4-35b-a3b-aether-abliterated-ud-q5_k_xl`. Leave startup to the kit; don’t start a second instance from the app.

## Profiles

| Profile | Configured context | When to use it |
| --- | ---: | --- |
| Performance (default) | 90,112 tokens | The default profile balances context and memory use. The benchmarks above use a separate 138,240-token local configuration. |
| Compatible | 8,192 tokens | More VRAM headroom and no fixed resident expert budget. If the default fails, stop Strata and run `INSTALL.cmd -Profile Compatible`, then `START.cmd`. |

Both v1.6 profiles default to **Loop ×2**. Native ×1 runs without the Loop adapter. The installer enforces `--spec 2` minimum, retains `STRATA_PREFILL_LAYER_MAJOR=0` for T1, and uses automatic layer-major selection in T2/T3. T1 and T2 use `--prefill auto`. Control 0.1.101 no longer enables idle conversation SSD persistence by default. The current kit has been validated offline (package and launch-plan checks), not by a fresh GPU inference test. Reduce context if VRAM is tight; check `q5.engine.log` for diagnostics.

## Local engine comparison · Q5 Loop ×2 (0.2.47 → 0.2.49)

Windows, RTX 5070 Ti (16 GB), 32 GB RAM, 138,240-token configured context. Three synthetic visible-response requests per version, roughly 12K prompt tokens and 384 generated tokens each, deterministic sampling; one run per version. Engine time excludes startup.

| Metric | 0.2.47 | 0.2.49 |
| --- | ---: | ---: |
| Prompt reading (tok/s) | 324.5 | 502.2 |
| Generation (tok/s) | 60.0 | 58.6 |
| Total engine time (s) | 130.3 | 91.4 |

This comparison measures engine behavior, not answer quality or long-context retention. No new ×1/×3 throughput measurements; keep a saved older kit if it performs better on your hardware.

### Upstream

[SC117’s Q5 GGUF shards](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF/tree/f0341d188c5a9b7b1189705216afc071a94646c7/UD-Q5_K_XL) · [Strata 0.2.49](https://github.com/Niko1221/Strata/releases/tag/v0.2.49) · [q4-lite CUDA 13 engine 0.1.101](https://github.com/Niko1221/Strata/releases/tag/v0.2.49) · [Strata Loop adapter](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata)

Windows kit prepared by Sébast242.
