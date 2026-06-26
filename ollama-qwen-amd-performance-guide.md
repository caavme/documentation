# Ollama + Qwen3.5 9B Performance Guide for AMD GPUs

This guide is written for a local Ollama setup using a GGUF model such as:

```text
Qwen3.5-9B-Q8_0.gguf
```

The specific situation assumed here is:

```text
GPU: AMD Radeon / ROCm or Vulkan backend
VRAM: 12 GB
Model: Qwen3.5 9B Q8_0
Use case: VS Code coding assistant
Problem: model feels slow, VRAM is maxed, context was set very high such as 65k
```

The main recommendation is:

```text
Do not use Q8_0 + 65k context as your default on a 12 GB AMD GPU.
Use it only when you truly need long context.
For daily coding, use Q5_K_M or Q6_K with 8k-16k context.
```

---

## 1. Core concepts

### Model quantization

A GGUF quantization controls how much memory the model weights use and how much precision is retained.

Common practical options:

| Quant | Memory Use | Quality | Speed / Fit | Recommended Use |
|---|---:|---:|---:|---|
| Q8_0 | Highest | Highest | Heaviest | Use only if VRAM has enough headroom |
| Q6_K | High | Very good | Better than Q8 | Good quality-focused coding profile |
| Q5_K_M | Medium-high | Good/very good | Usually best balance | Recommended default for 12 GB cards |
| Q4_K_M | Lower | Good enough | Easier to fit | Long-context or speed fallback |
| Q2/Q3 | Lowest | Noticeably worse | Fastest/smallest | Avoid for coding unless desperate |

For coding, avoid going too low unless you have to. Q5_K_M and Q6_K are usually the best starting points.

### Context length

Context length is the number of tokens the model can keep in memory. More context lets the model see more previous chat history, files, repo content, or tool output, but it also uses more memory.

Ollama currently describes its automatic context defaults by VRAM roughly like this:

```text
< 24 GiB VRAM:     4k context
24-48 GiB VRAM:    32k context
>= 48 GiB VRAM:    256k context
```

Ollama also notes that coding tools, agents, and web-search workflows may require large context, sometimes at least 64k. The important point is that “useful for agent workflows” does not mean “good as the default on a 12 GB card.”

For a 12 GB GPU, 65k context can consume too much VRAM and leave little headroom.

---

## 2. Recommended profiles for a 12 GB AMD GPU

Use multiple Ollama model profiles instead of trying to make one profile do everything.

### Recommended profile table

| Profile | Quant | Context | Purpose |
|---|---|---:|---|
| Fast daily coding | Q5_K_M | 8192 | Normal VS Code chat, quick edits, explanations |
| Balanced coding | Q5_K_M or Q6_K | 16384 | Larger files, better quality, still reasonable VRAM |
| Quality test | Q8_0 | 8192 or 16384 | Compare quality against lower quants |
| Long context fallback | Q4_K_M or Q5_K_M | 32768 | Larger repo/file context when needed |
| Heavy agent/repo mode | Q4_K_M or Q5_K_M | 65536 | Only when long context is actually needed |
| Avoid as default | Q8_0 | 65536 | Too heavy for 12 GB VRAM in most cases |

### Practical recommendation

Start with:

```text
Qwen3.5-9B-Q5_K_M
num_ctx 16384
```

Then compare against:

```text
Qwen3.5-9B-Q8_0
num_ctx 8192
```

If Q5_K_M feels much faster and quality is acceptable, use it as your default.

---

## 3. Create Ollama Modelfiles

Create separate model profiles so you can switch between fast, balanced, and long-context modes.

### Fast daily coding profile

Create a file named:

```text
Modelfile.qwen-fast
```

Contents:

```modelfile
FROM ./Qwen3.5-9B-Q5_K_M.gguf

PARAMETER num_ctx 8192
PARAMETER temperature 0.2
PARAMETER top_p 0.9

SYSTEM """
You are a precise coding assistant. Prioritize correct, working code. Ask clarifying questions only when required to avoid a wrong implementation.
"""
```

Create the model:

```bash
ollama create qwen-coder-fast -f Modelfile.qwen-fast
```

### Balanced coding profile

Create a file named:

```text
Modelfile.qwen-balanced
```

Contents:

```modelfile
FROM ./Qwen3.5-9B-Q5_K_M.gguf

PARAMETER num_ctx 16384
PARAMETER temperature 0.2
PARAMETER top_p 0.9

SYSTEM """
You are a precise coding assistant. Prioritize correct, working code, clear reasoning, and practical implementation details.
"""
```

Create the model:

```bash
ollama create qwen-coder-balanced -f Modelfile.qwen-balanced
```

### Long-context profile

Create a file named:

```text
Modelfile.qwen-long
```

Contents:

```modelfile
FROM ./Qwen3.5-9B-Q4_K_M.gguf

PARAMETER num_ctx 32768
PARAMETER temperature 0.2
PARAMETER top_p 0.9

SYSTEM """
You are a precise coding assistant. You are optimized for larger project context and repository-wide reasoning.
"""
```

Create the model:

```bash
ollama create qwen-coder-long -f Modelfile.qwen-long
```

### Q8 quality comparison profile

Use this only to compare output quality and speed against Q5/Q6.

```modelfile
FROM ./Qwen3.5-9B-Q8_0.gguf

PARAMETER num_ctx 8192
PARAMETER temperature 0.2
PARAMETER top_p 0.9

SYSTEM """
You are a precise coding assistant. Prioritize correct, working code and concise technical explanations.
"""
```

Create it:

```bash
ollama create qwen-coder-q8-test -f Modelfile.qwen-q8-test
```

---

## 4. Measuring tokens/sec with Ollama

The easiest exact measurement is Ollama's built-in verbose output.

Run:

```bash
ollama run qwen-coder-balanced --verbose
```

Then ask a prompt large enough to measure:

```text
Write a 500 word explanation of how DNS works.
```

At the end, Ollama should print stats similar to:

```text
total duration:        ...
load duration:         ...
prompt eval count:     123 token(s)
prompt eval duration:  ...
prompt eval rate:      300 tokens/s
eval count:            450 token(s)
eval duration:         ...
eval rate:             18 tokens/s
```

The most important line is:

```text
eval rate
```

That is your output tokens/sec.

### Prompt eval rate vs eval rate

| Metric | Meaning |
|---|---|
| prompt eval rate | How fast Ollama processes the input prompt/context |
| eval rate | How fast Ollama generates output tokens |

If the model feels slow when reading large files or long chats, look at `prompt eval rate`.

If the model feels slow while typing the answer, look at `eval rate`.

---

## 5. Measuring tokens/sec through the Ollama API

Ollama exposes timing fields in the API response:

```text
eval_count
eval_duration
prompt_eval_count
prompt_eval_duration
```

Durations are reported in nanoseconds.

### Formula

```text
output tokens/sec = eval_count / (eval_duration / 1,000,000,000)
```

```text
prompt tokens/sec = prompt_eval_count / (prompt_eval_duration / 1,000,000,000)
```

### Linux/macOS API test

Requires `jq`.

```bash
curl -s http://localhost:11434/api/generate \
  -d '{
    "model": "qwen-coder-balanced",
    "prompt": "Write a 500 word explanation of how DNS works.",
    "stream": false
  }' | jq '{
    prompt_tokens: .prompt_eval_count,
    output_tokens: .eval_count,
    prompt_tps: (.prompt_eval_count / (.prompt_eval_duration / 1000000000)),
    output_tps: (.eval_count / (.eval_duration / 1000000000)),
    total_seconds: (.total_duration / 1000000000)
  }'
```

### Windows PowerShell API test

```powershell
$body = @{
  model = "qwen-coder-balanced"
  prompt = "Write a 500 word explanation of how DNS works."
  stream = $false
} | ConvertTo-Json

$r = Invoke-RestMethod -Uri "http://localhost:11434/api/generate" `
  -Method Post `
  -Body $body `
  -ContentType "application/json"

[PSCustomObject]@{
  PromptTokens = $r.prompt_eval_count
  OutputTokens = $r.eval_count
  PromptTPS    = $r.prompt_eval_count / ($r.prompt_eval_duration / 1000000000)
  OutputTPS    = $r.eval_count / ($r.eval_duration / 1000000000)
  TotalSeconds = $r.total_duration / 1000000000
}
```

---

## 6. Measuring while using VS Code

VS Code extensions usually call Ollama through the API, but they do not always expose the final Ollama timing fields.

### What to check inside VS Code

Look for an output panel or debug log named something like:

```text
Ollama
Continue
Cline
Roo Code
LLM
Chat
Output
Developer logs
```

If the extension logs the raw Ollama response, look for:

```json
{
  "eval_count": 300,
  "eval_duration": 15000000000
}
```

Then calculate:

```text
300 / 15 = 20 tokens/sec
```

### If VS Code hides the timing fields

Use this workflow:

1. Run the VS Code extension normally.
2. Monitor AMD GPU usage live using the tools below.
3. Benchmark exact tokens/sec separately with `ollama run --verbose` or the API.

This will not give exact tokens/sec inside VS Code, but it will tell you whether the GPU is saturated, VRAM is maxed, or the model is likely memory-bound.

---

## 7. AMD GPU monitoring

### Linux: `amd-smi`

Try:

```bash
amd-smi monitor
```

For process-level GPU information:

```bash
sudo amd-smi process
```

To refresh once per second:

```bash
watch -n 1 'amd-smi monitor'
```

Useful things to watch:

```text
GPU utilization
VRAM usage
Power draw
Temperature
Process list
```

### Linux: `rocm-smi`

Some systems still use `rocm-smi`.

Basic monitoring:

```bash
watch -n 1 rocm-smi
```

More targeted monitoring:

```bash
watch -n 1 'rocm-smi --showuse --showmemuse --showmeminfo vram --showpower --showtemp'
```

Process check:

```bash
rocm-smi --showpids
```

### Windows: AMD Adrenalin

Open:

```text
AMD Software: Adrenalin Edition -> Performance -> Metrics
```

Monitor:

```text
GPU Utilization
VRAM Usage
GPU Power
GPU Temperature
```

AMD Adrenalin also supports performance overlay and logging hotkeys. Common defaults include:

```text
CTRL + SHIFT + O   Toggle Performance Overlay
CTRL + SHIFT + L   Toggle Performance Logging
```

### Windows: Task Manager

You can also use:

```text
Task Manager -> Performance -> GPU
```

Task Manager is useful for a quick look, but AMD Adrenalin is usually better for AMD-specific telemetry.

---

## 8. Ollama GPU checks

Run:

```bash
ollama ps
```

Look for:

```text
PROCESSOR
CONTEXT
```

Ideal case:

```text
100% GPU
```

However, `100% GPU` does not automatically mean the configuration is good. If VRAM is fully maxed, the model may still feel slow because there is no headroom for KV cache, driver overhead, desktop compositor, browser, VS Code, or other processes.

### What maxed VRAM usually means

If VRAM is always near the limit, expect:

```text
slower prompt processing
higher latency
stutters
worse multitasking
possible fallback/offload behavior
less room for other models/tools
```

For a 12 GB card, this is why Q8_0 + 65k context is a poor default even if it technically runs.

---

## 9. Test matrix

Run the same prompt across multiple profiles.

Example prompt:

```text
Write a 500 word explanation of how DNS works. Then provide a Python script that performs a DNS lookup and handles errors cleanly.
```

Test these:

```bash
ollama run qwen-coder-fast --verbose
ollama run qwen-coder-balanced --verbose
ollama run qwen-coder-long --verbose
ollama run qwen-coder-q8-test --verbose
```

Record:

| Model Profile | Quant | Context | Prompt Eval Rate | Eval Rate | VRAM Used | Notes |
|---|---|---:|---:|---:|---:|---|
| qwen-coder-fast | Q5_K_M | 8192 |  |  |  |  |
| qwen-coder-balanced | Q5_K_M | 16384 |  |  |  |  |
| qwen-coder-long | Q4_K_M | 32768 |  |  |  |  |
| qwen-coder-q8-test | Q8_0 | 8192 |  |  |  |  |
| current heavy profile | Q8_0 | 65536 |  |  |  |  |

### Target speed ranges

These are rough practical feel ranges:

| Output Speed | Feel |
|---:|---|
| < 5 tok/s | Painful |
| 5-10 tok/s | Usable but slow |
| 10-20 tok/s | Decent |
| 20+ tok/s | Comfortable |

---

## 10. Troubleshooting decision tree

### Problem: VRAM is maxed

First lower context:

```text
65536 -> 32768 -> 16384 -> 8192
```

If still maxed, lower quant:

```text
Q8_0 -> Q6_K -> Q5_K_M -> Q4_K_M
```

Recommended next move for 12 GB:

```text
Q5_K_M + 16384 context
```

### Problem: prompt eval is slow

Likely causes:

```text
context too high
large prompt/history
large file pasted into VS Code chat
repo/tool context is too large
slow storage/model loading if model is constantly unloaded
```

Fixes:

```text
lower num_ctx
reduce VS Code extension context size
start a fresh chat
use smaller quant
keep model loaded if possible
```

### Problem: output eval rate is slow

Likely causes:

```text
model too large for GPU
quant too heavy
VRAM pressure
backend is Vulkan instead of ROCm/HIP
GPU is power/thermal limited
```

Fixes:

```text
try Q5_K_M or Q4_K_M
lower context
check AMD monitoring tools
check whether ROCm/HIP is available for your GPU
close other VRAM-heavy apps
```

### Problem: VS Code feels slower than terminal

Likely causes:

```text
extension sends huge project context
extension uses a different model/profile than expected
extension includes previous chat history
extension uses tool/agent mode with large prompts
```

Fixes:

```text
verify the model name in the extension settings
reduce extension context settings
use qwen-coder-fast as the default model
use qwen-coder-long only for repo-wide tasks
clear or restart long chats
```

---

## 11. Recommended default setup

For daily VS Code work on a 12 GB AMD GPU:

```text
Default model: qwen-coder-balanced
Quant: Q5_K_M
Context: 16384
Temperature: 0.2
```

For quick edits:

```text
Model: qwen-coder-fast
Quant: Q5_K_M
Context: 8192
```

For large-file or repo-wide tasks:

```text
Model: qwen-coder-long
Quant: Q4_K_M or Q5_K_M
Context: 32768 or 65536
```

For quality comparison only:

```text
Model: qwen-coder-q8-test
Quant: Q8_0
Context: 8192 or 16384
```

Avoid this as your daily default:

```text
Qwen3.5-9B-Q8_0 + 65536 context on 12 GB VRAM
```

---

## 12. Quick command reference

### Show loaded Ollama models

```bash
ollama ps
```

### Benchmark with verbose stats

```bash
ollama run qwen-coder-balanced --verbose
```

### Create model from Modelfile

```bash
ollama create qwen-coder-balanced -f Modelfile.qwen-balanced
```

### Linux AMD monitoring

```bash
amd-smi monitor
```

```bash
sudo amd-smi process
```

```bash
watch -n 1 'rocm-smi --showuse --showmemuse --showmeminfo vram --showpower --showtemp'
```

### Windows AMD monitoring

```text
AMD Software: Adrenalin Edition -> Performance -> Metrics
```

---

## 13. Final recommendation

Use this as your main VS Code model:

```text
Qwen3.5-9B-Q5_K_M
num_ctx 16384
```

Keep this as a secondary long-context model:

```text
Qwen3.5-9B-Q4_K_M or Q5_K_M
num_ctx 32768
```

Only use this when you specifically need to compare output quality:

```text
Qwen3.5-9B-Q8_0
num_ctx 8192 or 16384
```

Avoid this for normal coding on a 12 GB card:

```text
Qwen3.5-9B-Q8_0
num_ctx 65536
```

The best tuning path is:

```text
1. Measure eval rate and prompt eval rate.
2. Lower context first.
3. If still slow or VRAM is maxed, lower quant.
4. Use separate model profiles for fast, balanced, and long-context workloads.
```

---

## Sources

- Ollama Context Length documentation: <https://docs.ollama.com/context-length>
- Ollama API Usage metrics documentation: <https://docs.ollama.com/api/usage>
- Ollama Generate API documentation: <https://docs.ollama.com/api/generate>
- Ollama Modelfile reference: <https://docs.ollama.com/modelfile>
- Ollama GPU hardware support: <https://docs.ollama.com/gpu>
- Ollama Windows support: <https://docs.ollama.com/windows>
- AMD SMI CLI Tool documentation: <https://rocm.docs.amd.com/projects/amdsmi/en/latest/how-to/amdsmi-cli-tool.html>
- AMD Software Adrenalin Performance Metrics: <https://www.amd.com/en/resources/support-articles/faqs/DH3-038.html>
