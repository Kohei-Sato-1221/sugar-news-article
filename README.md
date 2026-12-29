# sugar-news-article

ニュースの日本語要約を表示するページ（GitHub Pages）。ニュースの種類（topic）ごとに一覧が分かれる。

| topic | 一覧 | RSS | 更新 |
|---|---|---|---|
| `indonesia` | `./`（何も付けない） | https://opvhclbdoklpwmnjbifa.supabase.co/functions/v1/news-feed | 月・木の朝。Slack にも投稿 |
| `crypto` | `./?topic=crypto` | https://opvhclbdoklpwmnjbifa.supabase.co/functions/v1/news-feed?topic=crypto | 毎朝。Slack には投稿しない |

- `index.html?id=<記事の ID>` で記事を表示する（種類は記事から判断する）
- データは Supabase の `news_articles` テーブルから publishable key で読む（読み取りだけ）
- 記事は Claude の routine が Supabase の Edge Function `news-ingest` に `topic` を付けて送る
- 種類を増やすときは、Edge Function の `topics.ts` と、`index.html` の `TOPICS` の両方に足す
- 本文の全文は保存しない。日本語の要約と元記事へのリンクだけ

