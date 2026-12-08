# Morphz

**Structured Context Runtime for Durable Agents.**  
**面向持久智能体的结构化上下文运行时。**

Morphz separates raw conversation history from active cognitive state — LLMs handle semantic reasoning and proposals, while a deterministic Rust kernel governs atomic context transactions, concurrent threads, cross-device execution, and native OS sandboxes.

Open-sourced under **Apache-2.0**, created and maintained by **[Newvar (`newvar-ai`)](https://github.com/newvar-ai)**.

### Repositories

- **[`morphz-ai/morphz`](https://github.com/morphz-ai/morphz)** — Core Rust runtime (standalone single binary with SQLite & Web Dashboard, or cloud service with PostgreSQL & `trusted-gateway`), `morphz-edge` remote nodes, TypeScript & Rust SDKs, Yao language, frozen benchmarks, and open draft specifications.
- **[`morphz-ai/morphlink`](https://github.com/morphz-ai/morphlink)** — Multi-channel bridge connecting messaging applications to Morphz.

### Quick Install

```bash
# macOS & Linux
curl -fsSL https://morphz.dev/install.sh | sh -s -- setup
```

```powershell
# Windows PowerShell
irm https://morphz.dev/install.ps1 | iex; morphz setup
```

### Ecosystem & Links

- **Open-Source Runtime & Docs**: [morphz.dev](https://morphz.dev) · [English](https://morphz.dev/en) · [Documentation](https://morphz.dev/en/docs)
- **Research & Open Standards**: [Bilingual Preprint](https://morphz.dev/en/paper) · [Open Technical Standards (4 families, 12 drafts)](https://morphz.dev/en/standards)
- **Personal Agent Product (C-end)**: [morphz.ai](https://morphz.ai) ([English](https://morphz.ai/en)) — Web App in closed beta; Mac Desktop coming soon
- **Developer Cloud Service (B-end)**: [morphz.cloud](https://morphz.cloud) — Managed runtime hosting & cloud infrastructure
- **Releases**: [GitHub Releases](https://github.com/morphz-ai/morphz/releases) (`morphz` & `morphz-edge` for macOS, Linux, Windows)
- **Built by Newvar**: [newvar.ai](https://newvar.ai) · [contact@newvar.ai](mailto:contact@newvar.ai)
