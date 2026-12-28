<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img alt="T Karthik Reddy — Associate AI Engineer and Distributed Systems" src="./assets/hero-dark.svg" width="100%" />
</picture>

<br />

<a href="https://t-karthik-reddy.github.io/my-portfolio/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-portfolio-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/pill-portfolio-light.svg" /><img alt="Portfolio" src="./assets/pill-portfolio-dark.svg" height="32" /></picture></a>&nbsp;&nbsp;<a href="https://www.linkedin.com/in/tkarthikreddy/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-linkedin-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/pill-linkedin-light.svg" /><img alt="LinkedIn" src="./assets/pill-linkedin-dark.svg" height="32" /></picture></a>&nbsp;&nbsp;<a href="https://leetcode.com/u/T-Karthik-Reddy/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-leetcode-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/pill-leetcode-light.svg" /><img alt="LeetCode" src="./assets/pill-leetcode-dark.svg" height="32" /></picture></a>&nbsp;&nbsp;<a href="mailto:karthikreddytheepi@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-email-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/pill-email-light.svg" /><img alt="Email" src="./assets/pill-email-dark.svg" height="32" /></picture></a>

</div>

<br />

Software Development &amp; AI Engineer (**B.Tech CS '26, Top 10%**) focused on **production Generative AI systems**, **agentic LLM workflows**, and **low-latency distributed infrastructure** across Python, C++20, Java 22, and Rust. Currently owning healthcare GenAI pipelines and microservices at **Techolution**; previously interned at **NRSC – ISRO** optimizing satellite imagery inference.

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/benchmarks-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/benchmarks-light.svg" />
  <img alt="Systems Benchmarks: 1.64M req/s KV Store, 133.8 ns Broker Enqueue, 2.42M agent transitions/sec, sub-20 ms P99 Hybrid Vector Inference" src="./assets/benchmarks-dark.svg" width="100%" />
</picture>

<br />

### Experience

| Role | Organization | Period | Key Impact |
| :--- | :--- | :--- | :--- |
| **Associate AI Engineer** | **Techolution**<br /><sub>Hyderabad</sub> | <code>Mar&nbsp;2026&nbsp;&#8288;–&#8288;&nbsp;Present</code> | Own HIPAA-compliant GenAI document ingestion (months → same-day runs); FastAPI + PostgreSQL/MongoDB/Redis sustaining **sub-200ms** latency across **500K+** simulated requests; LangGraph spec-analysis agent cutting rework by **40%**. |
| **GenAI Engineer Intern** | **Techolution**<br /><sub>Hyderabad</sub> | <code>Sep&nbsp;2025&nbsp;&#8288;–&#8288;&nbsp;Mar&nbsp;2026</code> | Built parallel **Ray + MCTS** rollout workers for Pixel-to-Website generation; **<1s** LLM-as-a-judge evaluation pipeline with dynamic routing; async conflict-detection **RAG** over Qdrant. |
| **Research Intern** | **NRSC&nbsp;&#8288;–&#8288;&nbsp;ISRO**<br /><sub>Hyderabad</sub> | <code>Jun&nbsp;2025&nbsp;&#8288;–&#8288;&nbsp;Aug&nbsp;2025</code> | Trained **Vision Transformers** for high-resolution SAR satellite image denoising; converted PyTorch pipelines to FP16 + batched **TensorRT**, cutting GPU VRAM by **40%**. |

<br />

### Selected Systems &amp; AI Projects

| Project | Stack | Highlights |
| :--- | :--- | :--- |
| **[Distributed KV Store](https://github.com/T-Karthik-Reddy/Distributed-KV-Store)** | `C++20` `io_uring` `Raft` `LSM-Tree` | **1.64M req/s** single-node HTTP-pipelined benchmark (`wrk`, 8T/400C, Ubuntu 24.04 Docker); Raft leader election, append-only WAL crash recovery, and Bloom-filtered LSM compaction. |
| **[Distributed Message Broker](https://github.com/T-Karthik-Reddy/Distributed-Message-Broker)** | `Java 22 FFM` `io_uring` `Netty` `Disruptor` | **>1M ops/s** via Panama FFM zero-copy I/O; **133.8 ns** in-process enqueue latency on arm64 (JMH); zero-GC hot path, custom binary Netty protocol, leader-follower replication. |
| **[Multi-Agent Engine (Aero)](https://github.com/T-Karthik-Reddy/Multi-Agent-Orhcestrator-Engine)** | `Rust` `Lock-Free` `NSW` `Mach API` | **2.42M transitions/s** on 8-core Apple Silicon; lock-free striped SPSC ring buffers, physical CPU core pinning, and Navigable Small World (NSW) graph task routing. |
| **Hybrid Vector Inference Engine** | `Python` `C++` `gRPC` `PyTorch` `HNSW` | Partitioned vector-relational shards over gRPC with cache-aware HNSW indexing, dynamic micro-batching, and load shedding at **sub-20 ms P99** latency under spikes. |

<details>
<summary><b>More public builds &amp; experiments</b></summary>
<br />

- **[WASM Serverless Runtime](https://github.com/T-Karthik-Reddy/WASM-Serverless-Runtime)** — `Rust · Wasmtime · Cranelift` · Distributed edge-compute sandbox targeting sub-100µs cold starts.
- **[BioLitRAG](https://github.com/T-Karthik-Reddy/BioLitRAG)** — `Python · LangGraph · Qdrant · PostgreSQL` · Citation-grounded scientific literature &amp; assay informatics platform with audit logs.
- **[MolScreen](https://github.com/T-Karthik-Reddy/MolScreen)** — `Python · PyTorch · RDKit · FastAPI` · Molecular property prediction pipeline with MC-Dropout calibrated uncertainty.
- **[ScholarFlow](https://github.com/T-Karthik-Reddy/ScholarFlow)** ([Live Demo](https://scholar-flow-wine.vercel.app)) — `JavaScript · Gemini` · Local-first arXiv reader with PDF chat &amp; paper-to-code implementation.
- **[MacMint](https://github.com/T-Karthik-Reddy/MacMint)** — `Swift` · Native macOS utility suite with SMC sensor telemetry, fan control, and storage analysis.

</details>

<br />

### Research

> **Say What You Did: Auditing Whether Tool-Using LLM Agents' Explanations Match Their Action Logs** · *Oct 2026*  
> Automated audit harness across **40 tool-use tasks and 720 runs** (1.7B–9B open-weight models) — finding **~35%** of agent explanations misrepresent logged tool calls and **89%** omit recovered tool failures.

<br />

### Technical Stack

<table width="100%">
  <tr>
    <th align="left" width="180">Domain</th>
    <th align="left" width="666">Technologies</th>
  </tr>
  <tr>
    <td><b>Languages</b></td>
    <td><code>Python</code> <code>C++20</code> <code>Java 22</code> <code>Rust</code> <code>SQL</code></td>
  </tr>
  <tr>
    <td><b>AI &amp; Agents</b></td>
    <td><code>PyTorch</code> <code>LangGraph</code> <code>RAG</code> <code>OpenAI API</code> <code>TensorRT</code> <code>Ray</code> <code>LLM Evaluation</code> <code>Multi-Agent Systems</code></td>
  </tr>
  <tr>
    <td><b>Systems &amp; Backend</b></td>
    <td><code>Linux io_uring</code> <code>Netty</code> <code>gRPC</code> <code>FastAPI</code> <code>LMAX Disruptor</code> <code>Raft</code> <code>HNSW</code> <code>Concurrency</code></td>
  </tr>
  <tr>
    <td><b>Data &amp; Cloud</b></td>
    <td><code>PostgreSQL</code> <code>Redis</code> <code>MongoDB</code> <code>Qdrant</code> <code>LevelDB</code> <code>AWS (EC2, S3)</code> <code>Google Cloud</code> <code>Docker</code> <code>CI/CD</code></td>
  </tr>
</table>

<br />

### Credentials &amp; Recognition

<table width="100%">
  <tr>
    <td width="376" valign="top">
      <b>Google Cloud Certifications</b><br /><br />
      · Professional Machine Learning Engineer<br />
      · Professional Cloud Developer<br />
      · Generative AI Leader
    </td>
    <td width="470" valign="top">
      <b>Achievements &amp; Education</b><br /><br />
      · <b>Winner (1/180)</b> — IBM Qiskit Fall Fest, 2024<br />
      · <b>Technical Excellence (4/440)</b> — Silicon Labs Challenge, 2026<br />
      · <b>Mahindra Ecole University</b> — B.Tech CSE, Top 10% (CGPA 7.8/10)
    </td>
  </tr>
</table>

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg" />
  <img alt="" src="./assets/divider-dark.svg" width="100%" />
</picture>

<div align="center">
  <sub>Hyderabad, India &nbsp;·&nbsp; <a href="https://t-karthik-reddy.github.io/my-portfolio/">t-karthik-reddy.github.io/my-portfolio</a> &nbsp;·&nbsp; <a href="mailto:karthikreddytheepi@gmail.com">karthikreddytheepi@gmail.com</a></sub>
</div>
