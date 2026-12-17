---
description: "Use a model that runs on your own computer with the Penalty panel."
---

# Local models with Penalty

You can use a model running on your computer to work on the open design in
WireFrameShape's desktop Penalty panel. See [Agent chat](agent-chat.md) for the panel's
controls.

## What you need

- Ollama, LM Studio, or another OpenAI-compatible server running on your computer.
- A model that supports **tool calling**: this lets it ask WireFrameShape to read or
  change the design. On Ollama's model page, look for the **tools** tag, or run
  `ollama show <model>` and look for `tools` under capabilities. Tool support alone
  does not guarantee good results; see the table below.
- Enough graphics memory (VRAM) for the model and its context (the conversation
  and tool instructions). See the table below for sizes.

## Set it up

1. Start your server and load or download the model you want to use.
2. In WireFrameShape, open **Preferences › Penalty › Agents › Add agent…**, choose
   **API endpoint** and the **OpenAI-compatible API**. As **Preset**, choose Ollama, LM Studio, or a custom URL.
3. Enter the server's base URL, such as `http://localhost:11434/v1` for Ollama,
   and the model name. Use **Test**, then press **Add**.
4. Open **Penalty** and select your endpoint. Choose the model in the model
   list if the server provides one.
5. Choose permissions under **Preferences › Penalty › Permissions** or in the panel's **⋯** menu:
   **Ask first** asks before changes and file actions; **Make edits** allows model edits but
   still asks before file actions and replacing the design; **Do everything** never asks,
   including for saving, overwriting, and replacing the design.

<img class="dark-ui" src="assets/wfs/local-models/endpoint.png" alt="The Add agent dialog for an API endpoint, with the Ollama preset and the base URL http://localhost:11434/v1" width="550" height="510">
<img class="light-ui" src="assets/wfs/local-models/endpoint.light.png" alt="The Add agent dialog for an API endpoint, with the Ollama preset and the base URL http://localhost:11434/v1" width="550" height="510">

| | Part | What it is for |
|:-:|---|---|
| <span class="callout-num">1</span> | **Preset** | Ollama, LM Studio or a custom URL |
| <span class="callout-num">2</span> | **Base URL** | Where your server listens |
| <span class="callout-num">3</span> | **Model** | Pick from the models the server offers |
| <span class="callout-num">4</span> | **API key** | Leave empty for a server on your computer |
| <span class="callout-num">5</span> | **Test** | Checks the server answers before you add it |

## Which models work?

These results were measured with a standard test (v1).

| Model | Size / quant | Passed (v1) |
|---|---|---|
| Muse Glimmer 30B | Unsloth UD-Q3_K_XL, 12.4 GB | **11/11** |
| Qwen3.8 27B | Unsloth UD-Q4_K_XL | **11/11** |
| gemma4 (latest, 7.5B) | Q4_K_M, 6.1 GB | **11/11** |
| gemma4:12b | Q4_K_M | 10/11 |
| gpt-oss:20b | MXFP4, 12.8 GB | 10/11 |
| qwen3:14b | Q4_K_M, 8.6 GB | 8/11 |
| qwen3:8b | Q4_K_M | 7/11 |
| qwen2.5:7b | Q4_K_M, 4.4 GB | 4/11 |
| qwen2.5-coder:7b | Q4_K_M, 4.4 GB | 0/11 (writes every call as text) |
| gemma3:4b | Q4_K_M | 0/11 (no tool support: HTTP 400) |
| deepseek-r1:14b | Q4_K_M | 0/11 (never calls a tool) |

For about 8 GB of graphics memory, start with `gemma4` (the default tag, 6.1 GB). With
16 GB, Muse Glimmer 30B or gpt-oss:20b also work well.

## Troubleshooting

- **The model replies with JSON or code, but nothing happens.** It is not calling
  tools well. Try another model from the results above.
- **“HTTP 400 … does not support tools.”** The model lacks tool support. Choose
  one with the **tools** capability.
- **Empty replies.** The context may be too small for the tool instructions.
  Increase the server's context size (`num_ctx` in Ollama), then try a new chat.
- **Slow answers.** The model may be too big for your VRAM and spilling work to
  the CPU. Try a smaller model or a smaller quantization.
