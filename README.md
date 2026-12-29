# sugar-news-article

ニュースの日本語要約を表示するページ（GitHub Pages）。ニュースの種類（topic）ごとに一覧が分かれる。

| topic | 一覧 | RSS | 更新 |
|---|---|---|---|
| `indonesia` | `./`（何も付けない） | https://opvhclbdoklpwmnjbifa.supabase.co/functions/v1/news-feed | 月・木の朝。Slack にも投稿 |
| `crypto` | `./?topic=crypto` | https://opvhclbdoklpwmnjbifa.supabase.co/functions/v1/news-feed?topic=crypto | 毎朝。Slack には投稿しない |
| 日経朝刊 | `./nikkei/` | https://kohei-sato-1221.github.io/sugar-news-article/nikkei/feed.xml | sugar-news-nikkei のスキル `/nikkei-today` を起動したとき |

- `index.html?id=<記事の ID>` で記事を表示する（種類は記事から判断する）
- データは Supabase の `news_articles` テーブルから publishable key で読む（読み取りだけ）
- 記事は Claude の routine が Supabase の Edge Function `news-ingest` に `topic` を付けて送る
- 種類を増やすときは、Edge Function の `topics.ts` と、`index.html` の `TOPICS` の両方に足す
- 本文の全文は保存しない。日本語の要約と元記事へのリンクだけ

## 日経朝刊（`nikkei/`）

Supabase は使わず、手元のリポジトリ sugar-news-nikkei（`~/Workspace/sugar-news-nikkei`） が静的なファイルを書き出す。

- `nikkei/index.html`・`nikkei/feed.xml`: 見出しと Claude の要約だけ（公開）。リンク先は MacBook の中の本文ページ（`file://`）
- `nikkei/local/`: 本文入りの静的 HTML と原文データ。**Git に入れない**（`.gitignore`）。本文は GitHub に置かない
