# LexiSuite

**LexiSuite is a complete, self-contained platform for running AI models on your own hardware, written in Rust from
the kernel up.** One codebase contains the operating system (LexiOS), a kernel designed around inference
(LexiKernel), the inference engine that runs the models on the GPU (LexiEngine), and the browser control panel that
operates all of it (LexiPanel), together with its own virtual machine monitor, training and quantization tools. It
boots from one USB image. Nothing in it depends on a cloud service.

It is not a wrapper around llama.cpp, Ollama, vLLM or PyTorch. The inference engine, its GPU kernels, the scheduler,
the samplers and the HTTP APIs are original Rust and GLSL/CUDA code, and on the cards it is tuned for it is measured
against llama.cpp and Strata, with the build and the date beside every number (see [The numbers](#the-numbers)).

It is developed every day by its author as their own primary AI platform. **As of December 10, 2026, its author has put 1,000 hours of direct work into this project.** The test counts in this file are
those of the current version; every benchmark carries its own date and version.

**Current version: `f13f84e`, 12/12/2026 (Testing Image 29).** The USB image and the download below are this version. New in `f13f84e` (421 changes since `4431349`):
- Qwen4 **drafting is exact on every turn** of a conversation: 24 of 24 agent sessions gave the same text with the draft head as without it;
- **tool calls and the chat, Messages and Responses APIs** hold up through long agent sessions;
- the engine picks its **graphics-card kernels by what the card can do**;
- the Linux boot entry is **Linux 7.4-rc6**;

See [New in version `f13f84e`](#new-in-version-f13f84e-12122026). Every figure and how it was measured is on the [Benchmarks](https://github.com/W61k3r/LexiSuite-Releases/wiki/Benchmarks) page.

**Download:** the USB image `f13f84e` is on [lexipanel.com/download](https://lexipanel.com/download/), on [Hugging Face](https://huggingface.co/Wa1k3r/LexiSuite) and on the [Releases page](https://github.com/W61k3r/LexiSuite-Releases/releases). It passed all nine boot checks, Secure Boot included. The user guide is the [wiki](https://github.com/W61k3r/LexiSuite-Releases/wiki). Flash the image to a USB stick, boot it, and open the address shown on the screen.

<div align="center">

### OS / Kernel / Engine / Panel. Our own code, all Rust.

![Language](https://img.shields.io/badge/language-Rust%202024-b7410e?style=flat-square)
![Rust](https://img.shields.io/badge/rust-1.100.1-b7410e?style=flat-square)
![Lines](https://img.shields.io/badge/Rust-2.60M%20lines-2b6cb0?style=flat-square)
![Crates](https://img.shields.io/badge/crates-553-2b6cb0?style=flat-square)
![Tests](https://img.shields.io/badge/tests-23%2C732%20passed-2b6cb0?style=flat-square)
![GPU](https://img.shields.io/badge/GPU-Vulkan%20%7C%20CUDA-2f855a?style=flat-square)
![License](https://img.shields.io/badge/license-free%20personal%20%7C%20%24100%2Fyr%20commercial-4a5568?style=flat-square)

[What it is](#what-it-is) •
[Why nothing else is like it](#why-nothing-else-is-like-it) •
[The numbers](#the-numbers) •
[What it does](#what-it-does) •
[Architecture](#architecture) •
[Models](#models) •
[Quick start](#quick-start) •
[API](#api) •
[Hardware](#hardware) •
[Security](#security) •
[License](#license)

</div>

---

## What it is

LexiSuite is five products built to work as one system:

| Component | What it is | Read more |
|---|---|---|
| **LexiEngine** | Native Rust inference server: GGUF models on Vulkan, CUDA and CPU, with OpenAI-compatible and Anthropic Messages-compatible HTTP APIs | [Engine API](https://github.com/W61k3r/LexiSuite-Releases/wiki/Engine-API) |
| **LexiPanel** | Authenticated browser control plane for models, instances, GPUs, storage, fleets, training and virtual machines: 1,165 features, 59 guided tasks | [Panel overview](https://github.com/W61k3r/LexiSuite-Releases/wiki/Panel-Overview) |
| **LexiAgent** | An AI agent of our own (`lexi-agent`): reads, edits and runs a project with the model you host, every call behind one gate, commands in a kernel-enforced sandbox, supervised from the Panel. 55 crates, 81,000 lines | [LexiAgent](https://github.com/W61k3r/LexiSuite-Releases/wiki/LexiAgent) |
| **LexiOS** | Rust-first appliance OS that boots straight into the Panel (Linux 7.4-rc6 in the newest image): init, network, firewall, storage, setup, updates | [LexiOS and Secure Boot](https://github.com/W61k3r/LexiSuite-Releases/wiki/Panel-LexiOS-and-Secure-Boot) |
| **LexiKernel** | Rust kernel with a Linux ABI, built around inference workloads; has booted real hardware and served the Panel from it | [Kernels](https://github.com/W61k3r/LexiSuite-Releases/wiki/Kernels) |

This repository holds the releases and the documentation: the images are on the
[download page](https://lexipanel.com/download/) and the guides are in the
[wiki](https://github.com/W61k3r/LexiSuite-Releases/wiki). The source code is not published here. LexiSuite is free for personal use and licensed for commercial use (see [License](#license)); it
is not open source.

Who it is for: anyone who wants to run large language models on hardware they own (one desktop GPU up to a small
fleet) and wants one system to do it, instead of assembling and maintaining a dozen separate projects.

What you get, concretely:

- **Plug in a USB stick, boot, open a browser.** The machine finds its GPUs, checks the engine can use them, and
  shows the Panel on the network. Download a model from the Panel and chat with it or point any OpenAI or Anthropic
  client at it.
- **An engine measured against llama.cpp b12823 and Strata 0.2.23.** On November 28, 2026, on version `d484004`, on the Radeon RX 7900 XTX: a 27B Qwen model generated at 37.87 tok/s against 25.70 tok/s after a 261,896-token prompt; a 32-turn agentic coding session on the same model finished in 207.5 s against 295.4 s. In the release list LexiEngine was ahead in 75 of the 93 comparisons that both engines finished. Another engine was ahead in these: llama.cpp b12823 (CUDA) in generation on Qwythos 9B Q4_K_M, RTX 2060, story / mid / long prompts (49.6 / 49.7 / 48.3 against 47.2 / 46.4 / 40.5 tok/s); llama.cpp b12823 (CUDA) in prompt processing on Qwythos 9B Q4_K_M, RTX 2060, mid / long prompts (1,000.0 / 1,180.4 against 368.7 / 324.7 tok/s); llama.cpp b12823 (CUDA) in generation on Gemma 4 E4B Q4_K_M, RTX 2060, story / mid / long prompts (69.6 / 69.1 / 66.4 against 67.1 / 64.0 / 63.0 tok/s); llama.cpp b12823 (CUDA) in prompt processing on Gemma 4 E4B Q4_K_M, RTX 2060, mid / long prompts (2,471.1 / 2,835.2 against 1,153.5 / 1,230.3 tok/s); llama.cpp b12823 in generation on Nemotron 3.5 Bolt E4B without a draft model, RX 7900 XTX, code / story / mid / long prompts (108.5 / 107.9 / 105.7 / 103.4 against 103.5 / 103.9 / 101.7 / 98.8 tok/s); llama.cpp b12823 in generation on Nemotron 3.5 Bolt 74B-A9B, first request after loading, RX 7900 XTX, code / story / t1 / t2 prompts (9.7 / 15.8 / 15.9 / 16.0 against 2.4 / 4.5 / 5.5 / 12.9 tok/s). The cells without a number say why.
- **An agent of its own.** LexiAgent carries a coding or operations task from request to done with the model on your own card: search, exact edits and multi-file patches with undo, a terminal in a sandbox, careful Git, web pages as data, outside tool servers, skills, slash commands, hooks and plug-ins. One gate decides every call, and every action lands in a chained record.
- **Built for the day the math breaks.** Every signature in the suite is doubled with a second family (lattice or hash-based), key exchange mixes unrelated methods with a pre-shared secret, LexiKernel's boot chain needs a hash-only signature beside RSA, and the owner's approvals can travel over a one-time pad, which no math shortcut, P=NP included, can open.
- **Everything else an AI box needs, in the same GUI:** model library and downloads, per-GPU instances, benchmarks
  against a reference engine, automatic parameter optimization, quantization to fit a card, LoRA training, typed
  decisions with probabilities, agents with per-tool permissions, users and API keys, backups, updates, a fleet view,
  virtual machines with GPU passthrough, a file manager and a terminal.
- **Not only its own engine.** The Panel also runs and manages llama.cpp, vLLM, Camelid, audio.cpp,
  stable-diffusion.cpp and ComfyUI, sets up Hermes agents and Open WebUI against them, and attaches to Ollama, LM Studio
  and any OpenAI-compatible server ([details](#it-also-runs-the-engines-and-front-ends-you-already-use)).
- **Security that is tested, not asserted:** about 5,400 of the 23,684 test functions in the source of `f13f84e` are named for a refusal, a rejection, tampering, bounds, forgery or invalid input.

---

## Why nothing else is like it

Local AI today is an archipelago: an inference server from one project, a chat front end from another, a general
Linux distribution under them, a hypervisor from a fourth, quantization and training scripts from a fifth, and
monitoring bolted on. Each is an island, and the person running the box is the ferry.

LexiSuite is self-contained like an island, but it is the size of a continent: every one of those layers is in one
Rust codebase, built to the same rules, tested together and shipped as one image.

| Layer | What people normally assemble | In LexiSuite |
|---|---|---|
| Kernel | Linux, general purpose | **LexiKernel**: Rust, Linux ABI, inference-first scheduling, VRAM admission, IOMMU required. Linux 7.4 is the other boot entry on the same stick |
| Operating system | Ubuntu, Debian, Proxmox, a NAS distribution | **LexiOS**: boots into the Panel; firewall verified by PID 1; signed updates with rollback; self-test on every boot |
| Inference engine | llama.cpp, Ollama, vLLM, LM Studio | **LexiEngine**: original Rust engine with its own Vulkan and CUDA kernels. Upstream llama.cpp can also be installed from the Panel and run beside it |
| APIs | Whatever the server offers | OpenAI Chat, Completions and Responses, Anthropic Messages, embeddings, rerank, image generation, and typed decisions (`/v1/decide`) |
| Coding and operations agent | A cloud agent with a shell on your machine | **LexiAgent**: our own agent, on your own model, behind one gate and a kernel-enforced sandbox |
| Cryptography | RSA and elliptic curves, from OpenSSL | Our own ML-KEM, ML-DSA, SLH-DSA, LMS and TLS 1.3: every signature in two families, hybrid key exchange, a one-time-pad channel |
| Control panel and chat | Open WebUI, LM Studio, a dashboard, SSH | **LexiPanel**: one authenticated GUI for every operation on the box, including chat |
| Tuning | Hand-edited flags and forum posts | Benchmarks, an optimizer that keeps measured winners, GPU power caps, Fit (requantize a model to a card) |
| Training | Separate Python environments | **LexiML**: LoRA fine-tuning and gate training from the Panel or `lexi-train` |
| Virtual machines | QEMU, Proxmox | **lexi-vmm**: a safe-Rust VM monitor on KVM with virtio devices, VFIO passthrough and snapshots |
| Diagnostics | Logs scattered across tools | Live hardware view, crash evidence kept across restarts, one-click debug kits |
| Fleet | Ansible, scripts | Signed, opt-in remote actions across boxes from one Panel |

What follows from owning every layer:

- **Problems are fixed where they are, not worked around.** When the engine needed the GPU's memory accounting to be
  exact at a 240,000-token context, the allocator, the admission rule and the kernel interface were all in reach.
- **One rule set.** The same permission function decides every page, form and guided-task step; the same fail-closed
  policy applies from the boot loader to an HTTP route.
- **One language.** 2,604,286 lines of Rust in 6,122 files (version `f13f84e`); `unsafe` is confined to drivers, hardware paths and
  FFI boundaries.
- **It can be reasoned about by one person, or one AI.** The whole system is in one repository with one build.

Comparisons in one line each:

- **llama.cpp / Ollama / LM Studio** are inference engines or desktop apps. LexiSuite includes an engine of that
  class and also the OS, kernel, control plane, VM host and tooling around it.
- **vLLM / TGI** are datacenter serving stacks for Python environments. LexiSuite targets owned desktop and
  workstation GPUs and has no Python in the serving path.
- **Open WebUI and similar** are front ends for someone else's engine. LexiPanel operates the whole machine.
- **Proxmox / TrueNAS** are appliance operating systems for VMs and storage. LexiOS is that kind of appliance for
  inference, with its own engine.

---

## The numbers

### Measured on version `f13f84e` (December 12, 2026)

**Accuracy on `f13f84e`.** Measured on December 12, 2026 on the engine as shipped in the image (Qwen4-35B-A3B UD-IQ4_XS, one Radeon RX 7900 XTX):

| Check | LexiEngine `f13f84e` |
|---|---:|
| Ten facts recalled from a 57,204-token prompt | 10 of 10 |
| Ten facts recalled from a 130,591-token prompt | 10 of 10 |
| Ten facts recalled from a 234,993-token prompt | 10 of 10 |
| Ten facts recalled from a 467,827-token prompt | 10 of 10 |
| Tool calls valid against their schemas, 24 agent coding sessions, plain | 121 of 121 |
| The same with the draft head | 120 of 120 |
| Structured requests answered with the right tool and every value right | 90 of 90 |
| Plain questions answered without a tool call | 10 of 10 |

Recall rows: 262,144-token context (524,288 for the 467,827-token prompt) with the rotated 4-bit cache (q4_0h). Agent and structured rows: 65,536-token context, q4_1 cache.

**Speed on `f13f84e`.** Measured on December 12, 2026 on the engine as shipped in the image, model files read from NVMe; one Radeon RX 7900 XTX capped at 291 W, nothing else running. Qwen4-35B-A3B UD-IQ4_XS at a 65,536-token context, 256 tokens written after each prompt, medians of 3 runs; the draft head runs at depth 1. The llama.cpp b13132 column is from December 10, 2026 (same file, card and settings).

| Writes after a prompt of | LexiEngine `f13f84e` | with the draft head | LexiEngine `4431349` | with the draft head | llama.cpp b13132 |
|---|---:|---:|---:|---:|---:|
| 45 tokens | 162.4 tok/s | **199.1 tok/s** | 158.7 tok/s | 193.4 tok/s | 98.0 tok/s |
| 3,659 tokens | 154.7 tok/s | **189.5 tok/s** | 152.2 tok/s | 185.2 tok/s | 96.5 tok/s |
| 14,339 tokens | 152.2 tok/s | **188.9 tok/s** | 151.2 tok/s | 182.1 tok/s | 93.9 tok/s |
| 57,549 tokens | 147.0 tok/s | **178.6 tok/s** | 145.8 tok/s | 174.4 tok/s | 85.0 tok/s |

It reads prompts of 3,659, 14,339 and 57,549 tokens at 2,452, 2,462 and 2,432 tok/s (2,435, 2,490 and 2,448 with the draft head).

**Long context on `f13f84e`.** The same day, 262,144-token context (524,288 for the last row), 256 tokens written, a 4-bit cache of the same size on both engines (rotated q4_0h on LexiEngine, q4_0 on llama.cpp b13132, measured December 10, 2026 on the same card and model file):

| Prompt tokens | First token: LexiEngine | llama.cpp | Reads: LexiEngine | llama.cpp | Writes: LexiEngine | llama.cpp | Writes, drafting: LexiEngine | llama.cpp |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 129,877 | **63.8 s** | 165 s | **2,052 tok/s** | 792 tok/s | **136.9 tok/s** | 78.4 tok/s | **169.1 tok/s** | 89.3 tok/s |
| 250,348 | **129.1 s** | 429 s | **1,947 tok/s** | 586 tok/s | **125.3 tok/s** | 67.9 tok/s | **146.1 tok/s** | 82.4 tok/s |
| 503,973 | **291.5 s** | | **1,760 tok/s** | | **102.4 tok/s** | | **115.4 tok/s** | |

**Qwen3.8 Flash-Next (94 GB) on the same 24 GB card, `f13f84e`.** UD-IQ4_XS at a 262,144-token context with the 4-bit cache: first token 27 s after a 15,998-token prompt, 44 s after 31,997 and 82 s after 63,988, reading at up to 783 tok/s.

| 63,988 | 87.7 / 81.7 s | 80.9 s | 730 / 783 tok/s | 791 tok/s | 14.3 / 14.3 tok/s | 15.1 tok/s |

**MedGemma 2 E4B on `f13f84e`.** Q4_K_M, 65,536-token context, December 12, 2026, against version `ad31b74` (December 6, 2026):

| What | LexiEngine `f13f84e` | LexiEngine `ad31b74` |
|---|---:|---:|
| Writes after a 31 / 3,554 / 13,970 / 56,123-token prompt | **152.1 / 143.0 / 127.2 / 87.2 tok/s** | 148.8 / 140.9 / 125.1 / 86.4 tok/s |
| Reads a 3,554 / 13,970 / 56,123-token prompt | **6,109 / 5,049 / 3,047 tok/s** | 5,834 / 4,798 / 2,942 tok/s |
### Summary

> LexiSuite is a vertically integrated local-AI platform written in Rust: its own inference engine (LexiEngine),
> control panel (LexiPanel), agent (LexiAgent), appliance OS (LexiOS) and kernel (LexiKernel) in one 2.60-million-line codebase that
> boots from a USB image. Its engine is original code. On a Radeon RX 7900 XTX, Qwen4-35B-A3B on version `f13f84e` (December 12, 2026) writes 1.6 to 1.7 times as fast as llama.cpp b13132 (December 10) after prompts of up to 57,549 tokens and reads a 250,348-token prompt 3.3 times as fast. It is free for public, private, personal
> and educational use, and US$100 per instance per year commercially.

No other project ships kernel, OS, engine, panel and agent as one Rust system. Every performance figure carries its date, its version and the competing version.

---

## What it does

### LexiPanel: every operation in one browser GUI

One Panel, one interface: the classic Panel page, with tabs across the top (Status, Models, Run, Optimize, Fleet,
Files, System, Help). Each tab opens a drop-down menu of its pages, and the open tab shows them as a row of sub-tabs.
System holds the subsystem settings (network, firewall, storage and disks, users and access, updates, time,
services, hardware, power, logs and diagnostics, backup, security, VM hosting, terminal). Every page opens inside the
same frame. 1,165 features are recorded in one registry with their tooltips, and Help > Find a feature finds any of
them by name. 58 guided tasks walk through multi-step jobs end to end (serve your first
model, fit a model to this GPU, benchmark fairly against the newest reference build, back up and move the
configuration, join a box and sync a model, boot an installer with GPU passthrough, import a TokenGate checkpoint and
more): each step calls the same routes the pages use, with the signed-in user's own permissions, shows its result
and offers undo where a step can be reversed. One permission rule decides every page, form and task step, so a
viewer is never offered an administrator's page.

| Area | Pages |
|---|---|
| Run models | Instances and parameters, engines and builds (LexiEngine, or an upstream llama.cpp release installed from the Builds tab), model library, download and upload, templates, chat (LexiChat), agents with per-tool permissions |
| Measure and improve | Bench and benchmark comparison, Optimize and the optimization lab, Fit, GPU tuning and power caps, Train, Evaluate, Qualification, Lexification |
| Operate | Status, statistics, metrics, logs, alerts, notifications, incidents, crash evidence, diagnostics and debug kits, hardware, workload, fleet and fabric, network, storage, backups with A/B recovery, maintenance, power options, virtual machines, files, terminal |
| Help | Guided tasks, feature search, the feature reference and the first-run walkthrough |
| Secure and administer | Access (users, roles, API keys), a sealed password vault, LexiGuard, appliance setup, license and media, settings, appearance, release controls |

The Panel also serves OpenAI-compatible and Anthropic Messages-compatible APIs, so existing clients work unchanged.

### It also runs the engines and front ends you already use

LexiEngine is the suite's own inference engine, but the Panel is not tied to it. From the same GUI it downloads,
builds, starts, monitors, benchmarks and tunes other engines, one or several per GPU, next to LexiEngine:

| What | How LexiPanel works with it |
|---|---|
| **llama.cpp** (`llama-server`) | Downloads or builds upstream releases, starts an instance per GPU, edits every server option with built-in help, benchmarks and auto-tunes it, and compares it with LexiEngine on your own model. LexiOS carries its own runtime libraries so upstream builds start unchanged. |
| **vLLM** | Managed as an engine with its own instances, batching settings and benchmarks. |
| **Camelid** | Managed as an engine: download, instances, benchmarks. |
| **audio.cpp** | Speech and audio models as managed instances. |
| **stable-diffusion.cpp and ComfyUI** | Image and video generation as managed instances. |
| **Hermes agents** | A setup check per instance: context per conversation, chat template and tool-call support, with the exact settings Hermes needs. |
| **Open WebUI and other chat front ends** | One gateway address and key for every running instance, a ready-made start command for Open WebUI, and import of Open WebUI conversations into the Panel's own chat. |
| **Servers you already run** | Ollama, LM Studio, KoboldCpp, text-generation-webui, SGLang, Lemonade Server and any OpenAI-compatible server are detected and can be added as endpoints. |

None of these is bundled in the USB image; the Panel fetches or connects to them when you ask. Each keeps its own
license.

### LexiEngine: inference

- **Back ends:** Vulkan (AMD, Intel, NVIDIA), CUDA and CPU, measured on real cards; HIP, Metal and others are in the
  tree. GGUF models; model code covers Llama, Mistral/Phi, Qwen and Gemma (including hybrid DeltaNet/attention
  Qwen3.5 and 3.8), DeepSeek/GLM, gpt-oss, hybrid state-space models and the looped mixture-of-experts Inkling 2.
- **Speed features:** multi-token prediction (MTP) speculation for greedy and sampled requests, n-gram speculative
  decoding, a paged multi-sequence KV cache, a cross-request prefix cache, shape-cached graph fusion, batched prompt
  passes and attention on the GPU's matrix cores, 16-bit and latent caches, and tuned RDNA3 decode kernels.
- **Long context:** contexts up to 1,048,576 tokens are accepted; a 262,144-token context on a 27B model and
  524,288-token contexts on a 9B model and on Inkling-2-Mini are measured on one 24 GB card. No fixed memory budget: the engine sizes itself
  from the card.
- **Adapters:** GGUF LoRA adapters and control vectors, loaded at start or selected per request.
- **TokenGate:** learned prefill token gating (arXiv 2610.26754). Imports a published PyTorch checkpoint and serves it, trains new gates, and has gate kernels for the CPU, Vulkan (passing on the RX 7900 XTX) and CUDA (passing on the RTX 2060). The Panel imports, binds, trains and compares gates.

### LexiAgent: an agent of our own

`lexi-agent` carries a task from request to done with the model you host on LexiEngine: it plans, searches and reads a project, knows its symbols without a language server, makes exact edits and multi-file patches as one undoable transaction, runs commands in a terminal inside a kernel-enforced sandbox, uses Git with fixed argument lists, fetches web pages as data, and calls outside Model Context Protocol tool servers. It picks up skills, slash commands, hooks and plug-ins in the formats people already use. One gate decides every call, a shield contains text that tries to give orders, secrets are removed before the model sees them, and every action goes into a chained record. The Panel's LexiAgent page (System, Software) starts, answers and stops supervised sessions against a model instance you choose. Details: [New in version `ad31b74`](#new-in-version-ad31b74-1262026).

### Typed decisions

`POST /v1/decide` turns a model into a decision engine: yes/no, a 0-5 score, or one choice among 2-256 options,
answered in a single forward pass with a probability for every option. Decision heads (closed-form heads on hidden
states and rank-32 LoRA decision adapters) and an Auto-fit policy pick the readout. On the 7900 XTX with Qwen3.8 27B
and a rank-32 adapter, all 60 cases of a small synthetic labeled set were correct with an expected calibration
error of 0.72% (7.89% without the adapter). This is a functional check, not a general calibration claim.

### Memory tiering and engram offload

Models larger than VRAM are placed tier by tier, explicitly:
- `--engram-tier auto|ram|nvme|gpu:device` places per-layer n-gram embedding tables ("engrams", 27 GB in some models)
  in RAM, on NVMe or on a chosen GPU.
- `--expert-placement auto|gpu|ram|split`, an expert cache and GPU warm sets place mixture-of-experts weights.
- Tiered execution keeps parameters at home in CPU memory with a bounded GPU LRU, schedule-ahead staging and
  optional NVMe spill; a strict memory planner does layer offload.
- Placement modes that are not wired for a model fail closed with a reason instead of silently running slower.

### An AI-first OS

LexiOS exists to run models, nothing else. It boots straight into the Panel, finds the GPUs and their drivers,
checks that the inference engine can use them, and keeps the system small enough to reason about. LexiKernel goes
further and puts inference into the kernel's own design: an inference-first scheduling policy, serialized VRAM
admission with pinned inference allocations and explicit LRU migration, kernel-mediated KV block residency across
VRAM, pinned host memory and storage, a read-mostly page cache for model files, GPU telemetry and tuning, and a
versioned `/dev/lexi-inference` interface for engines.

### Visibility and diagnostics

- **Live view:** a live hardware view streamed to the browser (CPU, memory, GPUs with clocks, power, temperatures and
  VRAM), per-instance status, statistics and metrics, logs, alerts, notifications and incidents.
- **Consoles:** both kernels draw a status console on the machine's own screen: the Panel address, network, GPU
  devices and runtime, storage, Secure Boot and signing state, and the boot self-test summary.
- **Self-test:** every LexiOS boot runs a self-test and records each check as passed, blocked or not run, with the
  reason, instead of claiming more than it proved.
- **Debug kits:** one click collects a boot collection (hardware, PCI, ACPI tables, IOMMU state, kernel and
  LexiKernel logs, firmware, storage, engine capabilities and topology, the self-test and the Panel's failed-request
  log) into one archive with a manifest, and never includes credentials.
- **Evidence over guesses:** crash evidence is kept across restarts, LexiKernel writes its own log partition on the
  boot stick, and engine start failures name their cause (for example the missing library).

### Tuning, optimizing and fitting

- **Fit:** explains any GGUF (tensor types, sizes, where they will live) and plans requantization to fit a target
  card, with recipes. The quantization tools include Hessian-aware grid initialization, GSQ, RCO (Riemannian
  constrained optimization of per-tensor quantization types), resumable calibration with activation Grams and BF16
  teacher targets, and quality evaluation.
- **Optimize:** runs benchmark suites over parameter profiles and keeps the measured winners; Lexification probes the
  hardware, plans an inference strategy and qualifies it.
- **Tune:** GPU power caps and tuning, boot-time power profiles, and a host inference profile (huge pages, pinned
  decode threads) that the engine reads but never writes.

### Virtual machines

`lexi-vmm` is the suite's own virtual machine monitor on KVM, written in safe Rust: every crate of the VM host forbids
`unsafe`, and its system calls go through one documented wrapper crate. It boots Linux directly or through UEFI
firmware, builds ACPI tables, and provides virtio block (raw and qcow2 images), network (a tap device or built-in
user-mode NAT with DHCP and DNS), console, RNG, balloon and vsock devices, VFIO device assignment and snapshots. The
monitor runs sandboxed (descriptor hygiene, identity drop, no new privileges) and is driven through a control socket.
The Panel's Virtual machines page creates and boots VMs with either runner (QEMU stays available) and shows guest
metrics and a live console.

### Training

LexiML trains and fine-tunes inside the suite: reproducible, backend-independent training with cached forward and
gradient graphs, optimizers and LoRA fine-tuning, plus TokenGate gate training. Training jobs run from the Panel's
Train page or `lexi-train`.

---

## Architecture

```mermaid
flowchart TB
    subgraph clients [Clients]
        B[Browser]
        A[API clients]
    end

    subgraph panel [LexiPanel]
        P[Auth, instances, models, storage, fleet]
        VM[VM host: lexi-vmm on KVM]
    end

    subgraph engine [LexiEngine]
        H[HTTP APIs]
        S[Scheduler and sampling]
        M[Model graphs: Qwen, Gemma, Inkling]
        V[Vulkan]
        C[CUDA]
        U[CPU]
    end

    subgraph os [LexiOS]
        O[Init, network, firewall, storage, setup, updates]
    end

    subgraph kernels [Kernel, chosen at boot]
        L[Linux 7.4]
        K[LexiKernel]
    end

    subgraph hw [Hardware]
        G[GPUs]
        N[NVMe, USB, NICs]
    end

    B --> P
    A --> H
    P --> H
    H --> S --> M
    M --> V & C & U
    P --> O
    P --> VM
    O --> L & K
    V & C --> G
    L & K --> N
```

### How the source is organized

The source tree is not in this repository; this is its layout, for orientation.

```text
.
├── lexipanel-rs/
│   ├── crates/
│   │   ├── lexi/            Panel server and CLI tools
│   │   ├── lexi-gui/        Browser UI, compiled to WebAssembly
│   │   ├── installer/       Panel installer
│   │   ├── lexi-debugkit/   Support and boot diagnostics
│   │   ├── lexi-guard/      Tool permission gate
│   │   ├── lexi-hwinfo/     Hardware inventory
│   │   ├── lexi-vm/         VM support
│   │   └── xtask/           Build and release tasks
│   ├── engine/              LexiEngine and the VM host, 176 crates
│   ├── deploy/              Install scripts and packaging
│   └── third-party-licenses/
├── lexios/
│   ├── lexikernel/          LexiKernel: 107 crates
│   │   ├── crates/          Kernel subsystems
│   │   └── drivers/         NVMe, AHCI, xHCI, USB, virtio, NICs, GPU blocks
│   ├── tools/               LexiOS userland, 52 crates
│   ├── .lexios/             Policies, configuration, fixtures
│   └── third-party-licenses/
├── docs/                    Test fixtures and the wiki pages the tests and the wiki generator read
└── tools/                   Build helpers
```

---

## New in version `f13f84e` (12/12/2026)

**421 changes since Testing Image 28 (`4431349`, December 10). Qwen4 drafting keeps the answers: with its own draft head the engine solved the same 23 of 24 agent coding tasks as without it, and all 120 of its tool calls were valid. Structured requests: 90 of 90 came back as the right tool call with valid JSON that matches its schema, on the engine as shipped. LexiEngine now trains adapters on packed model files with its own code. Tool calls and the chat, Messages and Responses APIs hold up through long agent sessions, and the engine picks its graphics-card kernels by what the card can do. The Linux boot entry is Linux 7.4-rc6.**

The complete list of changes is on [Every change in f13f84e](https://github.com/W61k3r/LexiSuite-Releases/wiki/Changes-f13f84e).

### Drafting

Qwen4-35B-A3B drafts a token ahead with the model's own draft head, and the main model checks it.

- **Drafting.** Measured on December 12, 2026 on the engine as shipped in `f13f84e`, with Qwen4-35B-A3B UD-IQ4_XS: 24 agent coding sessions (4 tools, up to 12 turns, 65,536-token context), once plain and once with the model's own draft head one token ahead. Both ways 23 of 24 tasks were solved and every tool call was valid against its schema (121 of 121 plain, 120 of 120 drafting); 21 of the 24 sessions were word for word the same on every turn.
- Gemma 4 and Maxwell drafting follow the same rule.
- `/health` and `/v1/models` say whether drafting is on, and `--spec-type none` turns it off.

### Structured requests

- Measured on December 12, 2026 on the engine as shipped in `f13f84e`, with Qwen4-35B-A3B UD-IQ4_XS (65,536-token context, one request at a time): 90 requests that each need one tool call with arguments matching a JSON schema came back with 90 of 90 calls to the right tool, once, with valid JSON that matches the schema and the expected values; 10 of 10 plain questions were answered without a tool call.

### Training adapters in the engine's own code

- LexiEngine's own Rust code now trains low-rank adapters (LoRA) directly on packed model files: the IQ4_XS and Q6_K base weights stay packed while the adapter's gradients run through them, including the grouped products of a mixture-of-experts model. The backward passes of the routed-expert and attention blocks and the AdamW optimizer are part of it, checked end to end on a small model in the same mixed layout.
- It is in the engine's source as a library with its tests (`lexi-ml-train`, `lexi-engine-train-kernels`): 98 tests passed, none failed, on `f13f84e`.

### Speed

Measured on version `f13f84e` (December 12, 2026) on one Radeon RX 7900 XTX, with Qwen4-35B-A3B UD-IQ4_XS at a 65,536-token context (3 runs a cell, medians): 162.4 tokens a second writing after a 45-token prompt and 147.0 after 57,549 tokens, 199.1 and 178.6 with the model's own draft head, and 2,432 to 2,462 reading a prompt. llama.cpp b13132, measured on December 10 on the same file and card, wrote 85.0 to 98.0 tokens a second, and 100.2 to 110.9 with its own draft mode at depth 1. At long context, with the rotated 4-bit cache (q4_0h) and one run a cell: after a 250,348-token prompt LexiEngine gave the first token in 129.1 seconds and wrote 125.3 tokens a second (llama.cpp b13132 with q4_0 on December 10: 429.0 seconds and 67.9); after 129,877 tokens, 63.8 seconds and 136.9 (llama.cpp: 164.6 and 78.4); after 503,973 tokens at a 524,288-token context, 291.5 seconds and 102.4. Qwen3.8 Flash-Next (94 GB, on the same 24 GB card, 262,144-token context) gave the first token 27.2 to 27.5, 43.6 to 45.0 and 81.7 to 87.7 seconds after prompts of 16k, 32k and 64k tokens (two runs each). MedGemma 2 E4B wrote 152.1 tokens a second after a 31-token prompt and 87.2 after 56,123 tokens.

[Benchmarks](https://github.com/W61k3r/LexiSuite-Releases/wiki/Benchmarks) has the method and the tables.

### Tool calls and the APIs

- **Tool calls.** Argument text may spell a call marker, a closing tag or `[TOOL_CALLS]` without cutting the call. Several calls in one reply keep their written order, text between and after calls is kept, and a streamed call only grows. This covers the Qwen, Mistral, Harmony, GLM and Gemma 4 call styles.
- **Schemas.** Strict schemas refuse values that could hold undeclared fields, a required tool is prompted one way, members come in the order the schema declares, and a reference to a reference is followed.
- **Messages API.** A reply with calls stops with `tool_use`, the final stream event carries the whole usage, and a stream that fails ends with an error.
- **Responses API.** Tool history reaches the model's own template, the model's thought stays out of the answer on every path, and a timeout ends with a failed response.
- **Chat and completions.** Streams show prompt progress while a long prompt is read, and a timeout is closed with `[DONE]`.
- **Chat templates.** More of the template language is read as the reference renderer reads it: `for` with `else`, mapping literals, float and exponent literals, `lstrip_blocks`.

### Graphics cards

- **Kernels by capability.** A Vulkan device is chosen on its capabilities, never on its name. Each compute kernel is admitted on what it needs from the device; where a device cannot run one, the engine takes another kernel or refuses the model by name at load.
- **Card memory.** When the card's preferred memory heap is full, a new block may go to another heap the card can use, instead of failing.
- **Qwen4 on a slow drive.** The n-gram table goes to host memory by itself when it fits or when the model file is on a slow drive, and gives the memory back to the routed experts when they need it.

### The Panel

- **Chat.** Chat keeps following the instance through a model or engine switch, also for a model split over several files. One model listed under two names is one model. A running engine that lists no model yet is shown as loading.
- **Models.** A model that is a link to a file elsewhere is refused when it is saved or started, with the advice to copy or hard-link it, in the page's language.
- **Languages.** Language menus give the English name first, then the language's own name.
- **Remote control.** `lexi-ctl` drives a Panel on another machine over https, trusting it by its certificate fingerprint, and never sends its token over plain http to another machine.
- **Virtual machines.** A guest reaches the host's own loopback services only when they are named on the VM page's new "Guest may reach" list. A forced stop reports the machine stopped once it has really ended.
- **NVIDIA readings.** NVML is opened when `LEXI_HWINFO_NVML=1` is set, and one session is kept for the life of the Panel.

### Linux 7.4-rc6

The **2 LexiOS on Linux 7.4** boot entry runs the unmodified upstream tag `v7.4-rc6`. The image names its Linux entry from the kernel it was built with.

### Tested

421 changes since `4431349`. 2.60 million lines of Rust. 23,732 tests passed on this version, none failed:

| Workspace | Passed | Failed |
|---|---|---|
| LexiEngine | 8,199 | 0 |
| Panel | 6,545 | 0 |
| LexiOS with LexiKernel | 8,988 | 0 |

The image passed all nine boot checks, Secure Boot included.

### Download

- `LexiSuite-f13f84e-secureboot-dev.img.xz`, 1012 MiB, SHA-256 `78483dbd365aa2dcd1249d03fa09327771a74ea9516975e2aaed3dcb7f6b04f8`. It is on the [download page](https://lexipanel.com/download/), on [Hugging Face](https://huggingface.co/Wa1k3r/LexiSuite) and on the Releases page.
- Secure Boot: the image is signed with the same development certificate as the earlier testing images, so a PC that started one of those with Secure Boot on starts this one as it is.

## Models

Architectures served per backend, as reported by `lexi-engine --accelerator-capabilities-json`:

| Architecture | CPU | Vulkan | CUDA |
|---|:-:|:-:|:-:|
| Qwen3 | Yes | Yes | Yes |
| Qwen3.5 / 3.8 hybrid | Yes | Yes | Yes |
| Gemma 4 | Yes | Yes | Yes |
| DeepSeek-V2 | Yes | Yes | Yes |
| Maxwell (`maxwell_moe`) | No | Yes | No |
| Inkling 2 (`inkling2_loop`) | No | Yes | No |

Measured here: Q4_K_M, IQ4_XS, Q8_0, F16 and the 4-bit float format NVFP4 (Inkling 2 experts). Speculative decoding uses
the draft head embedded in MTP models. Also in the tree, at earlier stages: embeddings and reranking,
vision, speech, image generation and native quantization tools.

---

## Quick start

### Install from the USB stick

Write the image to a stick ([lexipanel.com/download](https://lexipanel.com/download/)), then boot the stick
(LexiOS starts the Panel; open the `https://` address shown on the screen and compare the certificate fingerprint it prints). From the booted stick, the Panel's Storage tab can
install LexiOS to an internal disk ([Install to disk](https://github.com/W61k3r/LexiSuite-Releases/wiki/Install-To-Disk); in the image since `45f8ce5`, 11/29/2026; tested in a virtual machine only).
Or install the Panel and engine on a computer that keeps its own operating system, from the stick's `LEXISUITE` volume:

| System | On image `f13f84e` | Guide |
|---|---|---|
| Linux (x86_64, systemd) | `linux/lexisuite-install` (install for one user or all users, run from the stick, upgrade, roll back, uninstall, check) and the stick writer `linux/lexisuite-flash` | [Install on Linux](https://github.com/W61k3r/LexiSuite-Releases/wiki/Install-On-Linux) |
| Windows 10 / 11 (x64) | `windows/LexiSuite-Setup.exe`, the stick writer `windows/lexisuite-flash.exe`, and the Panel and engine in `suite/windows-x86_64/`; built and its tests run on the build machine, untested on a Windows PC so far | [Install on Windows](https://github.com/W61k3r/LexiSuite-Releases/wiki/Install-On-Windows) |

### Source

Install from the image as above. The version in each image was built with Rust 1.100.1.

---

## API

LexiEngine speaks the APIs existing clients already use.

| Endpoint | Purpose |
|---|---|
| `POST /v1/chat/completions` | Chat, streaming or not |
| `POST /v1/completions` | Text completion |
| `POST /v1/responses` | Responses API |
| `POST /v1/messages` | Messages API, with `count_tokens` |
| `POST /v1/embeddings` | Embeddings |
| `POST /v1/rerank` | Reranking |
| `POST /v1/images/generations` | Image generation |
| `GET /v1/models` | Loaded models |
| `GET /health` | Health |
| `GET /metrics` | Metrics |

```bash
curl http://127.0.0.1:8080/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"local","stream":true,"messages":[{"role":"user","content":"Hello"}]}'
```

A request larger than the context window gets an HTTP 400 stating the reason, and the server keeps serving.

---

## Hardware

### Tested GPUs

| GPU | API | Result |
|---|---|---|
| Radeon RX 7900 XTX | Vulkan | Primary target, every performance row in this file |
| GeForce RTX 2060 | CUDA | Supported; not re-measured on this source |
| Intel UHD 630 / Gen9 | Vulkan | Engine runs through ANV |

### LexiKernel requirements

- x86-64 with an active IOMMU: Intel VT-d or AMD-Vi. There is no boot without one, by design.
- xHCI USB.
- A supported network device, plugged in before boot.

| Driver | Devices | Proven on |
|---|---|---|
| `intel-nic` | e1000, e1000e, igb | QEMU, both IOMMU types, load tested |
| `intel-nic` | I219 | ThinkPad P71, real hardware (11/03/2026) |
| `virtio` | virtio net and block | QEMU, both IOMMU types, load tested |
| `realtek-nic` | RTL8125B 2.5G, RTL8168/8169 | RTL8125B on an MSI X570 board (11/12/2026): DHCP, Panel served to another machine. RTL8168/8169: emulated chip in unit tests only |
| `xhci`, `usb-class` | USB host and USB storage | ThinkPad P71, real hardware (11/03/2026) |
| `nvme`, `ahci` | Storage | QEMU |

The 2.5G RTL8125B driver runs on the chip's built-in microcode, and refuses other RTL8125 revisions.

---

## Security

The ethos: **refuse what cannot be proven safe, and prove the refusals.** Every layer checks its inputs and fails
closed, and the test suite spends as much effort on what must be refused as on what must work.

**By the numbers (this source):**
- 481 of 597 crate roots forbid `unsafe` outright and 29 more deny it; `unsafe` is confined to 255 of 5,899 Rust files
  (drivers, the kernel's hardware paths, the VM host's system-call wrapper and FFI boundaries).
- 23,684 test functions (version `f13f84e`), of which about 5,400 are named for refusal, rejection, tamper, bounds, forgery or invalid-input cases.

**Cryptography that does not rest on one problem** (version `990f5c8` and later)
- Our own Rust implementations of ML-KEM (FIPS 203), ML-DSA (FIPS 204), SLH-DSA (FIPS 205), LMS with HSS (SP 800-208), SHA-3 and Shamir secret sharing, every parameter set checked against the official test files and an independent implementation.
- Every signature is doubled across two families and both must verify: updates, the trust store, provenance, enrollment, image identity, licenses, evidence, release decisions, fleet actions and the Panel's certificates.
- Key exchange in our own TLS 1.3 and in LexiOS's SSH combines the hybrid group, unrelated exchanges and a pre-shared secret; vault keys are wrapped so one broken algorithm opens nothing; key backup is a set of printed shares (3 of 5).
- LexiKernel requires an SLH-DSA-SHA2-256s signature beside RSA on every owner-signed boot object once the owner's key is pinned.
- The owner's approvals can travel over a one-time pad made from a hardware randomness source: safe even if P equals NP.
- The release gate refuses any new use of RSA or a curve alone.

**LexiAgent**
- One gate decides every tool call; a project's settings can only narrow the person's rules; approvals are typed by a person.
- Commands run in a kernel-enforced Linux sandbox (macOS confinement as well) that reaches the network only through a proxy and dies with the session.
- Secrets are removed before the model sees them; text that tools return is contained as data; every action lands in an append-only chained record a reader can verify; a red-team corpus runs against the assembled session parts.

**Boot and kernel**
- Secure Boot chain signed with the LexiSuite development certificate; tampered kernels and rollback files are
  refused, and LexiKernel creates and verifies its own anti-rollback state in firmware.
- An IOMMU is required: network drivers refuse to bind without isolated DMA.
- Unknown hardware revisions and unsupported shapes are refused, not guessed at.

**OS**
- The firewall is verified by PID 1 at boot, and the boot fails closed without it.
- Executables are admitted only from the verified image; a self-test on every boot reports what it could and could
  not prove.

**Panel**
- Passwords are hashed with scrypt; access is by roles (admin, operator, models, backups and more) and scoped API
  keys; mutating requests are origin-checked, rate-limited and audit-logged; a Content-Security-Policy limits
  scripts and styles to the Panel itself.
- A sealed password vault, a home-rooted file manager with read-only system folders, and an admin-only terminal.
- LexiGuard is a deterministic, fail-closed gate in front of agent tool execution: tool calls run only under policy,
  and calls that need a person wait for one.
- One permission function decides every Panel page, form and guided-task step; tests cover
  a multi-user administrator, a viewer, the single-user owner on the machine itself and an unauthenticated caller.
- First-boot enrollment from another computer needs the setup code shown on the machine's own console (both
  kernels); a browser on the machine itself may leave it out, but a code it sends must be right.
- Failed requests are logged, so a debug kit records GUI failures; debug kits never collect credentials.

**Engine**
- The inference server refuses non-loopback cleartext listeners and points remote users to a TLS front end.

**Updates and builds**
- Updates use Ed25519-signed manifests with bounded inputs and rollback state.
- Release builds remap paths, and media builds are scanned for private strings. Development images carry a public
  SSH key only; release images refuse the option.

## Reliability and redundancy

- A supervisor starts services in dependency order, restarts them under policy, and stops descendants before their
  parent; a hardware watchdog is used when the platform has one (WDAT or iTCO).
- Crash evidence is committed to storage before a restart, and the Panel's Crashes page shows it.
- Backups with A/B verification and recovery; configuration backup, restore and transfer.
- Safe restarts drain requests first; the fleet view manages several boxes.
- Two inference engines (LexiEngine and upstream llama.cpp) behind the same Panel.
- Every engine decode change of 11/06 keeps an environment switch, so it can be turned off without a rebuild.
- A client that disconnects cancels its generation, streaming or not, so abandoned requests stop using the GPU.

---

---

## License

Free for public, private, personal and educational use. Commercial use is **US$100 per instance per year**, which
includes support and priority fixes for problems specific to your hardware and setup. There are no license keys or
usage checks: commercial users are trusted to buy what they use. See
[LICENSE](LICENSE).

Copyright (c) 2026 LexiPanel.

Third-party components keep their own licenses and are credited in [Third-party credits](https://github.com/W61k3r/LexiSuite-Releases/wiki/Third-Party-Credits) and, inside every image, under
`/usr/share/licenses`. Linux 7.4-rc6, included in the newest LexiOS image (tag `v7.4-rc6`, unmodified), is licensed under GPL-2.0; its corresponding source is
provided on request to `source@lexipanel.com`.

<div align="center">

**OS / Kernel / Engine / Panel. Our own code, all Rust.**

</div>
