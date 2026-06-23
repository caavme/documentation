# Ollama Modelfile Guide

**Last updated:** 2026-06-23  
**Purpose:** Explain how Ollama `Modelfile` files work, how to create custom Ollama models, and what the supported Modelfile instructions and runtime parameters mean.

Sources used:

- Ollama Modelfile Reference: https://docs.ollama.com/modelfile
- Ollama CLI Reference: https://docs.ollama.com/cli
- Ollama API Reference: https://github.com/ollama/ollama/blob/main/docs/api.md
- Ollama Context Length Reference: https://docs.ollama.com/context-length

---

## 1. What Is an Ollama Modelfile?

An Ollama `Modelfile` is a plain-text blueprint for creating a customized Ollama model. It tells Ollama which base model to use, what default runtime parameters to apply, what system behavior to set, and optionally what prompt template, LoRA adapter, license, or example message history should be included.

A Modelfile is useful when you want to:

- Create a reusable customized version of an existing Ollama model.
- Import a local GGUF model into Ollama.
- Apply a persistent system prompt.
- Set default generation parameters like temperature, context size, and repeat penalty.
- Add few-shot examples using message history.
- Apply a LoRA or QLoRA adapter.
- Package a model configuration so it can be recreated consistently.

---

## 2. Basic Modelfile Format

A Modelfile uses this general format:

```modelfile
# comments are allowed
INSTRUCTION arguments
```

Example:

```modelfile
FROM llama3.2
PARAMETER temperature 0.7
PARAMETER num_ctx 4096
SYSTEM """
You are a concise, technical assistant. Ask clarifying questions when the request is ambiguous.
"""
```

Ollama instructions are not case-sensitive, but uppercase is commonly used for readability.

The `FROM` instruction is required. Other instructions are optional.

---

## 3. Quick Start: Create a Custom Model

### Step 1: Create a file named `Modelfile`

```bash
nano Modelfile
```

Add something like this:

```modelfile
FROM llama3.2
PARAMETER temperature 0.7
PARAMETER num_ctx 4096
SYSTEM """
You are a helpful assistant that explains technical topics clearly and asks clarifying questions before making assumptions.
"""
```

### Step 2: Create the Ollama model

```bash
ollama create my-assistant -f ./Modelfile
```

### Step 3: Run the model

```bash
ollama run my-assistant
```

### Step 4: Inspect the model

View the generated Modelfile:

```bash
ollama show --modelfile my-assistant
```

View model parameters:

```bash
ollama show --parameters my-assistant
```

---

## 4. Starting From an Existing Model

A good workflow is to inspect a known-good model first:

```bash
ollama show --modelfile llama3.2
```

You can copy the output into your own `Modelfile`, then adjust the `SYSTEM`, `PARAMETER`, or other instructions.

When Ollama displays a generated Modelfile, the `FROM` line may point to an internal blob path. For a reusable public Modelfile, replace that blob path with the normal model name and tag:

```modelfile
FROM llama3.2:latest
```

Instead of:

```modelfile
FROM /Users/example/.ollama/models/blobs/sha256-...
```

---

## 5. Modelfile Instructions

### `FROM` Required

Defines the base model or local model file.

Use an existing Ollama model:

```modelfile
FROM llama3.2
```

Use a specific tag:

```modelfile
FROM llama3.2:latest
```

Use a local GGUF file:

```modelfile
FROM ./model.gguf
```

Use a local Safetensors model directory:

```modelfile
FROM ./model-directory
```

Notes:

- For GGUF imports, point directly to the `.gguf` file.
- The GGUF path may be absolute or relative to the Modelfile location.
- For Safetensors imports, point to the model directory, not a single file.
- If you are importing a raw GGUF and receive an error about `config.json`, double-check that your `FROM` line points directly to the `.gguf` file and that the file exists at that path.

---

### `PARAMETER`

Sets default runtime behavior for the model.

Format:

```modelfile
PARAMETER <parameter> <value>
```

Example:

```modelfile
PARAMETER temperature 0.7
PARAMETER top_p 0.9
PARAMETER num_ctx 8192
```

These settings become defaults for the custom model. API calls can still override many of them using the `options` object.

---

### `TEMPLATE`

Defines the full prompt template sent to the model.

Example:

```modelfile
TEMPLATE """{{ if .System }}<|im_start|>system
{{ .System }}<|im_end|>
{{ end }}{{ if .Prompt }}<|im_start|>user
{{ .Prompt }}<|im_end|>
{{ end }}<|im_start|>assistant
"""
```

Common template variables:

| Variable | Meaning |
|---|---|
| `{{ .System }}` | The system message. |
| `{{ .Prompt }}` | The user prompt. |
| `{{ .Response }}` | The model response location. Text after this variable is omitted during generation. |

Important notes:

- Templates are model-specific.
- Incorrect templates can make a model respond poorly or ignore instructions.
- Most users should avoid changing `TEMPLATE` unless importing a model that requires a specific chat format.
- When in doubt, inspect the template from a similar official Ollama model with `ollama show --modelfile <model>`.

---

### `SYSTEM`

Sets the system message used by the model, assuming the template supports it.

Example:

```modelfile
SYSTEM """
You are a senior Linux systems administrator. Provide safe, precise, step-by-step guidance. Ask clarifying questions before making destructive changes.
"""
```

Use `SYSTEM` for persistent behavior such as:

- Tone and style.
- Role or persona.
- Safety rules.
- Output preferences.
- Domain-specific behavior.
- Requirements to ask clarifying questions.

If your system message appears to be ignored, check whether the template includes `{{ .System }}`.

---

### `ADAPTER`

Applies a LoRA or QLoRA adapter to a base model.

Example:

```modelfile
FROM llama3.2
ADAPTER ./adapter.safetensors
```

Or:

```modelfile
FROM llama3.2
ADAPTER ./adapter.gguf
```

Important notes:

- The base model in `FROM` should match the model that the adapter was trained against.
- Using an adapter with the wrong base model can cause erratic or degraded output.
- Adapter paths may be absolute or relative to the Modelfile.

---

### `LICENSE`

Stores the legal license text for the model or configuration.

Example:

```modelfile
LICENSE """
Apache License 2.0
...
"""
```

Use this when distributing a Modelfile or a custom model publicly. Always verify that the base model license, adapter license, and any included files allow your intended use.

---

### `MESSAGE`

Adds example message history to guide the model’s behavior.

Format:

```modelfile
MESSAGE <role> <message>
```

Valid roles:

| Role | Meaning |
|---|---|
| `system` | Alternate way to provide a system-style message. |
| `user` | Example user message. |
| `assistant` | Example assistant response. |

Example:

```modelfile
MESSAGE user Is Toronto in Canada?
MESSAGE assistant yes
MESSAGE user Is Sacramento in Canada?
MESSAGE assistant no
MESSAGE user Is Ontario in Canada?
MESSAGE assistant yes
```

Use `MESSAGE` for few-shot examples when you want to demonstrate response style or task behavior.

---

### `REQUIRES`

Specifies the minimum Ollama version required by the model.

Example:

```modelfile
REQUIRES 0.14.0
```

Use this if your Modelfile depends on newer Ollama features.

---

## 6. Supported Modelfile Parameters

The following parameters are listed in the current Ollama Modelfile reference.

| Parameter | Type | Default listed by Ollama | Example | Meaning |
|---|---:|---:|---|---|
| `num_ctx` | integer | `2048` | `PARAMETER num_ctx 4096` | Sets the context window size, measured in tokens. Higher values let the model consider more input and conversation history, but require more memory. |
| `repeat_last_n` | integer | `64` | `PARAMETER repeat_last_n 64` | Controls how many previous tokens Ollama checks when applying repetition penalties. `0` disables it. `-1` means use `num_ctx`. |
| `repeat_penalty` | float | `1.1` | `PARAMETER repeat_penalty 1.1` | Penalizes repeated tokens. Higher values reduce repetition more strongly. Lower values allow more repetition. |
| `temperature` | float | `0.8` | `PARAMETER temperature 0.7` | Controls randomness. Lower values are more focused and deterministic. Higher values are more creative and varied. |
| `seed` | integer | `0` | `PARAMETER seed 42` | Sets the random seed. A fixed seed can make outputs more repeatable for the same prompt and settings. |
| `stop` | string | none | `PARAMETER stop "User:"` | Defines a stop sequence. When the model emits this sequence, generation stops. Multiple `stop` lines may be used. |
| `num_predict` | integer | `-1` | `PARAMETER num_predict 512` | Sets the maximum number of tokens to generate. `-1` allows generation until a natural stop condition. |
| `draft_num_predict` | integer | varies | `PARAMETER draft_num_predict 4` | Controls speculative draft tokens per step when a draft model is available. `0` disables speculative drafting. |
| `top_k` | integer | `40` | `PARAMETER top_k 40` | Limits token selection to the top K likely tokens. Lower values are more conservative. Higher values allow more variety. |
| `top_p` | float | `0.9` | `PARAMETER top_p 0.9` | Nucleus sampling. Selects from tokens whose cumulative probability reaches `p`. Lower values are more focused. Higher values are more diverse. |
| `min_p` | float | `0.0` | `PARAMETER min_p 0.05` | Filters out tokens whose probability is too low relative to the most likely token. Useful as an alternative or complement to `top_p`. |

---

## 7. Parameter Details and Practical Guidance

### `num_ctx`

Controls how much text the model can consider at once.

Use higher values for:

- Long documents.
- Longer chat history.
- Codebase analysis.
- RAG workflows with large retrieved context.

Tradeoffs:

- Higher context uses more VRAM/RAM.
- Very high context can slow prompt processing.
- Some models support larger context windows than others.
- Ollama's separate context-length documentation notes that larger context length increases memory requirements, and recommends checking allocated context and offload behavior with `ollama ps`.

Example:

```modelfile
PARAMETER num_ctx 8192
```

---

### `temperature`

Controls output randomness.

Common ranges:

| Use case | Suggested range |
|---|---:|
| Deterministic technical answers | `0.1` to `0.4` |
| General assistant use | `0.5` to `0.8` |
| Creative writing or brainstorming | `0.8` to `1.2` |

Examples:

```modelfile
PARAMETER temperature 0.2
```

```modelfile
PARAMETER temperature 0.9
```

---

### `top_k`

Limits sampling to the top K likely next tokens.

Lower `top_k` values make the model more conservative. Higher values allow more variety.

Example:

```modelfile
PARAMETER top_k 40
```

Practical guidance:

- `20` to `40` is common for controlled outputs.
- Higher values can increase diversity but may also increase rambling or less likely phrasing.

---

### `top_p`

Controls nucleus sampling. Ollama considers the smallest set of likely tokens whose cumulative probability reaches `top_p`.

Example:

```modelfile
PARAMETER top_p 0.9
```

Practical guidance:

- Lower values like `0.5` make output more focused.
- Higher values like `0.95` make output more varied.
- `top_p` and `temperature` interact. Increasing both can make output much more creative and less predictable.

---

### `min_p`

Filters token choices based on their probability relative to the most likely token.

Example:

```modelfile
PARAMETER min_p 0.05
```

Practical guidance:

- `0.0` disables the filter.
- Small values like `0.03` to `0.08` can help maintain quality while allowing variety.
- Avoid stacking aggressive `top_p`, `top_k`, and `min_p` settings unless testing carefully.

---

### `repeat_penalty`

Controls how strongly the model is discouraged from repeating itself.

Example:

```modelfile
PARAMETER repeat_penalty 1.1
```

Practical guidance:

- `1.0` means little or no penalty.
- `1.1` is a normal default.
- `1.2` to `1.5` may help if the model repeats phrases.
- Too high can make output unnatural or degrade coherence.

---

### `repeat_last_n`

Controls how many previous tokens are considered for repetition penalty.

Example:

```modelfile
PARAMETER repeat_last_n 128
```

Special values:

| Value | Meaning |
|---:|---|
| `0` | Disable repetition lookback. |
| `-1` | Use the full context window. |

---

### `seed`

Sets the generation seed.

Example:

```modelfile
PARAMETER seed 42
```

Practical guidance:

- Use a fixed seed when testing parameter changes.
- Repeatability can still vary if other settings, model versions, hardware, or prompts change.

---

### `stop`

Defines one or more stop sequences.

Example:

```modelfile
PARAMETER stop "User:"
PARAMETER stop "Assistant:"
```

Practical guidance:

- Use stop tokens that match the model template.
- Avoid overly common words as stop sequences.
- If responses end too early, check your `stop` parameters first.

---

### `num_predict`

Controls the maximum number of output tokens.

Example:

```modelfile
PARAMETER num_predict 512
```

Practical guidance:

- Use lower values for short answers.
- Use higher values for long documents or code generation.
- If answers are being cut off, increase `num_predict`.

---

### `draft_num_predict`

Controls speculative draft tokens when speculative decoding is available.

Example:

```modelfile
PARAMETER draft_num_predict 4
```

Practical guidance:

- Leave this alone unless you understand your model’s draft/speculative decoding setup.
- Set to `0` to disable speculative drafting.

---

## 8. Useful Parameter Profiles

### Precise Technical Assistant

```modelfile
FROM llama3.2
PARAMETER temperature 0.2
PARAMETER top_p 0.8
PARAMETER top_k 30
PARAMETER repeat_penalty 1.1
PARAMETER num_ctx 8192
SYSTEM """
You are a precise technical assistant. Ask clarifying questions before making assumptions. Prefer accurate, step-by-step answers over creative responses.
"""
```

### General Purpose Assistant

```modelfile
FROM llama3.2
PARAMETER temperature 0.7
PARAMETER top_p 0.9
PARAMETER top_k 40
PARAMETER repeat_penalty 1.1
PARAMETER num_ctx 4096
SYSTEM """
You are a helpful general-purpose assistant. Be clear, practical, and concise.
"""
```

### Creative Writing Assistant

```modelfile
FROM llama3.2
PARAMETER temperature 1.0
PARAMETER top_p 0.95
PARAMETER top_k 80
PARAMETER repeat_penalty 1.05
PARAMETER num_ctx 8192
SYSTEM """
You are a creative writing assistant. Provide vivid, original prose while following the user's requested style and constraints.
"""
```

### Long-Context Document Assistant

```modelfile
FROM llama3.2
PARAMETER temperature 0.3
PARAMETER top_p 0.85
PARAMETER num_ctx 16384
PARAMETER num_predict 1024
SYSTEM """
You analyze long documents carefully. Quote only when necessary, summarize accurately, and distinguish facts from assumptions.
"""
```

Adjust `num_ctx` based on the model’s supported context length and your available memory.

---

## 9. Importing a GGUF Model

Create a directory like this:

```text
my-gguf-model/
├── Modelfile
└── model.gguf
```

Example `Modelfile`:

```modelfile
FROM ./model.gguf
PARAMETER temperature 0.7
PARAMETER num_ctx 4096
SYSTEM """
You are a helpful assistant.
"""
```

Create the model:

```bash
cd my-gguf-model
ollama create my-gguf-model -f ./Modelfile
```

Run it:

```bash
ollama run my-gguf-model
```

Troubleshooting GGUF imports:

- The `FROM` line should point directly to the `.gguf` file.
- The file path may be relative to the Modelfile or absolute.
- Do not point `FROM` at a folder unless you are importing a supported Safetensors model directory.
- If the model responds incorrectly, the issue may be the chat template. Try finding the correct prompt format from the model publisher.

---

## 10. Using API Options to Override Modelfile Defaults

The Modelfile sets defaults, but API calls can pass runtime options.

Example `/api/generate` request:

```bash
curl http://localhost:11434/api/generate -d '{
  "model": "my-assistant",
  "prompt": "Explain VLANs in simple terms.",
  "options": {
    "temperature": 0.2,
    "num_ctx": 8192
  },
  "stream": false
}'
```

Example `/api/chat` request:

```bash
curl http://localhost:11434/api/chat -d '{
  "model": "my-assistant",
  "messages": [
    {
      "role": "user",
      "content": "Give me a checklist for configuring backups."
    }
  ],
  "options": {
    "temperature": 0.3,
    "num_predict": 700
  },
  "stream": false
}'
```

The API also supports request-level fields such as `system`, `template`, `format`, `stream`, and `keep_alive`, depending on the endpoint. The `system` and `template` fields can override what is defined in the Modelfile for a specific request.

---

## 11. Best Practices

### Start with a known-good model

Use a model that already works well in Ollama, then customize it.

```modelfile
FROM llama3.2
```

### Change one thing at a time

When tuning, adjust one or two parameters, test, then continue.

### Keep templates model-specific

Do not blindly copy a `TEMPLATE` from one model family to another. A Llama-style template may not work correctly with a ChatML-style model, and vice versa.

### Use `SYSTEM` for behavior, not facts that change

Good use:

```modelfile
SYSTEM """
You are a cautious technical assistant. Ask clarifying questions before giving destructive shell commands.
"""
```

Poor use:

```modelfile
SYSTEM """
Today is January 1, 2024.
"""
```

Avoid embedding stale facts in a persistent system message.

### Keep public Modelfiles portable

Use this:

```modelfile
FROM llama3.2:latest
```

Avoid publishing this:

```modelfile
FROM /Users/me/.ollama/models/blobs/sha256-...
```

### Verify memory impact

Large context windows require more memory. Use:

```bash
ollama ps
```

Check the context and processor/offload status.

### Use stop sequences carefully

Stop sequences are powerful but easy to misconfigure. If output cuts off unexpectedly, inspect your `PARAMETER stop` lines.

---

## 12. Common Problems and Fixes

### Problem: `ollama create` cannot find the model file

Check:

- Is the path correct?
- Is the path relative to the Modelfile location?
- Does the `.gguf` file exist?
- Are you running `ollama create` from the expected directory?

Example:

```modelfile
FROM ./model.gguf
```

---

### Problem: Error mentions `config.json`

Likely cause:

- Ollama may be interpreting the `FROM` path as a model directory rather than a GGUF file.

Check:

- For GGUF, point directly to the file:

```modelfile
FROM ./model.gguf
```

- For Safetensors, point to a supported model directory that contains the expected files.

---

### Problem: The model ignores the system prompt

Check:

- Does the template include `{{ .System }}`?
- Is the API request overriding `system`?
- Did you create the model again after editing the Modelfile?
- Are you running the custom model name, not the base model name?

---

### Problem: The model gives strange or poorly formatted answers

Possible causes:

- Wrong `TEMPLATE` for the model.
- Wrong stop sequences.
- Bad GGUF conversion.
- Adapter does not match the base model.
- Sampling parameters are too aggressive.

---

### Problem: The model repeats itself

Try:

```modelfile
PARAMETER repeat_penalty 1.2
PARAMETER repeat_last_n 128
```

Also consider reducing `temperature`.

---

### Problem: Responses are too short

Try:

```modelfile
PARAMETER num_predict 1024
```

Also check whether a `stop` sequence is ending output early.

---

### Problem: The model is slow or runs out of memory

Try:

```modelfile
PARAMETER num_ctx 4096
```

Instead of a much larger value.

Also check:

```bash
ollama ps
```

If the model is offloading heavily to CPU, reduce context size or use a smaller quantization/model.

---

## 13. Complete Example Modelfile

```modelfile
# Custom technical assistant for Ollama

FROM llama3.2:latest

PARAMETER temperature 0.3
PARAMETER top_p 0.85
PARAMETER top_k 40
PARAMETER min_p 0.05
PARAMETER repeat_penalty 1.1
PARAMETER repeat_last_n 128
PARAMETER num_ctx 8192
PARAMETER num_predict 1024

SYSTEM """
You are a precise technical assistant.

Behavior rules:
- Ask clarifying questions when the user's request is ambiguous.
- Do not assume missing constraints.
- Prefer safe, reversible steps before destructive actions.
- Explain commands before giving them when the task involves infrastructure, servers, storage, networking, or security.
- Be concise, but include enough detail for the user to execute correctly.
"""

MESSAGE user How should I troubleshoot a Linux server that will not boot?
MESSAGE assistant First, confirm the boot mode, recent changes, disk visibility, and whether you have console or rescue access. Avoid reinstalling or modifying partitions until storage health and bootloader state are confirmed.
```

Create and run it:

```bash
ollama create tech-assistant -f ./Modelfile
ollama run tech-assistant
```

---

## 14. Command Cheat Sheet

Pull a base model:

```bash
ollama pull llama3.2
```

Show a model’s Modelfile:

```bash
ollama show --modelfile llama3.2
```

Create a custom model:

```bash
ollama create my-model -f ./Modelfile
```

Run a custom model:

```bash
ollama run my-model
```

Show model parameters:

```bash
ollama show --parameters my-model
```

List installed models:

```bash
ollama list
```

List currently loaded/running models:

```bash
ollama ps
```

Stop a loaded model:

```bash
ollama stop my-model
```

Remove a model:

```bash
ollama rm my-model
```

---

## 15. Recommended Tuning Workflow

1. Start with a working base model.
2. Run it without customization.
3. Inspect its Modelfile.
4. Create your own Modelfile with a clean `FROM` line.
5. Add only a `SYSTEM` prompt first.
6. Test behavior.
7. Add parameters one at a time.
8. Test again with the same prompts.
9. Adjust context only as high as your hardware can comfortably support.
10. Keep a known-good version before experimenting with templates, adapters, or large context sizes.

---

## 16. Minimal Public Template

Use this as a clean starting point for GitHub projects:

```modelfile
FROM llama3.2:latest

PARAMETER temperature 0.7
PARAMETER top_p 0.9
PARAMETER top_k 40
PARAMETER repeat_penalty 1.1
PARAMETER num_ctx 4096

SYSTEM """
You are a helpful assistant. Follow the user's instructions carefully, ask clarifying questions when needed, and avoid making unsupported assumptions.
"""
```
