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

**Current version: `d85535a`, 12/14/2026 (Testing Image 30), the largest release so far.** 446 changes since `f13f84e`, 464,015 more lines of Rust and 207 new crates. New in `d85535a`:
- **LexiSuite Developer**, a second edition with an offline Rust toolchain, crate store and the `lexi-dev` tools on the image;
- an **agent swarm**: a lead agent splits a task among workers on the same engine, with a Swarm page that records and can cancel a run;
- **Knowledge and Tables** for LexiAgent: search over your documents, exact answers computed from CSV files;
- **Fit and abliteration from a model of any precision**, with an advisory below full precision;
- Qwen4 **reads long prompts 10 to 16% faster** than `f13f84e`, with the same answers.

See [New in version `d85535a`](#new-in-version-d85535a-12142026). Every figure and how it was measured is on the [Benchmarks](https://github.com/W61k3r/LexiSuite-Releases/wiki/Benchmarks) page.

**Download:** both editions of `d85535a` are on [lexipanel.com/download](https://lexipanel.com/download/) and on [Hugging Face](https://huggingface.co/Wa1k3r/LexiSuite): **LexiSuite** and **LexiSuite Developer**. LexiSuite passed all nine boot checks, Secure Boot included; LexiSuite Developer boots from the same partitions, byte for byte. The user guide is the [wiki](https://github.com/W61k3r/LexiSuite-Releases/wiki). Flash the image to a USB stick, boot it, and open the address shown on the screen.

<div align="center">

### OS / Kernel / Engine / Panel. Our own code, all Rust.

![Language](https://img.shields.io/badge/language-Rust%202024-b7410e?style=flat-square)
![Rust](https://img.shields.io/badge/rust-1.100.1-b7410e?style=flat-square)
![Lines](https://img.shields.io/badge/Rust-3.08M%20lines-2b6cb0?style=flat-square)
![Crates](https://img.shields.io/badge/crates-761-2b6cb0?style=flat-square)
![Tests](https://img.shields.io/badge/tests-25%2C915%20passed-2b6cb0?style=flat-square)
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
| **LexiAgent** | An AI agent of our own (`lexi-agent`): reads, edits and runs a project with the model you host, every call behind one gate, commands in a kernel-enforced sandbox, supervised from the Panel; an agent swarm, Knowledge and Tables, Skills and Prompts. 136,470 lines of Rust with the swarm | [LexiAgent](https://github.com/W61k3r/LexiSuite-Releases/wiki/LexiAgent) |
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
- **An engine that keeps its speed as the context grows.** On version `d85535a` (December 14, 2026), on one Radeon RX 7900 XTX, Qwen4-35B-A3B reads a 250,348-token prompt at 2,151 tok/s (first token after 117.8 s) and, with its draft head, writes 138.3 tok/s after it; after 503,973 tokens of input it still writes 116.9 tok/s.
- **An agent of its own.** LexiAgent carries a coding or operations task from request to done with the model on your own card: search, exact edits and multi-file patches with undo, a terminal in a sandbox, careful Git, web pages as data, outside tool servers, skills, slash commands, hooks and plug-ins. One gate decides every call, and every action lands in a chained record.
- **Built for the day the math breaks.** Every signature in the suite is doubled with a second family (lattice or hash-based), key exchange mixes unrelated methods with a pre-shared secret, LexiKernel's boot chain needs a hash-only signature beside RSA, and the owner's approvals can travel over a one-time pad, which no math shortcut, P=NP included, can open.
- **Everything else an AI box needs, in the same GUI:** model library and downloads, per-GPU instances, benchmarks
  against a reference engine, automatic parameter optimization, quantization to fit a card, LoRA training, typed
  decisions with probabilities, agents with per-tool permissions, users and API keys, backups, updates, a fleet view,
  virtual machines with GPU passthrough, a file manager and a terminal.
- **Not only its own engine.** The Panel also runs and manages llama.cpp, vLLM, Camelid, audio.cpp,
  stable-diffusion.cpp and ComfyUI, sets up Hermes agents and Open WebUI against them, and attaches to Ollama, LM Studio
  and any OpenAI-compatible server ([details](#it-also-runs-the-engines-and-front-ends-you-already-use)).
- **Security that is tested, not asserted:** about 6,500 of the 29,531 test functions in the source of `d85535a` are named for a refusal, a rejection, tampering, bounds, forgery or invalid input.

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
- **One language.** 3,075,060 lines of Rust in 7,389 files and 761 crates (version `d85535a`); `unsafe` is confined to drivers, hardware paths and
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

### Measured on version `d85535a` (December 14, 2026)

**Against llama.cpp.** LexiEngine `d85535a` (December 14, 2026) against the last measured llama.cpp, b13132 (December 10, 2026): one Radeon RX 7900 XTX capped at 291 W, the same Qwen4-35B-A3B UD-IQ4_XS file on both, one request at a time. Drafting: both engines draft one token ahead with the model's own draft head; on LexiEngine the text is the same as without it. From 129,877 tokens up a 4-bit cache of the same size on both, rotated (q4_0h) on LexiEngine, q4_0 on llama.cpp.

| Writes after a prompt of | LexiEngine, drafting | llama.cpp, drafting | LexiEngine, plain | llama.cpp, plain |
|---:|---:|---:|---:|---:|
| 45 tokens (65,536-token context) | **198.7 tok/s** | 109.1 tok/s | 162.7 tok/s | 98.0 tok/s |
| 3,659 tokens | **189.4 tok/s** | 110.9 tok/s | 155.0 tok/s | 96.5 tok/s |
| 14,339 tokens | **188.3 tok/s** | 108.5 tok/s | 151.5 tok/s | 93.9 tok/s |
| 57,549 tokens | **181.1 tok/s** | 100.2 tok/s | 145.7 tok/s | 85.0 tok/s |
| 129,877 tokens (262,144-token context) | **168.1 tok/s** | 89.3 tok/s | | 78.4 tok/s |
| 250,348 tokens (262,144-token context) | **138.3 tok/s** | 82.4 tok/s | 124.4 tok/s | 67.9 tok/s |

| Reading the prompt | First token: LexiEngine | llama.cpp | Reads: LexiEngine | llama.cpp |
|---:|---:|---:|---:|---:|
| 57,549 tokens | **20.6 s** | 31.8 s | **2,796 tok/s** | 1,812 tok/s |
| 129,877 tokens | **57.7 s** | 164.6 s | **2,289 tok/s** | 792 tok/s |
| 250,348 tokens | **117.8 s** | 429.0 s | **2,151 tok/s** | 586 tok/s |

**Accuracy on `d85535a`.** Measured on December 14, 2026 on the engine as shipped in the image (Qwen4-35B-A3B UD-IQ4_XS, one Radeon RX 7900 XTX):

| Check | LexiEngine `d85535a` |
|---|---:|
| Ten facts recalled from a 57,204-token prompt | 10 of 10 |
| Ten facts recalled from a 130,591-token prompt | 10 of 10 |
| Ten facts recalled from a 234,993-token prompt | 10 of 10 |
| Ten facts recalled from a 467,827-token prompt | 10 of 10 |
| Agent coding tasks completed (4 tools, up to 12 turns, end state checked), plain | 24 of 24 |
| The same with the draft head | 24 of 24 |
| The same transcript with the draft head as without it | 24 of 24 |
| Tool calls valid against their schemas, plain and drafting | 113 of 113 each |
| Structured requests answered with the right tool and every value right | 90 of 90 |
| Plain questions answered without a tool call | 10 of 10 |

Recall rows: 262,144-token context (524,288 for the 467,827-token prompt) with the rotated 4-bit cache (q4_0h). Agent and structured rows: 65,536-token context, q4_1 cache.

**Long context on `d85535a`.** Measured on December 14, 2026 on the engine as shipped in the image, model files read from NVMe, one Radeon RX 7900 XTX capped at 291 W, nothing else running. Qwen4-35B-A3B UD-IQ4_XS, 262,144-token context (524,288 for the last row), rotated 4-bit cache (q4_0h), 256 tokens written, one run a cell; `f13f84e` measured the same way on December 12:

| Prompt tokens | First token: `d85535a` | `f13f84e` | Reads: `d85535a` | `f13f84e` | Writes: `d85535a` | `f13f84e` | Writes, drafting: `d85535a` | `f13f84e` |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 129,877 | **57.7 s** | 63.8 s | **2,289 tok/s** | 2,052 tok/s | | 136.9 tok/s | 168.1 tok/s | 169.1 tok/s |
| 250,348 | **117.8 s** | 129.1 s | **2,151 tok/s** | 1,947 tok/s | 124.4 tok/s | 125.3 tok/s | 138.3 tok/s | 146.1 tok/s |
| 503,973 | **261.2 s** | 291.5 s | **1,956 tok/s** | 1,760 tok/s | 102.7 tok/s | 102.4 tok/s | 116.9 tok/s | 115.4 tok/s |

**Short and mid prompts on `d85535a`.** 65,536-token context, 256 tokens written after each prompt, medians of 3 runs; the draft head runs at depth 1:

| Prompt | Writes: `d85535a` | with the draft head | `f13f84e` | with the draft head | Reads: `d85535a` | `f13f84e` |
|---|---:|---:|---:|---:|---:|---:|
| 45 tokens | 162.7 tok/s | **198.7 tok/s** | 162.4 tok/s | 199.1 tok/s | | |
| 3,659 tokens | 155.0 tok/s | **189.4 tok/s** | 154.7 tok/s | 189.5 tok/s | **2,783 tok/s** | 2,452 tok/s |
| 14,339 tokens | 151.5 tok/s | **188.3 tok/s** | 152.2 tok/s | 188.9 tok/s | **2,851 tok/s** | 2,462 tok/s |
| 57,549 tokens | 145.7 tok/s | **181.1 tok/s** | 147.0 tok/s | 178.6 tok/s | **2,796 tok/s** | 2,432 tok/s |

Large Q8_0 weight products now take 64 prompt tokens per GPU workgroup, which is where the faster reading comes from; writing is the same as `f13f84e`.

**MedGemma 2 E4B on `d85535a`.** Q4_K_M, 65,536-token context, December 15, 2026, the better of two runs:

| What | LexiEngine `d85535a` | LexiEngine `f13f84e` |
|---|---:|---:|
| Writes after a 31 / 3,554 / 13,970 / 56,123-token prompt | 150.1 / 141.9 / 127.2 / 87.4 tok/s | 152.1 / 143.0 / 127.2 / 87.2 tok/s |
| Reads a 3,554 / 13,970 / 56,123-token prompt | 6,070 / 5,090 / 3,080 tok/s | 6,109 / 5,049 / 3,047 tok/s |

### Summary

> LexiSuite is a vertically integrated local-AI platform written in Rust: its own inference engine (LexiEngine),
> control panel (LexiPanel), agent (LexiAgent), appliance OS (LexiOS) and kernel (LexiKernel) in one 3.08-million-line codebase that
> boots from a USB image, in two editions: LexiSuite and LexiSuite Developer. Its engine is original code. On a Radeon RX 7900 XTX, Qwen4-35B-A3B on version `d85535a` (December 14, 2026) reads a 250,348-token prompt at 2,151 tok/s and, with its draft head, writes 138.3 tok/s after it. It is free for public, private, personal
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

## New in version `d85535a` (12/14/2026)

**446 changes since Testing Image 29 (`f13f84e`, December 12), the largest release so far: 464,015 more lines of Rust and 207 new crates. A second edition, LexiSuite Developer, carries a complete offline Rust development kit. LexiAgent gains an agent swarm, Knowledge and Tables. Fit and abliteration take a model of any precision. Qwen4 reads long prompts 10 to 16% faster, with the same answers.**

The complete list of changes is on [Every change in d85535a](https://github.com/W61k3r/LexiSuite-Releases/wiki/Changes-d85535a).

### LexiSuite Developer

- A second image of the same version with a development kit on board: a Rust toolchain, an offline crate store and the `lexi-dev` tools, 30 command families to build, test, format, lint, search, edit, document, benchmark and version Rust projects on the machine itself, with no network.
- Turn it on in the Panel under LexiAgent; the Terminal and LexiAgent then use it in your own project folders.
- The kit is written in LexiSuite's own Rust: 341,576 lines, including its own version control, HTTP client, regular expressions, linker planning and image tools.

### Agent swarm

- One lead agent splits a task among workers that run on the same engine, checks their results, retries or gives up by rule, cancels branches and records every decision.
- The Swarm page shows each run as it goes and can cancel it.

### Knowledge, Tables, Skills and Prompts

- **Knowledge.** LexiAgent searches your documents and answers with the passages it used.
- **Tables.** Questions about a CSV file in the workspace are answered exactly, by computing them, not by guessing from the text.
- **Skills and Prompts.** Pages to see, edit and test the agent's skills and prompts, a prompt builder, and a course on writing prompts.

### Fit and abliteration from any precision

- A model of any precision can be the source of Fit and of abliteration. Below full precision the Panel says what that means for the result, an 8-bit source a note and a lower one a caution, and goes on.

### Memory and models

- Switching the main model uses the engine's own memory plan, so a model is admitted at the context it can really hold: Qwen4-35B at a 262,144-token context on a 24 GB card.
- Chat answers straight after a model switch.
- Adapter training on the graphics card (Vulkan) is in the images.

### Speed

Qwen4-35B-A3B on one Radeon RX 7900 XTX reads prompts 10 to 16% faster than on `f13f84e`: 2,151 tok/s on a 250,348-token prompt (1,947 before), first token after 503,973 tokens in 261.2 s (291.5 before). Writing is the same. [The numbers](#the-numbers) has the tables; [Benchmarks](https://github.com/W61k3r/LexiSuite-Releases/wiki/Benchmarks) has the method.

### Tested

446 changes since `f13f84e`. 3,075,060 lines of Rust in 761 crates. 25,915 tests passed on this version, none failed:

| Workspace | Passed | Failed |
|---|---|---|
| LexiEngine | 9,688 | 0 |
| Panel | 7,205 | 0 |
| LexiOS with LexiKernel | 9,022 | 0 |

The image passed all nine boot checks, Secure Boot included.

### Download

- `LexiSuite-d85535a-secureboot-dev.img.xz`, 1,024 MiB, SHA-256 `172830ecaf22fbffbd5831403384f5569997dabbabfd132633decbd0dc90625d`.
- `LexiSuite-d85535a-developer.img.xz` (LexiSuite Developer), 1,369 MiB, SHA-256 `b68cfa3e7f014eef4ee5c190ee575e1a848361a10a65109d93b4d8f0365ca367`.
- `LexiSuite-d85535a-qwen4-developer.img.xz` (LexiSuite Developer with Qwen4-35B-A3B in its model folder), 36.3 GB, 44.6 GB when written (a 64 GB stick or larger), SHA-256 `6c35fe7e0c8b21ea4d94ad13ef4289ade02d30e7a9809ff6774204d693468776`.
- The first two are on the [download page](https://lexipanel.com/download/); all three are on [Hugging Face](https://huggingface.co/Wa1k3r/LexiSuite).
- Secure Boot: the images are signed with the same development certificate as the earlier testing images, so a PC that started one of those with Secure Boot on starts this one as it is.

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

| System | On image `d85535a` | Guide |
|---|---|---|
| Linux (x86_64, systemd) | `linux/lexisuite-install` (install for one user or all users, run from the stick, upgrade, roll back, uninstall, check) and the stick writer `linux/lexisuite-flash` | [Install on Linux](https://github.com/W61k3r/LexiSuite-Releases/wiki/Install-On-Linux) |
| Windows 10 / 11 (x64) | `windows/LexiSuite-Setup.exe`, the stick writer `windows/lexisuite-flash.exe`, and the Panel and engine in `suite/windows-x86_64/` | [Install on Windows](https://github.com/W61k3r/LexiSuite-Releases/wiki/Install-On-Windows) |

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
- 29,531 test functions (version `d85535a`), of which about 6,500 are named for refusal, rejection, tamper, bounds, forgery or invalid-input cases.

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
