# agent-ideation

反復作業を、検証済みの半自律ワークフローに変えるための6ステップガイド。

## 使い方

```
/agent-ideation
```

または「この作業を自動化したい」と相談するだけでも起動します。

## ステップ

1. **Problem Framing** — 課題と現行フロー、成功条件、制約を洗い出す
2. **Assumption Challenging** — 「人がやるしかない」を検証し、本当の制約と思い込みを分ける
3. **Solution Generation** — 自律度の異なる3案以上（Assistant / Collaborator / Agent）
4. **Solution Selection** — トレードオフを比較して1案を選び、詳細設計する
5. **Experiment Design** — 1〜2週間で終わる最小の検証実験を設計する
6. **Workflow Generation** — 実行可能なスキル、またはビルド仕様書を生成する

## 出力

- `problem_definition.md` — ステップ1〜5の記録
- `~/.claude/skills/<name>/SKILL.md` — 生成されたワークフロー
- または `build_spec.md` — アプリケーションとして作る場合

## 再開

`problem_definition.md` のあるフォルダで起動すると、続きから再開します。
