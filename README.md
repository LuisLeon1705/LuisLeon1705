# Luis León
**Computer Engineering Senior · Systems Architecture, High-Performance Compute & Graphics**

[![Portfolio](https://img.shields.io/badge/Portfolio-luisleon1705.github.io-0969da?style=flat-square&logo=safari&logoColor=white)](https://luisleon1705.github.io)
[![GitHub](https://img.shields.io/badge/GitHub-LuisLeon1705-24292f?style=flat-square&logo=github&logoColor=white)](https://github.com/LuisLeon1705)
[![Email](https://img.shields.io/badge/Email-leonpizzano%40gmail.com-ea4335?style=flat-square&logo=gmail&logoColor=white)](mailto:leonpizzano@gmail.com)
[![Status](https://img.shields.io/badge/Degree-10th_Semester_@_UJAP-0969da?style=flat-square)](https://github.com/LuisLeon1705)

---

## Executive Summary

I am a senior Computer Engineering student (10th semester) at **Universidad José Antonio Páez (UJAP)**, currently developing my undergraduate degree thesis. My work focuses on high-performance systems engineering, zero-dependency low-level architecture, GPU compute, local AI inference, and reliable concurrent backend systems.

I build software with an emphasis on deterministic behavior, memory safety, and mathematical rigor—whether engineering 1M+ token sparse LLM inference engines in Rust + CUDA + AVX2, designing non-Transformer byte-level language architectures, building causal-temporal and bi-temporal cognitive graph memory systems, writing custom WGSL compute shaders with WebGPU, or deploying interactive 3D WebGL tools and dockerized polyglot backends.

---

## Technical Competencies

| Domain | Technologies & Frameworks |
| :--- | :--- |
| **Systems & Languages** | Rust (2024), TypeScript, JavaScript, Python, C/C++, Go, PHP 8, SQL, x86 Assembly, AVX2 / SIMD |
| **Graphics, UI & Compute** | CUDA (`nvcc`, `cudarc`, `mma.sync`, `dp4a`, CUDA Graphs), WebGPU (`wgpu`, WGSL compute shaders), Three.js, WebGL, Canvas 3D, Tauri v2, WebView2 (`tao`/`wry`), Spine 2D / VRM |
| **Backend & Distributed** | Axum, Tokio, Node.js, FastAPI, Laravel, RESTful APIs, OpenAI/Ollama HTTP Bridges, Microservices, Encrypted LAN (`X25519`, `ChaCha20-Poly1305`), Custom Binary Protocols |
| **Databases & Persistence** | PostgreSQL, Supabase, MySQL 8, Redis, Zero-Copy & Atomic Binary Formats (`.cthg`, `.cthm`, `rkyv` `.mem`, CRC32) |
| **Infrastructure & Tooling** | Docker, Docker Compose, Linux / POSIX, Git Internals, Nginx, CI/CD GitHub Actions |
| **AI & Agentic Systems** | Long-Context Sparse Inference (1M+ tokens, KV Quantization), Non-Transformer Byte-Level Models (GRU + TinyLFU), Cognitive & Causal-Temporal Memory Graphs (CTHG, HippoRAG PPR), Local LLMs & Multimodal (`llama.cpp`, GGUF, `sherpa-onnx`, `stable-diffusion.cpp`), PyTorch, LoRA / MoE Research, Agent Hooks |

---

## Featured Engineering Projects

### [Project-RayCull](https://github.com/LuisLeon1705/Project-RayCull)
*1M–2M Token Sparse Long-Context LLM Inference Engine for Consumer 8 GB GPUs*
- **Architecture**: High-performance long-context inference engine in **Rust + CUDA (`sm_86`) + AVX2**, engineered to run `Qwen2.5-7B/14B-1M` and `Llama-3.1-8B` up to 2M tokens on a single RTX 3070 (8 GB VRAM) and 48 GB RAM under Windows WDDM.
- **Key Results**: Combines int4 token-indexed sparse attention (`dp4a` with 2-stage hierarchical `bbox` sectors cutting Etapa 2 blocks 32× at 1M context), Tensor Core prefill (`mma.sync bf16→f32`), a two-tier KV cache (VRAM Walsh-Hadamard rotated `int8` + zero-copy pinned RAM `tesela v4` at 122 B/token served by an AVX2 thread pool with GPU LSE fusion), CUDA Graph–compatible double-buffered weight streaming, and an OpenAI/Ollama HTTP bridge.
- **Technologies**: `Rust`, `CUDA (sm_86, cuBLAS, CUDA Graphs)`, `AVX2 / FMA`, `Sparse Attention`, `KV Quantization`, `Python / PyTorch`.

### [Project-Logos-Cortex](https://github.com/LuisLeon1705/Project-Logos-Cortex) & [Project-Logos](https://github.com/LuisLeon1705/Project-Logos)
*Non-Transformer Byte-Level Language Architecture (GPU Latent GRU Cortex + 11.2 GiB TinyLFU Tables)*
- **Architecture**: Transformer-free, tokenizer-free Rust (2024 edition) + CUDA architecture that learns raw `u8` text byte-by-byte from scratch with linear $O(N)$ recurrent cost. Evolved from [`Project-Logos`](https://github.com/LuisLeon1705/Project-Logos) (local plasticity, No-Drop Law $D=8192$ chaotic inertial field, HDC memory, and 8.2 GiB `LOGOS_V6` tables achieving 1.430 BPB at 235 MB and ~123 KB/s across 512 GPU streams) into [`Project-Logos-Cortex`](https://github.com/LuisLeon1705/Project-Logos-Cortex), which symbiotically grafts a 26.8M-parameter 4-layer GPU GRU latent cortex (`CRT3`, IEEE-754 `f16` PCIe transfer, 64-bit CUDA kernels, μP + AdamW) onto 11.2 GiB exact-count CPU TinyLFU context tables.
- **Key Results**: Achieves **1.081 total BPB** (1.138 response BPB) and **78.4% Argmax** on 349,541 held-out bytes with verified dual-subsystem symbiosis (tables improve `CRT3` by `+0.202 BPB`; `CRT3` improves tables by `+0.466 BPB`), alongside an external `[MEMORIA]` context injection protocol.
- **Technologies**: `Rust 2024`, `CUDA (cudarc / NVRTC / cuBLAS)`, `TinyLFU`, `GRU Latent Cortex`, `Byte-Level Modeling`, `Rayon`.

### [Project-Kaltsit](https://github.com/LuisLeon1705/Project-Kaltsit)
*Autonomous Local AI Desktop Companion with Vision, Voice, Homeostasis & Encrypted LAN Sync*
- **Architecture**: Local-first autonomous desktop companion built with **Rust + Tauri (WebView2)** integrating periodic differential screen vision (`WDA_EXCLUDEFROMCAPTURE`), a click-through Spine 3.8 2D / 3D VRM animated overlay, sentence-streaming neural TTS via `sherpa-onnx` (`Piper`, `Kokoro`, `Pocket TTS`), and automatic GPU/CPU model management over `llama.cpp`.
- **Key Results**: Persists sectored **CTHG** graph memory across 10 portable CRC32-signed `.cthm` files with a 3D constellation viewer (*Sanctuary*, *Helix*, *Grove*), drives behavior via 5 decaying hormones, 4-axis homeostasis, and a moral safety gate ($\chi_{\max}=0.92$, $\Omega \ge 0.72$ suspension), and bridges to both a Minecraft Fabric mod (local TCP) and **X25519 + ChaCha20-Poly1305** encrypted multi-machine Brain/Terminal LAN sync.
- **Technologies**: `Rust`, `Tauri`, `llama.cpp`, `sherpa-onnx`, `Spine 3.8 / VRM`, `CTHG Memory`, `X25519 / ChaCha20-Poly1305`, `Fabric Bridge`.

### [3D-Memory (`cthg`)](https://github.com/LuisLeon1705/3D_Memory), [Global-3D-Memory (`cgm`)](https://github.com/LuisLeon1705/Global-3D-Memory) & [3D-Memory-Visualizer (`memviz`)](https://github.com/LuisLeon1705/3D-Memory-Visualizer)
*Causal-Temporal HyperGraph Memory Engine, Cross-Project Agent Hooks & Native 3D Constellation Explorer*
- **Architecture**: Zero-dependency Rust memory core (`cthg-core`) and CLI (`cthg`) replacing static `CLAUDE.md`/`AGENTS.md` files with an atomic CRC32-verified binary hypergraph (`.cthg`) in [`3D_Memory`](https://github.com/LuisLeon1705/3D_Memory), extended to cross-project agent persistence via [`Global-3D-Memory`](https://github.com/LuisLeon1705/Global-3D-Memory) (`cgm` hooks for Claude Code & Antigravity with zero-LLM-cost reads, deliberate subagent writes, and per-agent isolation).
- **Key Results**: Models memories across **X** (hierarchical path/topic inheritance with $\lambda^d$ decay), **Y** (monotonic Unix time & git branches), and **Z** (Bayesian $\text{Beta}(\alpha,\beta)$ + acyclic causal confidence $\chi \in [-1, 1]$). Paired with [`3D-Memory-Visualizer`](https://github.com/LuisLeon1705/3D-Memory-Visualizer), a native WebView2 desktop explorer rendering project and global AI memories as live interactive 3D constellations over a custom `memviz://` protocol.
- **Technologies**: `Rust`, `Zero-Dependency Core`, `Binary Serialization (CRC32)`, `Bayesian Inference`, `Agent Hooks`, `tao / wry (WebView2)`, `Canvas 3D`.

### [Engram (`Chatbot-Engine-With-Cognitive-Graph`)](https://github.com/LuisLeon1705/Chatbot-Engine-With-Cognitive-Graph)
*Offline Bi-Temporal Cognitive Graph Memory Engine & Multimodal Character Studio*
- **Architecture**: Multi-crate Rust (2024) + Tauri v2 + React 19 desktop engine and CLI (`chats`) featuring a dual-subgraph `petgraph` cognitive core, HippoRAG Personalized PageRank recall, bi-temporal validity edges, n-ary event capsules, sleep-phase consolidation, Hebbian learning, and zero-copy `.mem` v2 persistence (`rkyv 0.8`).
- **Key Results**: Delivers `p50` recall latency of **0.26 ms** (1K nodes), **2.5 ms** (10K nodes), and **36 ms** (100K nodes) with 59 passing workspace tests, strict multi-scope secret isolation, dynamic 8 GB VRAM sharing between `llama-server` and `stable-diffusion.cpp` (`sd-cli`), and custom 2D/3D WebGL constellation graph physics.
- **Technologies**: `Rust 2024`, `petgraph`, `rkyv 0.8`, `Tauri v2`, `React 19`, `TypeScript`, `HippoRAG PPR`, `llama.cpp`, `stable-diffusion.cpp`.

### [Sector-LM](https://github.com/LuisLeon1705/sector-lm)
*Empirical Study of On-Demand Sector-Partitioned Python Language Models & Parallax Benchmarks*
- **Architecture**: Hybrid **Rust + PyTorch** research framework comparing on-demand domain-sectored Kneser-Ney n-grams with structured tokens and Viterbi decoding against neural **Parallax** models—domain-routed LoRA adapters (`Parallax-E`), Switch top-1 MoE (`Parallax-M`), and dense Transformers (`Parallax-15M` / `27M`)—measured under uniform Perplexity Per Character (PPC) on a single RTX 3070.
- **Key Results**: Demonstrated that domain sectoring reduces n-gram PPC from 6.141 → 3.603 with 0.3 sector loads/1K tokens, while `Parallax-15M` (dense) leads at **1.718 PPC** vs. `Parallax-E` (1.724 PPC, ~4 MB per domain switch) and `Parallax-M` (1.725 PPC, 2.7× slower)—showing domain routing saves memory, whereas data volume dominates quality at small parameter scales.
- **Technologies**: `Rust`, `Python`, `PyTorch (CUDA)`, `LoRA`, `Switch MoE`, `Kneser-Ney N-Grams`, `Viterbi`, `MIT License`.

### [Switch-Manager](https://github.com/LuisLeon1705/Switch-Manager)
*Zero-Build Interactive 3D/2D Modular Data-Center Rack, Switch & Cabling Planner*
- **Architecture**: Zero-build vanilla ES Modules web application powered by **Three.js WebGL** and dynamic **SVG** for designing and documenting multi-tower, multi-rack network rooms in synchronized 3D and 2D views.
- **Key Results**: Supports true-scale configurable racks (12U–48U, overhead trays, 90° rotation), a custom Modular Switch Builder (`RJ45`, `PoE+`, `SFP`, `SFP+ 10G`), universal multi-waypoint freezable cabling across intra/inter-rack conduits and external devices, dynamic SVG logical topology, live inventory, `localStorage` autosave, and JSON/PDF export.
- **Technologies**: `JavaScript (ES Modules)`, `Three.js (WebGL)`, `SVG`, `HTML5 / CSS3`, `Network Topology`, `MIT License`.

### [Automated Arknights Analytical Tier List Engine](https://github.com/LuisLeon1705/Automated-Arknights-Tier-List)
*Deterministic Simulation Pipeline & Computational Benchmark*
- **Architecture**: High-throughput combat simulator in **Rust** evaluating over 3,000 operator configurations against standardized 300-second combat encounters under strict deterministic conditions.
- **Key Results**: Replaced subjective heuristic estimations with empirical throughput metrics, generating automated static analysis reports and reproducible benchmark datasets.
- **Technologies**: `Rust`, `Rayon`, `Deterministic Simulation`, `CLI Tooling`, `CI/CD Automation`.

### [Adaptive Image & Video Upscaler](https://github.com/LuisLeon1705/Rust_Image_Upscaller)
*Hardware-Accelerated Frame Reconstruction with WebGPU & WGSL*
- **Architecture**: Standalone spatial image and video frame upscaler built in Rust on top of the `wgpu` graphics abstraction layer.
- **Key Results**: Implements custom WGSL compute shaders, adaptive gridding partitions, and an FXAA post-processing pass, paired with a dedicated Axum REST API server for headless batch processing.
- **Technologies**: `Rust`, `WebGPU (wgpu)`, `WGSL Shaders`, `Axum`, `Compute Pipelines`, `Image Processing`.

### [Desktop OS Simulator](https://github.com/LuisLeon1705/Desktop-OS-Simulator)
*Web-Based Operating System & Process Management Architecture*
- **Architecture**: Client-side operating system simulation platform engineered in TypeScript.
- **Key Results**: Implements virtual filesystem hierarchies, a simulated preemptive process scheduler, dynamic window management, and an isolated application execution sandbox.
- **Technologies**: `TypeScript`, `Web APIs`, `System Architecture`, `Event-Driven Design`.

### [VigilaTech Vzla](https://github.com/LuisLeon1705/VigilaTech_Vzla)
*Commercial Surveillance & E-Commerce Infrastructure*
- **Architecture**: Full-stack web platform supporting hardware sales and telemetry deployment for commercial security systems (IP cameras, CCTV kits, and 4G solar units).
- **Key Results**: Multi-container Docker architecture (PHP 8.2 backend, MySQL 8.0 relational database, Nginx reverse proxy) featuring catalog indexing and order management workflows.
- **Technologies**: `Docker`, `PHP 8.2`, `MySQL 8.0`, `REST APIs`, `Nginx`.

### [Equilibria](https://github.com/LuisLeon1705/Equilibria)
*Student Workload Planning & Cognitive Stress Monitoring*
- **Architecture**: Interactive academic scheduling and workload-balancing web application designed to track deadlines and prevent student burnout.
- **Key Results**: Real-time calendar synchronization, deadline proximity clustering, and reactive state management built with Next.js and Supabase.
- **Technologies**: `Next.js`, `React`, `Supabase`, `PostgreSQL`, `Tailwind CSS`.

---

## Additional Open Source Repositories

| Repository | Stack | Description |
| :--- | :--- | :--- |
| **[Gestor-de-Tareas-Rust](https://github.com/LuisLeon1705/Gestor-de-Tareas-Rust)** | `Rust` | High-efficiency concurrent task manager and CLI productivity engine. |
| **[GoLang-TaskMaster](https://github.com/LuisLeon1705/GoLang-TaskMaster)** | `Go` | Multithreaded concurrent job dispatcher and task scheduling system. |
| **[Sistema_Distribuido](https://github.com/LuisLeon1705/Sistema_Distribuido)** | `Vue`, `Polyglot` | Distributed architecture composed of 3 decoupled microservices in distinct backends. |
| **[Git_Simulator_Python](https://github.com/LuisLeon1705/Git_Simulator_Python)** / **[gitsim2](https://github.com/LuisLeon1705/gitsim2)** | `Python` | Low-level Git internals emulator reproducing blob/tree hashing and commit DAGs. |
| **[Consultas_Odontologicas](https://github.com/LuisLeon1705/Consultas_Odontologicas)** | `TypeScript` | Clinical management CRM with interactive odontograms and relational scheduling. |
| **[Subconjuntos](https://github.com/LuisLeon1705/Subconjuntos)** | `TypeScript` | Discrete mathematics engine for subset generation and combinatorial power sets. |
| **[DB_API_Calculo_Numerico](https://github.com/LuisLeon1705/DB_API_Calculo_Numerico)** | `Python`, `Notebook` | Database-backed numerical methods, root-finding, and polynomial interpolation API. |
| **[Triatlon-Ujap](https://github.com/LuisLeon1705/Triatlon-Ujap)** | `JavaScript` | University sports tournament registration and live telemetry platform. |
| **[UmaPedia](https://github.com/LuisLeon1705/UmaPedia)** | `HTML`, `JS` | Themed card collection management and authentication portal. |
| **[Todo_Dulce_Page](https://github.com/LuisLeon1705/Todo_Dulce_Page)** | `JavaScript` | Commercial confectionery and pastry storefront platform. |

---

## Academic Background

- **B.S. in Computer Engineering** (*10th Semester — Undergraduate Thesis in Progress*)  
  *Universidad José Antonio Páez (UJAP), San Diego, Venezuela*  
  - **Focus Areas**: Operating Systems, Computer Architecture, Data Structures & Algorithms, Distributed Systems, Numerical Methods, and Database Systems.

---

## GitHub Metrics

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=LuisLeon1705&show_icons=true&theme=github_dark&hide_border=true&title_color=58a6ff&text_color=c9d1d9&icon_color=58a6ff" width="48%" alt="GitHub Metrics" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=LuisLeon1705&layout=compact&theme=github_dark&hide_border=true&title_color=58a6ff&text_color=c9d1d9" width="48%" alt="Top Languages" />
</p>

---

## Contact & Links

- **Interactive Portfolio (Case File EXP. 1705-LL)**: [luisleon1705.github.io](https://luisleon1705.github.io)
- **GitHub Profile**: [github.com/LuisLeon1705](https://github.com/LuisLeon1705)
- **Email**: [leonpizzano@gmail.com](mailto:leonpizzano@gmail.com)
