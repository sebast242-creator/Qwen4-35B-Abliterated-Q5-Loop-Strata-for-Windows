# Qwen4 35B · Abliterated UD-Q5_K_XL Loop | ShaetherLm Kit for Strata on Windows

Run SC117's Qwen4-35B-A3B Abliterated UD-Q5_K_XL locally with the **Loop** adapter. Windows kit **v1.1** uses **Control 0.1.87** from **Strata 0.2.36** and the unchanged **CUDA 13 q4-lite engine 0.1.84**.

**[Get the Windows kit v1.1 from the ShaetherLm 1.6.3 release](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.6.3)** · [SHA-256](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.6.3/ShaetherLm_Strata_Qwen4-35B-A3B-abliterated-UD-Q5_K_XL_LOOPED_Windows_Kit_v1.1.zip.sha)

The Windows app is separate: [Download ShaetherLm 1.6.3](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.6.3/ShaetherLm.1.6.3.exe).

In the release assets, select `ShaetherLm_Strata_Qwen4-35B-A3B-abliterated-UD-Q5_K_XL_LOOPED_Windows_Kit_v1.1.zip`. The ZIP contains the installer, launcher, Loop adapter and expert profile. The installer downloads Strata and the GGUF shards separately and verifies their checksums.

## RTX 5070 Ti test: 127K context · XHigh · Loop ×2

On an RTX 5070 Ti (16 GB VRAM) with 32 GB RAM, Sébast242 tested the Q5 model with **126,976 tokens of configured context**, **XHigh** reasoning and **Loop ×2 (T=2)**. In the capture, the live request shows **88,555 tokens in context** and Strata reports **58.1 tokens/s average generation speed** for the run.

Sébast242 preferred ×2 for this model: ×3 sometimes led to overthinking and repetition. This is a local test, not a full-window stability claim. The kit uses the shorter contexts listed below.

[<img src="console%20qwen4%20q5%20Abliterated%20Loop%20%28set%20x2%2C%20xhigh%2C%20127k%20ctxt%29%20%20.png" width="760" alt="Strata Console showing Loop T=2, 88,555 of 126,976 context tokens and a 58.1 tokens/s run average">](console%20qwen4%20q5%20Abliterated%20Loop%20%28set%20x2%2C%20xhigh%2C%20127k%20ctxt%29%20%20.png)

## Quick start

1. Extract the ZIP to an empty writable folder on an SSD. Allow at least **75 GB free** and use 64-bit Windows with a CUDA 13-compatible NVIDIA driver.
2. Run `INSTALL.cmd`. If a download is interrupted, rerun it in the same folder.
3. Close any other model server using the GPU. Run `START.cmd` and wait for `ready`.
4. In [ShaetherLm](https://github.com/sebast242-creator/ShaetherLm), select **Compatible API** and connect to `http://127.0.0.1:8195/v1`. The model ID is `qwen4-35b-a3b-aether-abliterated-ud-q5_k_xl`. Leave startup to the kit; don’t start a second instance from the app.

## Profiles

| Profile | Configured context | When to use it |
| --- | ---: | --- |
| Performance (default) | 90,112 tokens | The default profile balances context and memory use. The 127K capture above uses a separate local configuration. |
| Compatible | 8,192 tokens | More VRAM headroom and no fixed resident expert budget. If the default fails, stop Strata and run `INSTALL.cmd -Profile Compatible`, then `START.cmd`. |

Both v1.1 profiles default to **Loop ×2** with reasoning enabled; non-thinking normally uses one pass. Check `q5.engine.log` for startup and inference diagnostics.

### Upstream

[SC117’s Q5 GGUF shards](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF/tree/f0341d188c5a9b7b1189705216afc071a94646c7/UD-Q5_K_XL) · [Strata 0.2.36 Control](https://github.com/Niko1221/Strata/releases/tag/v0.2.36) · [Strata 0.2.34 CUDA engine](https://github.com/Niko1221/Strata/releases/tag/v0.2.34) · [Strata Loop adapter](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata)

Windows kit prepared by Sébast242.
