# Luis León
**Computer Engineering Senior · Systems Architecture, High-Performance Compute & Graphics**

[![Portfolio](https://img.shields.io/badge/Portfolio-luisleon1705.github.io-0969da?style=flat-square&logo=safari&logoColor=white)](https://luisleon1705.github.io)
[![GitHub](https://img.shields.io/badge/GitHub-LuisLeon1705-24292f?style=flat-square&logo=github&logoColor=white)](https://github.com/LuisLeon1705)
[![Email](https://img.shields.io/badge/Email-leonpizzano%40gmail.com-ea4335?style=flat-square&logo=gmail&logoColor=white)](mailto:leonpizzano@gmail.com)
[![Status](https://img.shields.io/badge/Degree-9th_Semester_@_UJAP-0969da?style=flat-square)](https://github.com/LuisLeon1705)

---

## Executive Summary

I am a senior Computer Engineering student (9th semester) at **Universidad José Antonio Páez (UJAP)**, currently developing my undergraduate degree thesis. My work focuses on high-performance systems engineering, zero-dependency low-level architecture, GPU compute, and reliable concurrent backend systems.

I build software with an emphasis on deterministic behavior, memory safety, and mathematical rigor—whether designing causal-temporal hypergraph memory engines in pure Rust, engineering deterministic combat simulators, writing custom WGSL compute shaders with WebGPU, or deploying dockerized polyglot backends.

---

## Technical Competencies

| Domain | Technologies & Frameworks |
| :--- | :--- |
| **Systems & Languages** | Rust, TypeScript, JavaScript, Python, C/C++, Go, PHP 8, SQL, x86 Assembly |
| **Graphics, UI & Compute** | WebGPU (`wgpu`, WGSL compute shaders), Three.js, WebGL, Canvas 3D, WebView2 (`tao`/`wry`), CUDA |
| **Backend & Distributed** | Axum, Tokio, Node.js, FastAPI, Laravel, RESTful APIs, Microservices, Custom Binary Protocols |
| **Databases & Persistence** | PostgreSQL, Supabase, MySQL 8, Redis, Custom CRC32 Atomic Binary Formats (`.cthg`) |
| **Infrastructure & Tooling** | Docker, Docker Compose, Linux / POSIX, Git Internals, Nginx, CI/CD GitHub Actions |
| **AI & Agentic Systems** | Causal-Temporal Memory Graphs (CTHG), Local LLMs (`llama.cpp`, GGUF, Ollama), Multimodal Vision, PyTorch, Tool Calling |

---

## Featured Engineering Projects

### [Clay-Myrrh](https://github.com/LuisLeon1705/Clay-Myrrh) · [Live Demo & Web](https://luisleon1705.github.io/Clay-Myrrh/)
*Local AI Terminal Assistant & Autonomous Project Engineering Agent*
- **Architecture**: Autonomous terminal-based AI assistant engineered in Python for 100% offline local LLM execution via `llama-cpp-python` (GGUF) and `Ollama`. Designed as a privacy-preserving, zero-cloud alternative to Claude Code and Gemini CLI.
- **Key Results**: Features an autonomous **Project Mode** with surgical search/replace editing, multi-turn relay pipelines for long outputs, automatic VRAM/RAM hardware profiling (`/mem`), auxiliary multimodal vision reader for documents/PDFs, and a declarative engine compiling 57 pre-tested web components (`.lai`) with ~4x token efficiency.
- **Technologies**: `Python`, `llama.cpp (GGUF)`, `Ollama`, `Local AI`, `Multimodal Vision`, `Token Management`, `CLI Architecture`.

### [3D-Memory (`cthg`)](https://github.com/LuisLeon1705/3D_Memory) & [3D-Memory-Visualizer (`memviz`)](https://github.com/LuisLeon1705/3D-Memory-Visualizer)
*Causal-Temporal HyperGraph Memory Engine & Native 3D Constellation Explorer for Coding Agents*
- **Architecture**: Zero-dependency Rust memory engine (`cthg-core`) and CLI (`cthg`) that replaces static `CLAUDE.md`/`AGENTS.md` files with a compact core plus spatially, temporally, and causally retrieved memories stored in an atomic CRC32-verified binary format (`.cthg`). Core repository: [`3D_Memory`](https://github.com/LuisLeon1705/3D_Memory).
- **Key Results**: Models each memory across three axes—**X** (repository path/symbol hierarchy with $\lambda^d$ inheritance), **Y** (monotonic Unix time & git branches), and **Z** (Bayesian $\text{Beta}(\alpha,\beta)$ + acyclic causal confidence $\chi \in [-1, 1]$). Includes a companion native WebView2 desktop visualizer ([`3D-Memory-Visualizer`](https://github.com/LuisLeon1705/3D-Memory-Visualizer)) rendering the project memory as an interactive 3D constellation over a custom `memviz://` protocol.
- **Technologies**: `Rust`, `Zero-Dependency Core`, `Binary Serialization`, `Bayesian Inference`, `tao / wry (WebView2)`, `Canvas 3D`.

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

- **B.S. in Computer Engineering** (*9th Semester — Undergraduate Thesis in Progress*)  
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
