# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3 レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'}), glossary_search_glossary({'query': 'MCP'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'}), aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets overview docs.aws.amazon.com'})
- 気づき・疑問：
今回の演習で付け加えた内容は正常に機能した。モデル応答は必ず複数回である。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：mcp_server.pyにget_lecture_summaryを追加し、"第2回では何を学びますか？ "と質問して追加された機能が実行されることを確認。
- 結果：
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
第2回では**「ファインチューニングとLoRA」**を学びます。(中略)
[usage] 入力 5,944 tokens / 出力 306 tokens / モデル応答 2 回
- 気づき・疑問：
モデルはMCPサーバーにおいたツールをしっかりと利用していた。
入力トークンは5,944 tokensで参考にした資料の分だけ大きくなっていたと思われる。
