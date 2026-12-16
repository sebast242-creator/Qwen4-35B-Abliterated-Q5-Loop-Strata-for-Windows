<div align="center">

# Qwen4 35B · Strata Windows Kits

**IQ4_XS Loop · Q5_K_XL · Local inference with an NVIDIA GPU**

Choose three-pass reasoning with IQ4_XS Loop, or a higher-bit quantization with Q5_K_XL in standard mode. Both kits prepare a local server for Strata Chat, ShaetherLm or another compatible client.

**[View both model kits on GitHub](https://github.com/sebast242-creator/ShaetherLm/releases/tag/v1.4.3)**

</div>

> **Quick start:** extract your chosen kit to an SSD and run `INSTALL.cmd`. The ZIP contains setup tools; installation downloads the model weights and required runtime separately.

## Choose your kit

| Kit v1.0 | Inference mode | Checksum |
| --- | --- | --- |
| **UD-IQ4_XS Loop** | **3 passes** with reasoning enabled; **1 pass** with reasoning disabled | [SHA-256](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4.3/ShaetherLm_Strata_Qwen4_35B_IQ4_XS_Loop_Windows_Kit_v1.0.zip.sha256) |
| **UD-Q5_K_XL** | **Standard inference**, without the Loop adapter | [SHA-256](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4.3/ShaetherLm_Strata_Qwen4_35B_Q5_Windows_Kit_v1.0.zip.sha256) |

Both use **Unsloth’s standard Qwen4-35B-A3B weights** and Strata’s **text-only Qwen4 engine path**. The separate [SC117 Abliterated Loop kit](https://github.com/sebast242-creator/Qwen4-35B-A3B-Abliterated-UD-IQ4_XS-for-Strata-on-Windows) uses modified weights and a different runtime configuration.

### Hardware and storage

Use **64-bit Windows**, an NVIDIA GPU with a current **CUDA 13-compatible driver**, and an SSD.

| Kit | Model weights to download | Free SSD space for installation |
| --- | ---: | ---: |
| IQ4_XS Loop | **32.0 GB / 29.8 GiB** | About **60 GB** |
| Q5_K_XL | **43.2 GB / 40.2 GiB** | About **80 GB** |

**Reference PC:** RTX 5070 Ti · **16 GB VRAM · 32 GB RAM · SSD**. The maintainer’s **current context setting is 133K**. The original v1.0 profiles start at **121,856 tokens (119K)**; adjust the context in your launcher or client. Earlier reference captures below used those original settings.

These kits install **Strata Terminal 0.2.28 / Control 0.1.75.0** and the **Windows CUDA engine 0.1.74**.

## Install

1. **Extract the selected ZIP** into its own writable folder on your SSD.
2. **Run `INSTALL.cmd`.** The installer downloads Strata and the model files, verifies sizes and SHA-256 digests, and writes the server profile. If interrupted, run it again in the same folder.
3. **Choose one startup method** below: let ShaetherLm manage the server, or launch it from the kit.

If you already have both original GGUF shards for your chosen quantization, open PowerShell in the extracted kit and reuse their folder:

```powershell
# IQ4_XS Loop kit
.\INSTALL.cmd -GGUFDirectory 'D:\Models\Qwen4-IQ4_XS'

# Or, from the Q5 kit folder
.\INSTALL.cmd -GGUFDirectory 'D:\Models\Qwen4-Q5'
```

Keep the chosen model folder available: Strata reads the second shard directly from it. The installer also accepts `-AssetDirectory` for predownloaded runtime assets and `-Port` to change the default port.

## Start Strata · choose one method

### A. Start inside ShaetherLm

In **Settings → Connection → Strata**, select the installed kit folder and its profile:

- **IQ4_XS Loop:** `qwen4-iq4-xs-loop.json`
- **Q5_K_XL:** `qwen4-q5.json`

Click **Start Strata**. Configure the context and response limit in ShaetherLm’s **Model** tab.

<table>
<tr>
<td valign="middle">
<p><strong><a href="https://github.com/sebast242-creator/ShaetherLm">ShaetherLm</a></strong> is a free Windows AI workspace for files, agents, voice, saved sessions and RPG adventures.</p>
<p><strong><a href="https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4.3/ShaetherLm.1.4.3.exe">Download ShaetherLm 1.4.3 · EXE ↓</a></strong> · <a href="https://huggingface.co/spaces/sebast242/ShaetherLm">Explore the workspace</a></p>
</td>
<td width="145" align="center" valign="middle"><img src="https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/main/images/moodpulse%20vision.png" width="125" alt="ShaetherLm Mood Pulse in Vision mode"></td>
</tr>
</table>

### B. Start from the kit

Run **`START-OPTIONS.cmd`** to set the context window, response and thinking budgets, memory reserves and available inference options. The **IQ4_XS Loop** launcher offers **1 pass** for standard inference or **2 or 3 passes** for Loop; **Q5_K_XL** stays in standard mode.

Use **`START.cmd`** to launch with the original kit profile. Once Strata is ready, open **Strata Chat** at the address shown in the console, or connect a compatible client.

In ShaetherLm, choose **Settings → Connection → Compatible API** and use the values below. Use one launch method per server at a time.

| Kit | Local API base URL | Model ID |
| --- | --- | --- |
| IQ4_XS Loop | `http://127.0.0.1:8185/v1` | `qwen4-35b-a3b-ud-iq4_xs` |
| Q5_K_XL | `http://127.0.0.1:8186/v1` | `qwen4-35b-a3b-ud-q5_k_xl` |

<details>
<summary><strong>Response and thinking budgets in Strata Chat</strong></summary>

- **Keep requested response budget** is checked by default. If the requested reply budget exceeds the remaining context space, Strata rejects the request. Clear the checkbox to allow the budget to be shortened to fit.
- To use the launcher’s response budget, enter a positive value there and leave **Max tokens** blank in Strata Chat.
- The response budget includes **reasoning and the final reply**. A **thinking budget of 0** leaves reasoning without a separate cap; the overall response budget still applies.
- Select reasoning effort in **Strata Chat’s own settings**.

</details>

## Recorded reference runs

These earlier runs used the reference PC and a **119K context window**. They illustrate observed workloads, rather than a controlled comparison between the kits. The maintainer’s current context setting is **133K**.

| Kit | Recorded observation |
| --- | --- |
| **IQ4_XS Loop** | One request processed **57,022 prompt tokens** and generated **1,387 tokens at 65.7 tok/s**, with **3 passes**. |
| **Q5_K_XL** | Generation ranged from **56–82 tok/s** across several requests. A reference snapshot showed **26.7 GB of total system RAM in use**. |

Total response time also depends on startup, prompt processing, cache reuse, settings and hardware. Generation speed alone is not the time to complete a request.

<details>
<summary><strong>View the reference screenshots</strong></summary>

### IQ4_XS Loop

![Strata monitor running Qwen4 35B IQ4_XS Loop](https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/main/images/Qwen4-35B-A3B-IQ4_XS_Strata%20LOOPED%20.png)

### Q5_K_XL

![Strata monitor running Qwen4 35B Q5_K_XL](https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/main/images/Qwen4-35B-A3B_Q5_K_XL_Strata%20.png)

</details>

## Sources and licenses

- **Qwen Team:** [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B), the base model.
- **Unsloth:** [Qwen4 GGUF quantizations](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF). The kits pin revision **`85a51187d937d87d799be9a10fa30732ee31432c`**.
- **Strata:** [engine and runtime](https://github.com/Niko1221/Strata), [Qwen4 Loop adapter](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata), [CUDA engine 0.1.74 / release 0.2.26](https://github.com/Niko1221/Strata/releases/tag/v0.2.26), and [Terminal 0.2.28 / Control 0.1.75.0](https://github.com/Niko1221/Strata/releases/tag/v0.2.28).

Prepared by **Sébast242**. Model weights and Loop adapter: **Apache 2.0** · Strata engine: **MIT** · Optional ShaetherLm client: **proprietary freeware**. Credit for upstream work belongs to its respective authors.
