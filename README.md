# sugar-news-article

インドネシアのニュースの日本語要約を表示するページ（GitHub Pages）。

- `index.html?id=<記事の ID>` で記事を、何も付けずに開くと最近の一覧を表示する
- データは Supabase の `news_articles` テーブルから publishable key で読む（読み取りだけ）
- 記事は Claude の routine が毎朝 Supabase の Edge Function `news-ingest` に送り、Slack にも投稿される
- 本文の全文は保存しない。日本語の要約と元記事へのリンクだけ
- RSS フィード: https://opvhclbdoklpwmnjbifa.supabase.co/functions/v1/news-feed （Supabase の Edge Function `news-feed`。直近50本）
