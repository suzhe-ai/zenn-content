# suzhe-ai / zenn-content

[Zenn.dev](https://zenn.dev/) の GitHub リポジトリ連携（Zenn CLI 標準構成）に準拠した日本語エンジニア向け技術記事リポジトリです。

## 収録記事（`articles/`）

1. [`articles/gpt63-272k-cliff-codex-429-mcp-guide.md`](articles/gpt63-272k-cliff-codex-429-mcp-guide.md) — GPT-6.3 Astra の 272K トークン 2 倍料金崖・Claude 5.6 キャッシュ損益分岐点・Codex CLI 429 切り分けとオープンソース MCP 検証
2. [`articles/japan-chatgpt-stripe-decline-fix-2027.md`](articles/japan-chatgpt-stripe-decline-fix-2027.md) — 日本のデビットカード・JCB で ChatGPT 決済が失敗する仕組みと、既存アカウントの履歴を守りながら継続利用するための実務チェックリスト

## Zenn 連携手順

1. Zenn の管理画面から「GitHub リポジトリ連携」を開く
2. 本リポジトリ `suzhe-ai/zenn-content` の `main` ブランチを接続
3. `articles/*.md` の `published: true` に従い自動で公開・更新されます
