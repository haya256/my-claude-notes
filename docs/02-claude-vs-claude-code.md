---
title: Claude と Claude Code の違い
nav_order: 2
summary: Claude(AI モデルとチャットのアプリ)と Claude Code(コードを直して動かす道具)の違いと関係
keywords: [Claude, Claude Code, claude.ai, Cowork, チャット, CLI, ターミナル, エージェント, Claude API, Claude Platform, Agent SDK, Opus, Sonnet, Haiku, Fable, 料金, プラン, ANTHROPIC_API_KEY]
checked: 2026-12-20
verified: 未確認
thirdparty: []
source:
  - https://code.claude.com/docs/en/overview
  - https://claude.com/product/overview
  - https://claude.com/product/claude-code
  - https://claude.com/pricing
  - https://support.claude.com/en/articles/11145838-using-claude-code-with-your-pro-or-max-plan
  - https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork
---

# Claude と Claude Code の違い

## 要点

- **Claude** は、Anthropic の **AI そのもの(モデル)の名前**です。Opus・Sonnet・Haiku・Fable などの種類があります。同じ名前で、ブラウザ・デスクトップ・スマホで使える**チャットのアプリ**も指します
- **Claude Code** は、その Claude を使って**自分のコードを読み、ファイルを直し、コマンドを動かす道具**です。公式の説明では「an agentic coding tool that reads your codebase, edits files, runs commands」
- ひとことで言うと、**チャットは「相談相手」、Claude Code は「手を動かしてくれる作業者」**です。中で考えている AI(モデル)は同じ Claude です
- Pro・Max・Ultra・Team・Enterprise のプランなら、どちらも同じ契約で使えます。使用量の上限は、チャットと Claude Code で共通です(2026-12-20 時点)

## ことばの整理

「Claude」という名前は、いくつかのものに使われています。

| 名前 | 何か | たとえ |
|---|---|---|
| Claude(モデル) | AI そのもの。Opus・Sonnet・Haiku・Fable など | 頭脳 |
| Claude のアプリ(チャット) | claude.ai(ブラウザ)・デスクトップアプリ・スマホアプリで話す画面 | 相談の窓口 |
| Cowork | アプリの中で、プログラミング以外の仕事(表・スライド・調べものなど)を、何段階もの作業としてまかせる機能。公式は「Claude Code の、自分で動く力を、コード以外の仕事に持ってきたもの」と説明している | 事務の作業者 |
| **Claude Code** | 自分のパソコンやクラウドで、コードを読んで・直して・動かす道具 | 開発の作業者 |
| Claude API(Claude Platform) | 自分のプログラムから Claude を呼び出すしくみ。料金はプランとは別 | 部品として使う頭脳 |
| Agent SDK | Claude Code と同じ道具立てで、自分用のエージェントを作るための部品 | 作業者を自分で組み立てるキット |

## 何がちがうか

| | Claude のアプリ(チャット) | Claude Code |
|---|---|---|
| 主にやること | 質問に答える、文章を書く、相談にのる | コードを読む・ファイルを直す・コマンドを動かす・テストする |
| 自分のファイル | 自分で貼りつけたり、アップロードしたりしたものを読む | フォルダ(リポジトリ)の中を**自分で探して読み、直接書きかえる** |
| コマンド | 動かさない(答えの中にコマンドを書くだけ) | 許可をもらって**自分で動かす**(テスト・ビルド・git など) |
| git | なし | 変更をステージし、コミットのメッセージを書き、ブランチや PR を作る |
| 広げ方 | コネクタ・プロジェクトなど | `CLAUDE.md`・`settings.json`・MCP サーバー・スキル・フック・サブエージェントなど |
| 主な使う場所 | ブラウザ・デスクトップ・スマホのアプリ | ターミナル・エディタ(VS Code・JetBrains)・デスクトップアプリの「Code」タブ・ブラウザの claude.ai/code |

いちばん大きなちがいは、**Claude Code は自分で手を動かす**ことです。チャットでは「このコードを直すにはこう書けばいい」と答えてもらい、自分で貼りつけます。Claude Code では「直して」と頼むと、Claude が自分でファイルを開いて直し、テストを動かして確かめます。

## Claude Code を使える場所

公式ドキュメントによると、どこから使っても**同じ Claude Code のしくみ**につながっていて、`CLAUDE.md`・設定・MCP サーバーは共通です。

- **ターミナル(CLI)**:`claude` コマンド。いちばん機能がそろっている
- **エディタ**:VS Code の拡張機能(Cursor でも使える)、JetBrains のプラグイン(JetBrains は CLI を別に入れる必要がある)
- **デスクトップアプリ**:Claude のデスクトップアプリの「Code」タブ。デスクトップアプリには Claude Code が入っている
- **ブラウザ**:claude.ai/code。クラウドで動くので、自分の PC がなくてもよい。iOS・Android の Claude アプリからも使える

つまり、**デスクトップアプリやブラウザの中には「チャット」と「Code」が同居**しています。同じアプリでも、「Code」の方を開けば Claude Code です。

## 料金・プランとの関係(2026-12-20 時点)

- 料金表では、Free プランは Claude Code が「No」、Pro・Max・Ultra・Team・Enterprise は「Yes」です
- Pro・Max・Ultra では、チャットと Claude Code が1つの契約で使えて、**使用量の上限もいっしょに数えます**。チャットでたくさん使うと、Claude Code で使える分も減ります
- **API キーで使うと、別料金**です。環境変数 `ANTHROPIC_API_KEY` を設定していると、Claude Code はプランではなく API キーで動き、API の料金がかかります(ヘルプセンターの注意書き)
- Max・Team のプランについてくる API のクレジットは、Claude Code やアプリでは使えません(自分のプログラムから API を呼ぶとき用)
- 値段や上限は変わりやすいので、くわしくは公式の料金ページを見てください

## メモ

- 迷ったときの見分け方:**自分のファイルを Claude が直接さわるなら Claude Code**、話して答えをもらうだけならチャット
- Claude Code と Cowork はよく似ています。どちらも、目標を伝えて作業をまかせる道具です。Claude Code はコードと開発のための道具で、Cowork は「ターミナルがいらない」、コード以外の仕事のための道具です
- [01-new-projects.md](01-new-projects.md) の新しいプロジェクトの「スレッド」は、Claude Code のクラウドのセッションです。新しいプロジェクトは Claude Code のクラウドのセッションから先に始まり、チャット・Cowork にも広がっているところです
- この記事は、AI(Claude)が 2026-12-20 に公式のページを読んでまとめたものです。haya256 は自分ではまだ確かめていません。claude.com の概要ページの一部は、原文ではなく要約で読んでいます
