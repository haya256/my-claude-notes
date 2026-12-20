---
title: 音声入力(2026年12月のパワーアップ)
nav_order: 4
summary: Quick write(どのアプリにも音声で入力)、対応言語の拡大、ライブ翻訳、音声モードの作業依頼、Claude Code の /voice と音声通話
keywords: [Microphone unavailable, マイクの許可, 音声入力, 音声, ディクテーション, dictation, Quick write, クイックライト, Dictate anywhere, Clean up dictation, ライブ翻訳, live translation, 音声モード, voice mode, Talk to Claude, /voice, push-to-talk, 対応言語, 日本語, WSL, WSLg]
checked: 2026-12-20
verified: 一部自分で確認
thirdparty: []
source:
  - https://claude.com/resources/articles/talk-instead-of-type
  - https://claude.com/changelog/dictate-with-quick-write
  - https://support.claude.com/en/articles/18981055-use-quick-write-in-claude-desktop
  - https://support.claude.com/en/articles/19080023-use-live-translation
  - https://support.claude.com/en/articles/11101966-use-voice-mode
  - https://support.claude.com/en/articles/10065434-use-dictation-on-claude-mobile
  - https://code.claude.com/docs/en/voice-dictation
  - https://github.com/anthropics/claude-code/issues/110407
  - https://zenn.dev/tapoh/articles/mic-no-device-found-virtual-camera
  - 自分で確認(Windows での Quick write と「Microphone unavailable」の直し方)
---

# 音声入力(2026年12月のパワーアップ)

## 要点

- 2026-12-17 に、Anthropic が音声まわりをまとめてパワーアップしました。いちばん大きいのは **Quick write(クイックライト)** です。**Claude のデスクトップアプリを入れておけば、メール・チャット・ブラウザなど、ほとんどのアプリにキーを押しながら話すだけで入力できます**(ベータ)
- 話した言葉は、Claude が**整えてから**入力します。「3時に会おう、あ、やっぱり4時で」と言うと「4時に会おう」になります
- あわせて、対応する言語が増えました。音声入力は 23 → **60言語**、音声モード(Claude と声で会話する)は 15 → **50言語**です。日本語も入っています(英語以外はベータ)
- ほかに、スマホの**ライブ翻訳**、音声モードで**話しながら作業を頼める**機能、**Claude Code との音声通話**(ウェブ・デスクトップ)も加わりました

## 何が加わったか(一覧)

| 機能 | ひとことで | 使う場所 | プラン |
|---|---|---|---|
| **Quick write**(新しい) | どのアプリにも、話して入力。下書きや書き直しも頼める | デスクトップアプリ(Mac・Windows・Linux) | Free・Pro・Max・Ultra(ベータ)。Team・Enterprise はまだ |
| **ライブ翻訳**(新しい) | 1台のスマホで、ちがう言葉を話す人と対面で会話 | iPhone・Android | Pro・Max・Ultra(ベータ) |
| **音声モードで作業を頼む**(新しい) | 声で会話しながら、スライド作りなどの作業をまかせる | スマホ・デスクトップ・ウェブ・CarPlay | Pro・Max・Ultra・Team |
| **Claude Code と音声通話**(新しい) | Claude Code に声で話しかけて作業してもらう | ウェブ・デスクトップアプリの Claude Code | Pro・Max・Ultra・Team(ベータ) |
| 音声入力(スマホ) | チャットの入力欄に話して入力。**60言語に**(前は23) | iPhone・Android | すべてのプラン |
| 音声モード | Claude と声で会話。**50言語に**(前は15) | スマホ・デスクトップ・ウェブ | すべてのプラン |
| Claude Code の `/voice` | ターミナルの Claude Code に話して入力 | CLI・VS Code の拡張機能 | claude.ai のアカウントで使うとき |

## Quick write の使い方

### オンにする

1. Claude のデスクトップアプリを新しくする(19.28495.0 以降が必要)
2. 「Settings」→「Desktop app」→「Quick write」の「**Dictate anywhere**」をオンにする → 説明を読んで「Got it」
3. Mac では、アクセシビリティとマイクの許可を出す

### 話して入力する

1. 入力したい場所(メールの本文など)をクリックする
2. **右 Command(Mac)/右 Ctrl(Windows・Linux)を押したまま話す**
3. キーをはなすと、整えた文章がカーソルの位置に入る。やめるときは Esc

- 整えてほしくない(言ったとおりに入れたい)ときは、「**Clean up dictation**」をオフにします(最初はオン)
- ヘルプには、ほかに「話しかける」用(右 Command+右 Option/右 Ctrl+右 Shift)と、「文字で頼む」用(右 Option/右 Alt)のキーもあります。文章を選んでから頼むと、Claude が書き直したり、その文章について答えたりします
- 「Write for me」(返事の下書きを書いてもらう)にも、別のショートカットがあると発表されています。どのキーかは、ここで読んだページでははっきりしませんでした(未確認)

### Quick write でできないこと

- 1回の入力は**2分**で自動的に止まる
- ターミナル、パスワード管理アプリ、パスワードなどの入力欄、「入力しない」に入れたアプリ、文字の入力欄でないところには入力しない
- Linux は **X11 だけ**(Wayland では使えない)。Mac は macOS 14 以降
- Google ドキュメントでは、入力欄に貼りつけて使う。コードのエディタで複数行になるときは、「Copy」ボタンが出る
- 選んだ文章を書き直すと、書式(太字など)は消えて、ただの文字になる
- 画面を撮ることはしない。何も選んでいないとき、ウィンドウの文字を読んでよいか聞くことがあり、許可したときだけ読む

### 「Microphone unavailable」と出て使えないとき(Windows)

haya256 の Windows の PC で、右 Ctrl を押すと「**Microphone unavailable**」と出て、入力できませんでした。次のようにして直りました。

- **原因**:Windows のマイクの許可で、**Claude アプリだけが「拒否」**になっていた。マイク全体と「デスクトップアプリ」のアクセスは許可されていた
- Windows の Claude デスクトップアプリは、ストア形式(パッケージ)のアプリとして入ることがある。その場合、「デスクトップアプリにマイクへのアクセスを許可する」では許可されず、**アプリごとのスイッチ**で許可する必要がある
- **直し方**:
  1. 「設定」→「プライバシーとセキュリティ」→「マイク」を開く(`Win+R` で `ms-settings:privacy-microphone` でも開ける)
  2. 「アプリにマイクへのアクセスを許可する」の一覧で、**Claude をオン**にする
  3. Claude デスクトップアプリを完全に終わらせて(タスクトレイからも終了)、起動し直す
- 確かめ方:AI(Claude)が PowerShell でレジストリを読んで見つけた。`HKCU:\Software\Microsoft\Windows\CurrentVersion\CapabilityAccessManager\ConsentStore\microphone` の下の `Claude_…` の `Value` が `Deny` だった(許可すると `Allow` になる)

それでも直らないときに、ネットで挙がっていたこと(どれもクイックライトで起きたものかは未確認):

- Windows のチャットの音声入力は、アプリごとに選んだマイクを使わず、**Windows の既定の入力の機器**で録音する、という報告がある([GitHub の issue #110407](https://github.com/anthropics/claude-code/issues/110407))。「設定」→「システム」→「サウンド」→「入力」で、使うマイクを既定にする
- 反応しない**仮想カメラ**(古い NVIDIA Broadcast・OBS Virtual Camera など)があると、マイクの一覧が作れず「No device found」になった、という音声モードの報告がある([Zenn の記事](https://zenn.dev/tapoh/articles/mic-no-device-found-virtual-camera))。使っていない仮想カメラをアンインストールしたら直ったそう
- 公式ヘルプの「キーを押しても何も起きないとき」:キーを少し長めに押す/「Dictate anywhere」がオンか/キーが Off になっていないか/Claude にマイクの許可があるか/ネットにつながっているか

### プライバシー

- **音声は保存されない**(ヘルプ:「Audio isn't stored.」)
- 文字にした内容も、ふつうは保存されない。ただし、Claude が整えたものや、Claude に作業を頼んだものは、Quick write の一覧に残る(チャットの履歴には出ない)。「Settings」→「Privacy」で消せる
- 安全のための確認に回ったものをのぞいて、学習には使われない

## スマホの音声入力・音声モード

- **音声入力**:チャットの入力欄の右のマイクを押して話す → 矢印で送る。言語は「Settings」→「Voice and dictation」→「Dictation」の「Language」
- **音声モード**:入力欄の、音の波のアイコンを押す。ふだんは手を使わずに会話できる。うるさい所では、ボタンを押している間だけ聞く「push-to-talk」も使える。言語は「Spoken language」で選ぶ
- 音声モードでは、ふだんのチャットと同じモデルを使う(Fable は使えない)。使用量に数えられる
- 音声は、ふつうは文字にしたあと残らない。文字にした内容はチャットの履歴に残る

## ライブ翻訳(スマホ)

- チャットで「フランス語を話す人と話したいので手伝って」のように頼む → 2つの言語を確かめて「Start」
- 1台のスマホをふたりで使う。訳した文を画面に出して、読み上げもする。イヤホンをつけていても、スマホのスピーカーとマイクを使う
- アプリから出たり、画面をロックしたりすると終わる。会話は「English and French」のような名前でチャットに残る
- 医療・法律・緊急のときには頼らないよう、注意書きがある

## Claude Code の音声

### ウェブ・デスクトップの Claude Code:音声通話(ベータ)

- 入力欄の「**Talk to Claude**」を押すと、Claude Code と声で話せる。終わるときは「End call」
- 権限の確認や、計画の承認は、これまでどおり画面に出る
- Pro・Max・Ultra・Team。Team・Enterprise で、組織の Owner が音声モードをオフにすると、これも使えなくなる

### ターミナルの Claude Code:`/voice`

これは 12 月の新機能ではなく、2026 年 3 月ごろからある機能です。

- `/voice` でオン・オフ。最初は「hold」(**Space を押している間だけ録音**、はなすと文字になる)。`/voice tap` にすると、1回押して始め、もう1回押して送る
- 言語は設定の `language` を使う(日本語 `ja` も入っている。対応は20言語)
- 録音は、言葉が聞きとれないまま60秒たつか、全部で10分たつと止まる
- 文字にする処理は、使用量(`/usage`)に数えられない
- claude.ai のアカウントで使うときだけ(API キーでは使えない)。手元のマイクが要るので、クラウドや SSH のセッションでは使えない
- **WSL では WSLg が必要**(WSL1 は使えない)

## メモ

- 「パワーアップ」として話題になっているのは、主に Quick write です。前は、Claude の音声入力は Claude のアプリの中だけでしたが、Quick write で**ほかのアプリでも**使えるようになりました
- Quick write の音声入力が使えるプランは、記事によって書き方がちがいます(「Free から」と「Pro から」)。ここでは公式の変更履歴とヘルプの「Free・Pro・Max・Ultra」に合わせました
- 検索結果では、Claude のダウンロードページに「Linux では音声入力は使えない」という書き方が出てきました(ページそのものは読んでいない)。一方で、Quick write のヘルプには「X11 なら使える」とあります。ヘルプの方が新しくくわしいので、そちらに合わせました
- この記事は、AI(Claude)が 2026-12-20 に公式のページを読んでまとめたものです。haya256 が自分で確かめたのは、**Windows のデスクトップアプリで Quick write が使えたことと、「Microphone unavailable」の直し方**だけです(2026-12-20、Claude デスクトップアプリ 19.39161.4.0)。ほかの部分はまだ試していません。発表から3日しかたっていないベータなので、変わりやすい内容です
