# Semantic Drafting (Public Documentation)

**Semantic Drafting** is a framework for preserving expert judgment in AI-assisted generation through layered semantic constraints. This public repository is a minimal documentation hub for the concepts, specifications, and publication pointers related to Semantic Drafting, **L4 Constraint Quality**, and **Authority Check**.

It is intended for readers who want to understand the ideas and layered definitions—not for running experiments or production integrations.

Published preprint information, Zenodo URL, DOI, and BibTeX are listed in [`academic/arxiv/README.md`](academic/arxiv/README.md).

---

## 日本語概要

**Semantic Drafting（意味論的製図）** は、AI支援生成において専門判断を保持するための階層的制約の考え方を整理したフレームワークです。

本リポジトリは、Semantic Drafting および関連する **L4 Constraint Quality**、**Authority Check** について、公開可能な説明資料をまとめた**公開用ドキュメント母艦**です。

- 概念の入口: [`white-paper/`](white-paper/)
- 層（L1–L4）の意味定義: [`specifications/`](specifications/)
- 論文・プレプリントへの導線: [`academic/arxiv/`](academic/arxiv/)（引用情報は [`academic/arxiv/README.md`](academic/arxiv/README.md) を参照）

---

## What this repository does **not** include

To reduce risk before public release, this repository **does not** ship:

- experiment code or evaluation scripts
- API keys, tokens, or environment configuration (`.env`, MCP server configs, etc.)
- prompt internals, experiment logs, or raw datasets (CSV/XLSX and similar)
- internal notes or unpublished manuscript trees

If you implement workflows based on these ideas, you remain responsible for your own tooling, data handling, and review processes. Materials here are **conceptual and documentary**; they are not a guarantee of safety, compliance, or fitness for a particular use case. See [`DISCLAIMER.md`](DISCLAIMER.md).

---

## Repository layout

| Path | Role |
|------|------|
| [`white-paper/`](white-paper/) | Core concepts (Japanese and English) |
| [`specifications/`](specifications/) | Semantic layer definitions (L1–L4) |
| [`academic/arxiv/`](academic/arxiv/) | Publication pointers and citation guidance |
| [`LICENSE`](LICENSE) | CC BY 4.0 |
| [`DISCLAIMER.md`](DISCLAIMER.md) | Limitations and responsible use |

---

## License

See [`LICENSE`](LICENSE) (Creative Commons Attribution 4.0 International).
