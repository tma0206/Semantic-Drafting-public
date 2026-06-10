# White Paper / ホワイトペーパー

## Purpose / 目的

This document explains the core idea of **Semantic Drafting** for general readers.
This repository publishes concepts, philosophy, and entry points for the framework.

Prompt internals, experiment code, and evaluation datasets are **not included in this repository**.

本ドキュメントは、**Semantic Drafting** の概念を一般読者向けに説明します。
本リポジトリは、フレームワークの思想と入口となる公開ドキュメントを提供します。

プロンプト本体、実験コード、評価データは**本リポジトリには含めません**。

*Landscape Oracle* is a related applied concept that shares the layered inquiry model described below; this white paper uses **Semantic Drafting** as the primary framing.

*Landscape Oracle* は、以下で述べる階層的な問いのモデルを共有する関連応用概念です。本ホワイトペーパーでは **Semantic Drafting** を主たる枠組みとして説明します。

## What It Means to "Not Stop Thinking Near Discomfort"
## 「違和感のそばで思考を止めない」とは

Semantic Drafting does not optimize for fast, final answers.
Instead, it treats discomfort, ambiguity, and weak signals as starting points for inquiry.
The framework supports users in keeping a question alive long enough to observe structure,
context, and constraints before deciding.

Semantic Drafting は、即答や断定を最適化する設計ではありません。
曖昧さや違和感、微細な兆しを「誤差」として捨てず、問いの起点として扱います。
結論を急ぐ前に、構造・文脈・制約を観察し続けるための思考補助を目指します。

## Four-Layer Model (L1-L4) / 4層モデル（L1-L4）

- **L4: Objective, philosophy, and stance / 目的・哲学・姿勢**
  - Defines why the inquiry exists and what should not be compromised.
  - 問いの存在理由と、譲れない姿勢を定める層。
- **L3: Context, discomfort, and signs / 文脈・違和感・兆し**
  - Captures weak cues, anomalies, and context shifts before they disappear.
  - 兆しや違和感、文脈の揺らぎを保持する層。
- **L2: Constraints, judgment, and training / 制約・判断・訓練**
  - Encodes practical criteria, boundaries, and repeatable decision routines.
  - 判断基準や運用制約を明示し、再現可能な判断を支える層。
- **L1: Observable form and phenomenon / 形として観測される現象**
  - Describes what is visible in artifacts, behavior, and outputs.
  - 目に見える現象・出力・ふるまいを扱う層。

## Why Return Questions Instead of Answers
## なぜ「答え」ではなく「問い」を返すのか

In open-ended domains, premature answers often hide important assumptions.
By returning a better question, Semantic Drafting helps users:

- surface hidden constraints,
- compare competing interpretations,
- and keep semantic integrity across long reasoning chains.

開放系の課題では、早すぎる答えが前提の見落としを固定化しやすくなります。
Semantic Drafting は「よりよい問い」を返すことで、隠れた制約の可視化、
解釈の比較、長い推論過程での意味的一貫性の維持を支援します。

## Further reading / 関連ドキュメント

For layer definitions, see [`../specifications/README.md`](../specifications/README.md).

層定義は [`../specifications/README.md`](../specifications/README.md) を参照してください。
