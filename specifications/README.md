# Specifications / 仕様定義

## Purpose / 目的

This document defines semantic roles for L1-L4 in the **Semantic Drafting** framework.
It specifies each layer's meaning, role, and dependency relations.

本ドキュメントは、**Semantic Drafting** フレームワークにおける L1–L4 の意味定義を示します。
各層の定義・役割・層間依存を明確にすることが目的です。

*Landscape Oracle* is a related applied concept that uses a similar layered model in some deployments.

*Landscape Oracle* は、一部の応用において類似の階層モデルを用いる関連概念です。

## Layer Definitions / 層の定義

### L4: Philosophy and Stance / 哲学・姿勢
- **Definition / 定義**: The normative orientation that defines why inquiry should continue.
- **Role / 役割**: Sets values, ethics, and non-negotiable principles.
- **Typical Artifacts / 主な記述**: mission, stance statements, boundary principles.

### L3: Discomfort and Signs / 違和感・兆し
- **Definition / 定義**: The layer that captures weak but meaningful signals in context.
- **Role / 役割**: Prevents early collapse of interpretation by preserving ambiguity cues.
- **Typical Artifacts / 主な記述**: observed anomalies, context drift notes, tension logs.

### L2: Judgment and Training / 判断・訓練
- **Definition / 定義**: Operational criteria and routines used for disciplined decisions.
- **Role / 役割**: Converts values and signals into repeatable evaluative actions.
- **Typical Artifacts / 主な記述**: decision rubrics, checklists, review protocols.

### L1: Phenomenon and Form / 現象・形
- **Definition / 定義**: Observable outputs, forms, and behavior in concrete instances.
- **Role / 役割**: Provides evidence and surface-level manifestations for interpretation.
- **Typical Artifacts / 主な記述**: generated text, artifacts, visible patterns, cases.

## Dependency Across Layers / 層間の依存関係

Top-down and bottom-up dependencies coexist:

- **L4 -> L3**: stance determines what counts as meaningful discomfort.
- **L3 -> L2**: captured signs become targets for judgment and training.
- **L2 -> L1**: decision criteria shape what appears in outputs and behavior.
- **L1 -> L2/L3/L4 (feedback)**: observed outcomes can revise criteria, signals, and even stance.

依存関係は一方向ではなく、循環的です。
L4 の姿勢が L3 の観測感度を規定し、L3 の兆しが L2 の判断軸を形成し、
L2 の運用が L1 の現象として現れます。さらに L1 の観測結果は上位層へ
フィードバックされ、定義や姿勢の再調整を促します。

## Scope Notice / スコープに関する注意

This public repository includes conceptual definitions only.
Prompt internals and experiment datasets are intentionally excluded.

本公開リポジトリには概念定義のみを含みます。
プロンプト本体および実験データは意図的に含めません。
