<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
  <img alt="Anatolii Cherednichenko — Staff Systems & AI Infrastructure Engineer" src="./assets/hero-dark.svg" width="100%">
</picture>

I design **model-proof agent infrastructure** — the deterministic layers that keep getting more valuable with every new LLM generation: formal state proofs, transactional finality for external side effects, out-of-context secret boundaries, and independent verification gates bound to `commit SHA`. Under **Thin Harness, Thick Infrastructure**, model orchestration stays minimal while durability, isolation, retrieval, and correctness live in **Blood, Rust, C++23, Go, and Python**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/architecture-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/architecture-light.svg">
  <img alt="Thin Harness, Thick Infrastructure — Model-Proof Agent Execution Stack" src="./assets/architecture-dark.svg" width="100%">
</picture>

### Featured Architecture: [txland](https://github.com/d351d3r/txland)

**`git branch` + `diff` + `commit` for AI agent database mutations and external HTTP API calls** *(Blood `0.0.29` · WASM · Go · SQLite MVCC)*.

| Layer | Design & Guarantee |
|---|---|
| **MVCC Staging & OCC** | 12-tool MCP gateway (`txland_fork`, `diff`, `commit`, `rollback`, `advance_epoch`) over SQLite MVCC read/write sets. Parallel swarms see 3-way diffs; stale commits are rejected via `NoStaleAdmit` (base version + lease epoch CAS). |
| **Formally Verified Core** | Zero-I/O, zero-string `escrow_core.blood` exhaustively checked via Blood `pkg/verify` (**`Proof.Proved`**, `1,179` states, `2,566` edges, max depth `10`) for budget conservation, single finality, and outbox bounds. Compiles to **`escrow_core.wasm`** (`5.7 KiB` raw / `2.5 KiB` gzip). |
| **Zero-Secret Wire Boundary** | Staging tables accept only surrogate refs (`{{SECRET_*}}`) and reject raw tokens on ingress. An external Go `txland-courier` resolves Vault secrets on the wire with `Idempotency-Key`, HTTPS/SSRF guards, and redirect auth stripping — zero secret bytes ever hit SQLite. |
| **Tamper-Evident Audit** | Every `fork`, `commit`, `rollback`, and `deliver:<status>` emits an **RFC 8785 (JCS)** canonical JSON receipt chained via **SHA-256**. Untrusted MCP JSON-RPC arguments parse into SipHash-keyed `std.SecureMap`. |

### Engineering Focus & Production Impact

| Area | Scope & Measured Outcome |
|---|---|
| **Agent Finality, Harness & Verification** | Unified Python harness across Claude Code, Codex, and OpenCode with `PreToolUse` guards, author/critic separation, `tach` DAG boundaries, `ast-grep`, `pydantic-evals`, `Schemathesis`, `Hypothesis`, `mutmut`, and SHA-bound CI gates. Durable execution graphs on **Restate 1.6** (Virtual Objects, WAL, Context Reset) + **Pydantic AI** + **Logfire / OpenTelemetry**. |
| **MCP, Hybrid Retrieval & Data Sandbox** | Declarative MCP & multi-provider LLM gateway (cloud + `vLLM`) with out-of-context **HashiCorp Vault** secret injection, token-bucket quotas, and backpressure. Hybrid **PostgreSQL 18 FTS + `pgvector` HNSW** (`bge-m3`, RRF `k=60`) and read-only **DuckDB / ZSTD Parquet** `ASOF` sandbox. |
| **Low-Latency C++17/20/23 & Networking** | Eliminated cross-session data bleed in a multi-threaded C++ proxy (`1,000+` gRPC streams, `p99 180 ms`, static `musl` / Conan build). *Low-Latency Data Transfer Challenge (v2 benchmark):* zero-hop TX/RX loops, `alignas(128)`, `2 MiB` hugepages, **DPDK 23.11** (`rte_pktmbuf_clone`), **AF_XDP** with eBPF `XDP_REDIRECT`, Live-Live A/B arbitration — `p50 21.9 → 2.04 µs`, `NACKs 31 → 0` at `50k msg/s` (`0.1%` loss). |
| **Distributed Control Planes & Go** | `150,000`-node Linux fleet control plane (Go/C++ update agent rewrite: binary `-60%`, readiness init `8s → 1.2s`, canary rollouts `2 weeks → 2–3 days`, dependency incidents `9/quarter → 1 per 2 quarters`). High-load Go services at `15M+` MAU / `5K` peak RPS (`p99 250 → 110 ms`, `1.7x` RPS/instance, ClickHouse `p95 8s → 1.2s`, MTTR `45 → 12 min`). Re-auth `4s → 200 ms` (MFA/PKI cache + CRL/OCSP), CDC incidents `-70%`, control-plane unit coverage `0% → 60%`. |

### Measured Retrieval Eval

Corpus: `17,416` chunks across `925` files, `1024-dim` `bge-m3` vectors, `30` queries (`exact_id`, `semantic`, `bilingual`, `decision`).

| Mode | `R@1` | `R@5` | `R@10` | `MRR@10` | `p50` | `p95` |
|---|---:|---:|---:|---:|---:|---:|
| `fts5_bm25` | 40.0% | 66.7% | 76.7% | 0.518 | 2.22 ms | 13.73 ms |
| `dense_bge_m3` | 30.0% | 73.3% | 76.7% | 0.477 | 0.68 ms | 0.88 ms |
| `hybrid_rrf` (`k=60`) | 43.3% | 73.3% | 83.3% | 0.565 | 2.92 ms | 14.44 ms |
| **`hybrid_rrf_rerank`** (links + term coverage) | **56.7%** | **76.7%** | **86.7%** | **0.662** | **2.96 ms** | **14.48 ms** |

### Core Stack

- **Verification & Finality:** `Blood (pkg/verify · WASM)` · `RFC 8785 (JCS)` · `MVCC / OCC` · `Restate 1.6` · `Pydantic AI` · `pydantic-evals` · `MCP` · `OpenTelemetry / Logfire`
- **Languages:** `Blood` · `Rust (tokio / PyO3 / WASM)` · `C++ (17/20/23)` · `Go` · `Python` · `SQL`
- **Low-Latency & Systems:** `Linux` · `DPDK 23.11` · `AF_XDP` · `eBPF` · `epoll` · `lock-free` · `hugepages` · `Conan / musl` · `gRPC` · `ASan / TSan / UBSan`
- **Data, Harness & Security:** `Claude Code` · `Codex` · `OpenCode` · `PostgreSQL 18 (FTS + pgvector)` · `bge-m3` · `DuckDB / Parquet` · `ClickHouse` · `Kafka` · `Redis` · `Kubernetes` · `HashiCorp Vault` · `mTLS / PKI` · `tach` · `ast-grep` · `Schemathesis` · `Hypothesis` · `mutmut`

### Links

- **Site & Interactive CV:** [tolyan.org](https://tolyan.org) · [Clean CV](https://tolyan.org/cv) · [PDF (EN)](https://tolyan.org/cv/anatolii-cherednichenko-cv.pdf)
- **Featured Project:** [txland](https://github.com/d351d3r/txland)
- **Telegram:** [@stdmatrix](https://t.me/stdmatrix)
- **Email:** [rentseek@proton.me](mailto:rentseek@proton.me)
