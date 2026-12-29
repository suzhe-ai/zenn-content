---
title: "GPT-6.3の272K料金2倍崖とCodex 429対処法をMCPで検証"
emoji: "⚡"
type: "tech"
topics: ["chatgpt", "codex", "mcp", "openai", "claude"]
published: true
---

## はじめに

2026年末の主要 LLM アップデート以降、Codex CLI や Claude Code を日常的に回す開発者から「従量課金 API の請求が想定の 2 倍以上に跳ね上がった」「契約中のサブスクリプションがあるのに Codex CLI で `HTTP 429 insufficient_quota` が出る」という相談が急増しています。

本記事では、料金計算で最も見落としやすい **2 つの非線形しきい値（GPT-6.3 Astra の 272K 崖と Claude 5.6 のキャッシュ損益分岐点 21.74%）** と、Codex CLI の 429 エラーを 10 秒で切り分ける実践手順、さらに誰でも無料で再現検証できる MIT ライセンスの MCP サーバー設定までを整理します。

## 1. GPT-6.3 Astra の 272K トークン「全体 2 倍」料金崖

GPT-6.3 Astra の標準 API 単価は、入力 `$8 / 1M` トークン（キャッシュヒット時 `$0.40 / 1M`）、出力 `$40 / 1M` トークンです。

注意が必要なのは **1 リクエストあたりの入力トークン数が 272,000 を超えた瞬間** の課金ルールです。超過分だけが高くなるのではなく、**そのリクエスト全体の単価が一括で 2 倍**（入力 `$16 / 1M`、出力 `$80 / 1M`）に切り替わります。

テストログや差分を積み上げる多段階エージェント実行では、25〜30 ターン前後でこの境界を簡単に踏みます。具体例（キャッシュヒット率 70%、出力 2,000 トークン）で比較すると次の通りです。

| 入力トークン数 | 適用単価帯 | 1 ターンあたりの実コスト | 変化率 |
| :--- | :--- | :---: | :---: |
| `270,000` | 通常（`$8 / $40`） | `$0.804` | 基準 |
| `275,000`（+5K のみ） | 超過全体 2 倍（`$16 / $80`） | `$1.636` | **+103.5%** |

わずか 5,000 トークン増えただけで 1 ターンの単価が 2 倍以上に跳ね上がります。Codex CLI を使う場合は **240K トークン付近で明示的に `/compact` を挟む** か、長時間の反復タスクでは固定枠のサブスクリプションと使い分ける設計が不可欠です。

## 2. Claude Opus / Sonnet 5.6 のプロンプトキャッシュ損益分岐点は 21.74%

Claude 5.6 系のプロンプトキャッシュは、書き込みが通常入力の `1.25x`、キャッシュ読み出しが `0.10x` に設定されています。キャッシュヒット率を `h` と置くと、通常入力（`1.00x`）とコストが一致する損益分岐点は次の方程式で求まります。

```text
1.25 * (1 - h) + 0.10 * h = 1.00
1.25 - 1.15 * h = 1.00
h = 0.25 / 1.15 = 5 / 23 ≈ 21.74%
```

つまり、システムプロンプトやリポジトリ文脈が頻繁に書き換わるワークフローや、標準 TTL（5 分）をまたいでリクエスト間隔が空く使い方では、ヒット率が `21.74%` を下回り、キャッシュを有効化した方がかえって割高になります。

## 3. Codex CLI で `HTTP 429` や `Reconnecting` が出たときの 10 秒切り分け

ChatGPT Plus や Pro の有効なサブスクリプションがあるにもかかわらず Codex CLI で `429 insufficient_quota` が返るケースの多くは、**シェルに残った環境変数 `OPENAI_API_KEY` が OAuth ログインセッションより優先されていること** が原因です。残高ゼロの古い API キーが読み込まれると、サブスクリプション枠ではなく API 従量課金側へルーティングされて即座に 429 になります。

まず次のコマンドで環境変数と認証状態をリセットして確認します。

```bash
env | grep -E "OPENAI_API_KEY|OPENAI_BASE_URL"
unset OPENAI_API_KEY
codex logout && codex login
```

あわせて確認しておきたい運用上の違いは次の 2 点です。

1. **5 時間ローリング枠の共有**：Chat・Work・Codex が同一の 5 時間ウィンドウを共有するため、通常プランで連続リファクタリングを行うと短時間で上限に達しやすい。
2. **Pro 上位枠との比較**：1 日 100 ターン以上 Codex を回す開発用途では、従量 API で 272K 崖を踏み続けるより、固定枠の ChatGPT Pro 10X / Pro 20X（24 時間持続モード対応）に切り替えた方が月次の総コストが読みやすくなります。

## 4. MIT オープンソース MCP サーバーでコストとエラーをローカル検証する

上記の 17 モデル料金試算・272K 崖シミュレーション・キャッシュ損益計算・主要 AI エラーコード診断をエディタ内から直接呼び出せる、認証不要・依存ゼロの MIT オープンソース MCP サーバーを公開しています。

- GitHub リポジトリ（MIT）：[suzhe-ai/ai-pricing-mcp](https://github.com/suzhe-ai/ai-pricing-mcp)
- ブラウザ試算ツール：[AI Cost Calculator](https://suzhe.ai/en/ai-cost-calculator?utm_source=zenn&utm_medium=article&utm_campaign=w7_ja_dev)

Claude Code や Cursor などの MCP クライアントからは、次の Streamable HTTP 設定を追加するだけで API キーなしで利用できます。

```json
{
  "mcpServers": {
    "suzhe-ai-pricing": {
      "type": "http",
      "url": "https://suzhe.ai/mcp"
    }
  }
}
```

## 5. 日本の開発者向け：プラン比較と決済エラー時の参考資料

日本のデビットカードや JCB カードで OpenAI / Stripe の決済が弾かれ、ChatGPT Plus や Pro 10X / Pro 20X へのアップグレードで詰まっている場合は、既存アカウントのチャット履歴や Projects を保持したまま継続利用するための手順をまとめた日本語ガイドとプラン一覧も参照できます。

- 日本語決済・無クレジットカード対処ガイド：[suzhe.ai/ja/no-credit-card-ai](https://suzhe.ai/ja/no-credit-card-ai?utm_source=zenn&utm_medium=article&utm_campaign=w7_ja_dev)
- ChatGPT Plus / Pro プラン比較（既存アカウント直適用・パスワード不要）：[suzhe.ai/gpt](https://suzhe.ai/gpt?utm_source=zenn&utm_medium=article&utm_campaign=w7_ja_dev)
