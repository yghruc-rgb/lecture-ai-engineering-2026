# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
・aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
・aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning S3 developer guide overview'})
- 気づき・疑問：設定ファイルに数行追加するだけで、外部のツールを利用できることが分かった。また、1つの質問に対してツールが複数回呼び出されることも確認できた。ツールの数を増やした場合に、AIが適切なツールを選択できるのか気になった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：mcp_server.pyに1行追加し、講義の概要を取得するツールを公開した。
- 結果：ツールの数が7個から8個に増え、追加したツールを使って第2回の講義概要を取得することができた。また、22項目のテストがすべて通過した。
- 気づき・疑問：エージェント側のコードを変更せず、MCPサーバー側に1行追加するだけで新しいツールを利用できることが分かった。ツールを追加する際のコード修正が少なくて済むことが、MCPのメリットであると感じた。
