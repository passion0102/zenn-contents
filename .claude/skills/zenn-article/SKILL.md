---
name: zenn-article
description: このリポジトリ（Zenn と GitHub 連携した zenn-contents）で Zenn の記事を作る・下書きを書く・推敲する・画像を入れる・プレビューする・公開や予約公開をする。「Zenn の記事を書きたい」「下書きを進めて」「画像を入れたい」「プレビューして」「公開して」「◯日に公開されるようにして」で使う。Zenn の本（books/）は対象外。
---

# Zenn の記事を書いて公開する

Zenn には投稿 API が無い。
このリポジトリの main に push すると、Zenn の GitHub 連携が `articles/*.md` と `images/` を取り込む。
`published: false` の記事は push しても公開されず、Zenn のダッシュボードに下書きとして出る。

push は下書きでも外に出る操作なので、どの push の前もユーザーの了承を得る。
PR は使わず、main に直接 commit して push する（個人のリポジトリで、main が公開の経路のため）。
パッケージは npm で管理している（`package.json` の `packageManager`）。`nr` はそれに従って動く。

## 1. 記事を作る

slug・タイトル・type・絵文字はエージェントが案を出し、ユーザーの確認を取ってから作る。slug は公開後に変えられない（URL になる）。

```sh
nr new:article --slug <slug> --title "<タイトル>" --type <tech|idea> --emoji <絵文字> --published false
```

- slug は `a-z0-9`・`-`・`_` の 12〜50 字。`articles/<slug>.md` が既にあれば別の slug にする
- type は技術の解説なら `tech`、経験・考え・プロセスの話なら `idea`

## 2. 下書きを書く

- 書く前に、読者・伝えたい結論・根拠になる事実（数字・期間・具体例）をユーザーに聞く。事実を補って作らない。答えが揃うまでは見出しの骨子と、各節で聞きたいことを `<!-- TODO: -->` で書いて止める
- 日本語は `japanese-tech-writing` skill に従って書く
- 書き終えたら `yomiyasu` で推敲する。原稿を scratchpad にコピーし、scratchpad で `python3 ~/.claude/skills/yomiyasu/scripts/yomiyasu_check.py run --source <推敲前> --final <推敲後>`、仕上げに `verify --final <推敲後>` を実行する（`.yomiyasu/` をリポジトリに入れないため）
- 既存の記事を推敲するときは、記事を読んでから同じ手順で yomiyasu を通し、before/after をユーザーに見せる
- front matter の `topics` は小文字の英数字で 1〜5 個
- Zenn 独自の記法: `:::message` / `:::message alert` / `:::details タイトル`（どれも `:::` で閉じる）、リンクカード `@[card](URL)`、脚注 `[^1]`、` ```mermaid `

### 画像

- `images/<slug>/` に置く。ファイル名は内容を表す英小文字とハイフン（例 `release-timeline.png`）。形式は png・jpg・webp・gif
- 1 枚 3MB まで。超えたら `sips -Z 1600 <file>` などで縮める
- 本文からは `![説明](/images/<slug>/<file>)` で参照する。幅を指定するなら `![説明](/images/<slug>/<file> =600x)`

## 3. プレビューする

- ユーザーに見せる: `nr preview` を background で起動し、`http://localhost:8000/articles/<slug>` を伝える。8000 が使われていれば `npx zenn preview --port <空いた番号>`。見終わったら止める
- エージェントが確かめる: `npx zenn preview --port <空いた番号> --no-watch` を background で起動し、`curl http://localhost:<番号>/api/articles/<slug>` で front matter と本文の HTML が返るのを見て止める

## 4. Zenn に上げる

### 下書きのまま Zenn で見る

`published: false` のまま、ユーザーの了承を得て次を行う。

```sh
git add articles/<slug>.md images/<slug>
git commit -m "<slug>: <変えた内容>"
git push origin main
```

https://zenn.dev/dashboard/deploys で取り込みの成否を、https://zenn.dev/dashboard で下書きの記事を見る。

### 公開する

1. 本文に `<!-- TODO: -->` が残っていない・`topics` が 1 つ以上ある・プレビューをユーザーが見た、を確かめる。欠けていれば公開せずに伝える
2. front matter を `published: true` にする
3. 予約公開なら、さらに `published_at: "YYYY-MM-DD HH:mm"`（日本時間）を足す。「来週月曜」のような言い方は日付に直し、その日付をユーザーに確かめる。`published: true` と `published_at` が未来の日時の組み合わせで、その日時まで予約になる
4. ユーザーの了承を得て、上と同じ手順で commit（メッセージは `publish <slug>`）して push する
5. https://zenn.dev/dashboard/deploys で取り込みの成功を確かめ、公開なら `https://zenn.dev/<ユーザー名>/articles/<slug>` を開いて表示を確かめる
