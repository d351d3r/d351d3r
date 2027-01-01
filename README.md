<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
  <img alt="Anatolii Cherednichenko — Senior AI Software Engineer" src="./assets/hero-dark.svg" width="100%">
</picture>

I build **agent infrastructure** for complex C++, Go, and Python engineering: a unified harness across Claude Code, Codex, and OpenCode, MCP servers with hybrid retrieval, and deterministic verification gates bound to `commit SHA`. My approach follows **Thin Harness, Thick Infrastructure** — keep model orchestration minimal and enforce durable execution, secrets, retrieval, and correctness checks outside the prompt. This work sits on top of production experience in multi-threaded C++ proxies, low-latency networking, and distributed Go control planes.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/architecture-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/architecture-light.svg">
  <img alt="Thin Harness, Thick Infrastructure — Deterministic Agent Execution Pipeline" src="./assets/architecture-dark.svg" width="100%">
</picture>

### Engineering Focus & Production Impact

| Area | Scope & Measured Outcome |
|---|---|
| **Agent Harness & Verification** | Unified Python harness for Claude Code, Codex, and OpenCode with `PreToolUse` guards, author/critic separation, `tach` DAG boundaries, `ast-grep`, `pydantic-evals`, `Schemathesis`, `Hypothesis`, `mutmut`, and SHA-bound CI gates. Durable execution graphs on **Restate 1.6** (Virtual Objects, WAL, Context Reset) + **Pydantic AI** + **Logfire / OpenTelemetry**. |
| **MCP & Hybrid Retrieval** | Declarative MCP & multi-provider LLM gateway (cloud + `vLLM`) with out-of-context **HashiCorp Vault** secret injection, token-bucket quotas, and backpressure. Hybrid **PostgreSQL 18 FTS + `pgvector` HNSW** (`bge-m3`, RRF `k=60`) and read-only **DuckDB / ZSTD Parquet** `ASOF` sandbox. |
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

- **Agent Runtime & Evals:** `Claude Code` · `Codex` · `OpenCode` · `MCP` · `Restate 1.6` · `Pydantic AI` · `pydantic-graph` · `pydantic-evals` · `Logfire` · `OpenTelemetry` · `Docling` · `Hishel (RFC 9111 replay)` · `vLLM`
- **Languages:** `C++ (17/20/23)` · `Python` · `Go` · `Rust (prototyping)` · `SQL`
- **Low-Latency & Systems:** `Linux` · `DPDK 23.11` · `AF_XDP` · `eBPF` · `epoll` · `lock-free` · `hugepages` · `Conan / musl` · `gRPC` · `Protobuf` · `ASan / TSan / UBSan`
- **Data, Verification & Security:** `PostgreSQL 18 (FTS + pgvector)` · `bge-m3` · `DuckDB` · `Parquet` · `ClickHouse` · `Kafka` · `Redis` · `Kubernetes` · `HashiCorp Vault` · `mTLS / PKI` · `tach` · `ast-grep` · `Schemathesis` · `Hypothesis` · `mutmut`

### Links

- **Site & Interactive CV:** [tolyan.org](https://tolyan.org) · [Clean CV](https://tolyan.org/cv) · [PDF (EN)](https://tolyan.org/cv/anatolii-cherednichenko-cv.pdf)
- **Telegram:** [@stdmatrix](https://t.me/stdmatrix)
- **Email:** [rentseek@proton.me](mailto:rentseek@proton.me)
