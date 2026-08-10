# AI Agents Bootcamp — Claude Code プラグイン

受講生向けの配布リポジトリです。`agent-ideation` プラグインを Claude Code に追加します。

## これは何をするもの？

「毎週やっているこの作業、なんとかならないか」という段階から、**実際に動くワークフロー**までを6ステップで案内します。

1. 課題の言語化 — どの作業の、どこが非効率なのか
2. 前提の検証 — 「これは人間がやるしかない」は本当か
3. 解決案の発散 — 自律度の異なる3案以上
4. 選択と設計 — トレードオフを見て1案に絞り、詳細化
5. 実験設計 — 1〜2週間で検証できる最小の実験
6. スキル生成 — Claude Code で実行できる形に落とす

最後には `~/.claude/skills/` の中に、自分専用のスキルが1つできあがります。

## 導入手順

### 1. Claude Code を最新にする

```shell
npm install -g @anthropic-ai/claude-code@latest
# Homebrew の場合: brew upgrade claude-code
```

### 2. プラグインを入れる

Claude Code を起動して、次の2行を順に実行します。

```shell
/plugin marketplace add YOUR-GITHUB-ORG/ai-agents-bootcamp
/plugin install agent-ideation@ai-agents-bootcamp
```

> `YOUR-GITHUB-ORG` は配布時に実際のGitHubアカウント名／組織名に置き換えてください。

インストール後に `Run /reload-plugins to activate.` と表示されたら、`/reload-plugins` を実行してください。

### 3. 使う

```shell
/agent-ideation
```

あるいは、ただ普通に相談するだけでも起動します。

> 毎週の定例レポート作成に時間を取られています。なんとかしたい。

## 途中でやめても大丈夫です

進行状況は作業フォルダの `problem_definition.md` に保存されます。次回同じフォルダで起動すれば、続きから再開します。**同じフォルダで作業してください。**

## できあがるもの

| ファイル | 中身 |
|:--|:--|
| `problem_definition.md` | 課題定義、前提分析、解決案、選定理由、実験計画 |
| `~/.claude/skills/(あなたのスキル名)/SKILL.md` | 実際に動くあなた専用のワークフロー |
| または `build_spec.md` | アプリとして作る場合の仕様書 |

## この次にやること

Step 6 で作ったものを、実際に動かして改善します。

アプリケーションとして開発する場合は、実装フェーズで [Superpowers](https://github.com/obra/superpowers) を併用すると、TDD とコードレビューを含む開発プロセスに乗せられます。

```shell
/plugin marketplace add obra/superpowers-marketplace
/plugin install superpowers@superpowers-marketplace
```

`build_spec.md` を渡したうえで `/superpowers:brainstorm` から始めるのが推奨の流れです。

## うまく動かないとき

**`/plugin` コマンドが無い**
Claude Code のバージョンが古い状態です。手順1で更新してください。

**スキルが呼び出されない**
`/plugin` の Installed タブに `agent-ideation` があるか確認してください。あれば `/agent-ideation` と直接打てば確実に起動します。

**キャッシュが壊れた場合**

```shell
rm -rf ~/.claude/plugins/cache
```

を実行し、Claude Code を再起動してから再インストールしてください。

## 講師向けメモ

- ステップの本文は `plugins/agent-ideation/skills/agent-ideation/references/` にあります。カリキュラム変更はここを編集してください。
- 進行制御と教育方針は `SKILL.md` 本体にあります。
- 更新すると受講生側には自動では届きません。`/plugin marketplace update ai-agents-bootcamp` を案内するか、講座側でマーケットプレイスの auto-update を有効にするよう伝えてください。
- 公開前に `claude plugin validate .` でスキーマを検証できます。
