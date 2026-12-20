---
title: Artifact の共有(Pro プランで編集に招待できるか)
nav_order: 3
summary: Artifact を誰に・どこまで見せられるか。Pro プランでメールで招待し、編集してもらえるか
keywords: [Artifact, アーティファクト, 共有, Share, 招待, Invite people by email, Viewer, Commenter, Editor, 編集, 閲覧, コメント, Anyone with the link, リンク, Only you, Pro, Max, Ultra, Free, Team, Enterprise, Publish, legacy artifact, claude.ai/artifacts, /artifacts]
checked: 2026-12-20
verified: 未確認
thirdparty: []
source:
  - https://support.claude.com/en/articles/9547008-share-artifacts
  - https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them
  - https://code.claude.com/docs/en/artifacts
  - https://support.claude.com/en/articles/16994751-artifacts-admin-guide-for-team-and-enterprise-plans
---

# Artifact の共有(Pro プランで編集に招待できるか)

## 要点

- **できます。** 個人の Pro プランでも、Artifact に**ほかの人をメールで招待**し、権限を「**Editor(編集できる)**」にできます。Max・Ultra も同じです。ただし、メールでの招待は**ベータ**です(2026-12-20 時点)
- 招待された人は、**Claude のアカウント**でサインインして受けとります。招待されたメールアドレスとちがうアカウントでも受けとれます
- 招待とは別に「**Anyone with the link(リンクを知っている人)**」でも共有できます。ただし、リンクで開いた人は**見るだけ**です。編集してもらうには、メールで招待します
- Free プランは、メールでの招待はできません。リンクでの共有だけで、それもドキュメント・スライド・シートに限られます

## 権限の種類

招待するときに、相手ごとに「Their access」で選びます。

| 権限 | できること |
|---|---|
| Viewer | 開いて見る。コメントを読む |
| Commenter | Viewer に加えて、コメントを書く。用意されたファイルをダウンロードする |
| Editor | Commenter に加えて、**中身を変える** |
| Contributor | Team・Enterprise だけ。Artifact にためたデータは変えられるが、Artifact そのものは変えられない |

## Pro プランで編集に招待する手順

1. ブラウザかデスクトップアプリで、Artifact を開く(スマホのアプリでは共有の設定は変えられない)
2. 「Share」を押す
3. 「Invite people by email」に相手のメールアドレスを入れる
4. 「Their access」で「Editor」を選ぶ
5. 「Invite」を押す → 相手に招待のメール(英語)が届く

## 組織の外から招待した Editor にできないこと

Pro の個人プランで招待した人は、みんな「組織の外の人」です。Editor でも、次の制限があります。

- Artifact を消すことはできない
- **ほかの人を招待できる**(そのときは持ち主に知らせが来る)
- アップロードできるのは画像と動画だけ
- Artifact の中の、Claude を呼ぶ部分や、持ち主のコネクタを使う部分は、その人のところでは動かない。ドキュメントとシートは別で、招待された人が自分の Claude に作業を頼める
- コメントで人をメンションしたり、コメントのメールの知らせを受けとったりはできない
- 「Anyone with the link」でも共有している Artifact や、シートには、コメントできない

## 招待のときに気をつけること

- **招待のメールを転送されると、転送先の人も受けとれます。** Pro・Max・Ultra では、招待メールのリンクを持っている人なら、誰でも自分の Claude のアカウントで受けとれます。ひとつの招待を受けとれるのは1人だけです
- まだ受けとられていない招待は、30日で切れます。受けとられた招待は切れません
- 組織の外から招待できるのは、1つの Artifact につき50人までです(受けとり待ちの人も数える)

## 共有をやめる

- 「Share」→「Who has access」で「**Only you**」にすると、リンクでの共有は止まります
- **ただし、Pro・Max・Ultra では、招待した人はそのまま見られます。** 招待した人の権限を開いて、1人ずつ「Remove」します。Artifact を消すと、全員が見られなくなります
- 作ったチャットを消しても、共有が止まるとは限りません

## リンクで共有する(Anyone with the link)

- たいていの Artifact は、Claude のアカウントがなくても開けます
- ドキュメントは、2026-12-14 の午後4時(太平洋時間)より後に作ったものなら、アカウントがなくても開けます。それより前のドキュメントと、すべてのシートは、サインインが要ります
- サインインしていない人には、コメントが見えません。Claude やコネクタを使う部分も動きません

## プランごとのちがい

| プラン | リンクで共有 | メールで招待 |
|---|---|---|
| Free | ドキュメント・スライド・シートだけ(アカウントを作って30日以上たっていること) | できない |
| Pro・Max・Ultra | すべての Artifact | できる(ベータ)。Viewer・Commenter・Editor |
| Team・Enterprise | 組織の設定で External sharing がオンのときだけ | できる。「Anyone at(組織)」で組織全体にも共有できる。組織の外への招待は、Team は最初からオン、Enterprise は最初はオフ |

## メモ

- **前からある Artifact(legacy artifact)**:2026-09-16 より前にチャットで作った Artifact は、しくみがちがいます。共有は「Publish」ボタンで、リンクを知っている人は誰でも、アカウントなしで見て使えます。「Unpublish」すると、ためたデータも消え、**もう一度 Publish することはできません**。人を指定して編集に招待するしくみはありません
- 作った Artifact は、claude.ai/artifacts(「Your library」)にまとまっています
- **Claude Code で作った Artifact**:Claude Code からも Artifact(セッションの結果を見せるページ)を公開できます。Pro・Max・Ultra・Team・Enterprise で、`/login` でサインインしているときに使えます(API キーでは使えない)。作ったばかりのときは自分だけが見られます。共有はページの上の「Share」から行います。Claude Code の公式ドキュメントには、Team・Enterprise の Editor・Commenter のことは書かれていますが、**Pro で編集に招待できるかは書かれていません**(ヘルプセンターの説明は Artifact 全体のものなので、Claude Code で作ったものでも同じと考えられるが、未確認)
- **招待された人のプラン**:ヘルプセンターには「Claude のアカウントが要る」としか書かれていません。**Free プランの人を招待して編集してもらえるかは、はっきり書かれていません**(未確認)
- この記事は、AI(Claude)が 2026-12-20 に公式のページを読んでまとめたものです。haya256 は自分ではまだ確かめていません。ヘルプセンターのページは「Updated this week」とあり、よく変わっています
