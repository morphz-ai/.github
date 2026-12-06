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
curl -fsSL https://morphz.ai/install.sh | sh -s -- setup
```

```powershell
# Windows PowerShell
irm https://morphz.ai/install.ps1 | iex; morphz setup
```

### Links

- **Website & Docs**: [morphz.ai](https://morphz.ai) · [English](https://morphz.ai/en) · [Documentation](https://morphz.ai/en/docs)
- **Research & Specs**: [Bilingual Preprint](https://morphz.ai/en/paper) · [Open Technical Standards (4 families, 12 drafts)](https://morphz.ai/en/standards)
- **Releases**: [GitHub Releases](https://github.com/morphz-ai/morphz/releases) (`morphz` & `morphz-edge` for macOS, Linux, Windows)
- **Commercial Cloud & Enterprise**: [newvar.ai](https://newvar.ai) · [contact@newvar.ai](mailto:contact@newvar.ai)
