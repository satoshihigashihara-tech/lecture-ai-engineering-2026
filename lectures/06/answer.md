# 第6回 解答

## 演習

- `--list-tools` で見えたツール名と、第3回（`--mcp` なし）との違い：
- `--mcp --trace` で見えたツール呼び出し（ツール名と引数）と、`requests` の回数：
- MCP サーバーに公開したツールと、その説明文：
- fetch サーバーを足したときのツール呼び出し（ツール名と引数）：

## 宿題

- 取り組んだレベル：発展
- やったこと：普段使っている Codex を対象に、2026年11月30日（日本時間）に OpenAI の公式資料で MCP サーバーの設定方法を調べた。第6回の教材の `app/mcp_servers.json` と、その設定を読み込む `app/mcp_agent.py` を照合し、設定場所、コマンド起動、URL 接続、設定が有効になる範囲を比較した。資料調査と回答の整理には Codex の支援を使用した。
- 結果：教材も Codex も、ローカルのサーバーを起動する場合は `command` と `args`、起動済みの Streamable HTTP サーバーへ接続する場合は `url` を指定する。違いはファイル形式、サーバー名の書き方、設定を読み込む範囲にあった。

  | 比較項目 | 第6回の教材 | Codex |
  | --- | --- | --- |
  | 設定を書く場所 | リポジトリ内の `app/mcp_servers.json`。JSON の `mcpServers` の下にサーバー名を書く。 | ユーザー設定の `~/.codex/config.toml`、またはプロジェクトの `.codex/config.toml`。TOML の `[mcp_servers.<サーバー名>]` に書く。 |
  | コマンドで起動（stdio） | 既定の `glossary` は `command: "uv"` と `args: ["run", "python", "-m", "app.mcp_server"]` で用語集サーバーを起動する。 | `[mcp_servers.glossary]` の下に、同じ実行ファイルを `command`、同じ引数配列を `args` として書ける。起動時の作業ディレクトリは `cwd` で指定できる。 |
  | URL で接続（Streamable HTTP） | `mcpServers` の中で対象サーバーに `url` を指定する。教材の既定ファイルには URL の記述はないが、読み込みコードは `url` を受け付ける。 | `[mcp_servers.<サーバー名>]` に `url` を指定する。必要に応じてトークンを参照する環境変数名を `bearer_token_env_var` に指定できる。 |
  | 有効になる範囲 | このファイルを読み込む教材のエージェントに適用される。 | ユーザー設定は複数のプロジェクトで使う既定設定となる。プロジェクト設定はその範囲で適用され、信頼済みのプロジェクトでのみ読み込まれる。 |

  教材の用語集サーバーを Codex の書式に置き換えた例。実行環境で `uv` が使え、`app.mcp_server` を読み込めるように、`cwd` には教材リポジトリのルートを指定する。

  ```toml
  [mcp_servers.glossary]
  command = "uv"
  args = ["run", "python", "-m", "app.mcp_server"]
  cwd = 'C:/path/to/lecture-ai-engineering-2026'
  ```

  URL 接続の書式例（URL は説明用）。

  ```toml
  [mcp_servers.remote_example]
  url = "https://mcp.example.com/mcp"
  ```

- 気づき・疑問：教材の既定設定にはコマンド起動しか書かれていなかったため、設定ファイルだけを見て URL 接続の可否を判断せず、読み込みコードまで確認した。実行コマンドは両方で再利用できるが、別のプロジェクトから起動すると `app.mcp_server` が見つからない場合がある。講座専用の設定として使うなら、適用範囲をプロジェクトに絞り、起動ディレクトリも確認したい。今回は公式資料と教材コードで設定の対応を確認した。Codex への登録や接続試験は未実施。

  公式資料（2026年11月30日参照）

  - [OpenAI「Model Context Protocol」](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)
  - [OpenAI「Config basics」](https://learn.chatgpt.com/docs/config-file/config-basic)

  比較した教材

  - [app/mcp_servers.json](https://github.com/matsuolab/lecture-ai-engineering-2026/blob/main/app/mcp_servers.json)
  - [app/mcp_agent.py](https://github.com/matsuolab/lecture-ai-engineering-2026/blob/main/app/mcp_agent.py)
