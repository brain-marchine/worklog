# セキュリティモデル（ユーザー向け）

この文書は [`docs/DESIGN.md`](docs/DESIGN.md) §12 を worklog
利用者向けに要約したものです。ツールが読み取るもの・書き込むもの・**決して行わないこと**、および**保証しないこと**を説明します。

<!-- DESIGN §12 -->

## worklog が読み取り・書き込むもの

<!-- DESIGN §1.2, §12.1 -->

worklog は **ローカルのユーザー管理ソースのみ** を読み取ります：シェル履歴、git
リポジトリ、任意のエージェントセッションログ。書き込むのは次のみです：

- 指定したパス（または設定した出力ディレクトリ）へのレポートファイル
- `worklog init` 実行時の worklog 設定ファイル

v1 では **キャッシュ・ログファイル・隠し状態は保持しません**。

### worklog が決して行わない 4 つのこと

これらは製品不変条件です：

1. **worklog never sends data anywhere except the loopback LLM endpoint you configure**
2. **worklog never modifies the files it reads**
3. **worklog never writes outside the output path you specify, its config file, and nothing else**
4. **worklog never phones home — no telemetry, no update checks, no crash reporting**

<!-- DESIGN §12.3 -->

## 信頼境界（ASCII）

```
┌─────────────────────────────────────────────────────────────┐
│                     あなたのマシン（信頼）                    │
│  ┌──────────────┐   読み取り専用  ┌──────────────────────┐ │
│  │ ソースファイル │ ─────────────► │ worklog（本ツール）   │ │
│  │ zsh/git/     │                │ 解析・マスク・       │ │
│  │ エージェント │                │ レンダリング         │ │
│  └──────────────┘                └──────────┬───────────┘ │
│                                             │ 書き込み    │
│                                             ▼             │
│                                  ┌──────────────────────┐ │
│                                  │ レポート (0600)      │ │
│                                  └──────────────────────┘ │
│                                             │             │
│                         ループバックのみ      │ 任意        │
│                                             ▼             │
│                                  ┌──────────────────────┐ │
│                                  │ ローカル LLM エンドポイント│
│                                  │ (127.0.0.1 / ::1)    │ │
│                                  └──────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
        ▲
        │ レポート共有はあなたの判断
        ▼
   同僚 / チャット / メール  （worklog の管理外）
```

<!-- DESIGN §12.1 table -->

| 境界 | 越境 | 対策 |
|------|------|------|
| ソース → パーサ | 信頼できないバイト入力 | 読み取り専用、上限、サニタイズ、マスク |
| git サブプロセス | リポジトリ内容出力 | 読み取り専用 git 引数、シェル不使用、タイムアウト |
| プロセス → LLM | マスク済み JSON 出力 | ループバック専用ダイヤラ、プロキシなし、リダイレクト拒否 |
| プロセス → 出力 | レポート出力 | 明示パス、シンボリックリンク非追従、0600 |
| 設定 → プロセス | ユーザー TOML 入力 | 検証、v1 に exec フィールドなし |
| 端末表示 | レンダリング出力 | 制御文字除去 |

## 脅威と緩和（要約）

<!-- DESIGN §12.2 -->

| 脅威 | worklog の対応 | 実装・テスト参照 |
|------|----------------|------------------|
| 公衆インternet へのデータ流出 | I1 ループバック専用；テレメトリなし | [`docs/issues/30-network-invariant-enforcement.md`](docs/issues/30-network-invariant-enforcement.md)、[`docs/issues/23-llm-client.md`](docs/issues/23-llm-client.md)、[`docs/issues/02-ci-workflow.md`](docs/issues/02-ci-workflow.md) |
| 共有レポートへの秘密漏洩 | I4 デフォルトマスク；0600 出力 | [`docs/issues/16-redaction-engine.md`](docs/issues/16-redaction-engine.md) 他 |
| ソース破損 | I2 読み取り専用 | issues 09–15 |
| 端末エスケープ注入 | C0/C1 制御文字除去 | [`docs/issues/06-sanitize-package.md`](docs/issues/06-sanitize-package.md) |
| セッションタイトル経由のプロンプト注入 | データマーカー；ツールなし；出力サニタイズ | [`docs/issues/24-llm-narrative.md`](docs/issues/24-llm-narrative.md) |
| 不安全な書き込み | パス正規化、上書き禁止デフォルト | [`docs/issues/22-output-writer.md`](docs/issues/22-output-writer.md) |
| 巨大入力 DoS | 行/ファイル上限、タイムアウト | issues 08–15 |
| LLM DNS ハイジャック | ダイヤル時に全 IP がループバックか検証 | [`docs/issues/23-llm-client.md`](docs/issues/23-llm-client.md) |

## 保証しないこと

<!-- DESIGN §12.3 -->

- **マスクはベストエフォートのパターンマッチです。** 組み込みルールにない形式は漏れる可能性があります。
- **ローカル LLM プロセスは worklog の信頼境界外です。** 送信データはそのプロセスから見えます。
- **共有レポートの責任はあなたにあります。**
- **侵害されたローカルマシンからは worklog 単体では守れません。**

## LLM データフロー

<!-- DESIGN §11.2 -->

LLM ナラティブ有効時（`llm.enabled = true`）、worklog は **マスク済みレポートデータのみ** をループバックエンドポイントへ送ります：

- **システムプロンプト:** `<data>...</data>` をデータとして扱う指示（プロンプト注入対策）。
- **ユーザーメッセージ:** マスク済みレポートのコンパクト JSON（プロジェクト名、コミット件名、セッションタイトル/件数、コマンドグループ）。`max_input_chars` で切り詰め、優先度は commits → sessions → commands。切り詰め箇所は `"truncated": true`。
- **応答処理:** モデル出力をサニタイズしナラティブ節のみに挿入。表と事実は決定論的のまま。

**`include_prompts = true`** はセッションタイトルに使う内容（最初のユーザープロンプト、マスク済み）を広げます。追加暴露を受け入れる場合のみ有効にしてください。

## 関連文書

- [`docs/DESIGN.md`](docs/DESIGN.md)
- [`docs/decisions/ADR-002-network-boundary.md`](docs/decisions/ADR-002-network-boundary.md)
- [`docs/decisions/ADR-003-read-only-sources-and-stateless-runs.md`](docs/decisions/ADR-003-read-only-sources-and-stateless-runs.md)
- [`docs/decisions/ADR-004-redaction-default-on.md`](docs/decisions/ADR-004-redaction-default-on.md)
- [`SECURITY.md`](../SECURITY.md)
