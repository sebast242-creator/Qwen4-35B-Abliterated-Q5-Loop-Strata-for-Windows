# Qwen4 35B · Abliterated UD-Q5_K_XL Loop | ShaetherLm Kit for Strata on Windows

Run SC117's Qwen4-35B-A3B Abliterated UD-Q5_K_XL locally with the **Loop** adapter. Windows kit **v1.4** uses [Strata 0.2.47](https://github.com/Niko1221/Strata/releases/tag/v0.2.47) with **Control 0.1.99** and the **CUDA 13 q4-lite engine 0.1.99**.

**[Get the Windows kit v1.4 from the ShaetherLm 1.8.0 release](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.8.0)** · [SHA-256](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.8.0/ShaetherLm_Strata_Qwen4-35B-A3B-abliterated-UD-Q5_K_XL_LOOPED_Windows_Kit_v1.4.zip.sha)

The Windows app is separate: [Download ShaetherLm 1.8.0](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.8.0/ShaetherLm.1.8.0.exe).

In the release assets, select `ShaetherLm_Strata_Qwen4-35B-A3B-abliterated-UD-Q5_K_XL_LOOPED_Windows_Kit_v1.4.zip`. The ZIP contains the installer, launcher, Loop adapter and expert profile. The installer downloads Strata and the GGUF shards separately and verifies their checksums.

## Local benchmarks · UD-Q5_K_XL

**RTX 5070 Ti (16 GB VRAM) · 32 GB RAM · Windows · Strata 0.2.45 · Engine 0.1.97 · XHigh · 138,240-token context window**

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
| Performance (default) | 90,112 tokens | The default profile balances context and memory use. The benchmarks above use a separate 134,144-token local configuration. |
| Compatible | 8,192 tokens | More VRAM headroom and no fixed resident expert budget. If the default fails, stop Strata and run `INSTALL.cmd -Profile Compatible`, then `START.cmd`. |

Both v1.4 profiles default to **Loop ×2**. The installer automatically enforces `--spec 2` minimum and `STRATA_PREFILL_LAYER_MAJOR=0` for native single-pass launches without the Loop adapter. The T1 layer-major safeguard is retained as a precaution. T1 and T2 use `--prefill auto` while retaining the existing layer-major safeguard. On the previous q4-lite 0.1.97 release, local GPU checks at the starter context of 90,112 tokens verified correct responses in ×1 and ×2 modes. T3 remains unchanged. Check `q5.engine.log` for startup and inference diagnostics.

### Upstream

[SC117’s Q5 GGUF shards](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF/tree/f0341d188c5a9b7b1189705216afc071a94646c7/UD-Q5_K_XL) · [Strata 0.2.47](https://github.com/Niko1221/Strata/releases/tag/v0.2.47) · [q4-lite CUDA 13 engine 0.1.99](https://github.com/Niko1221/Strata/releases/tag/v0.2.47) · [Strata Loop adapter](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata)

Windows kit prepared by Sébast242.
