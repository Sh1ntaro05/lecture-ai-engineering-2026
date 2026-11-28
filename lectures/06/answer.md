# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：[glossary_search_glossary]
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']}), aws_aws___search_documentation({'search_phrase': 'Versioning S3 overview what is it', 'topics': ['general']})
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：Claude CodeのMCPサーバー設定を調べて演習と比べた
- 結果：Claude Codeではプロジェクトのルートにおく`.mcp.json`か，ホームフォルダにある`~/.claude.json`に書く．ターミナルで`claude mcp add`を実行して登録することもできる．一方演習では`app/mcp_servers.json`というファイル名で，置き場所も`app/`の中にあり，Claude codeは登録場所が固定されていることがわかった．
- 気づき・疑問：なぜこのような設計にする必要性があったのかを調べたいと思った．
