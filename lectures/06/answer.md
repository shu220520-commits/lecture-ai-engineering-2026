# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：[glossary_search_glossary]
- STEP 2 の [tool call]： glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]： fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]： aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：非常に簡単にMCPサーバーの導入、外部のMCPサーバーの導入を行うことができた。目的のtoolがcallされるために、正しい型を覚えておく必要があると気が付いた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：toolとしてget_lecture_summaryを追加してその挙動について、書き足したツールが呼び出されること、テストがすべて通ることを確認した。
- 結果：[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA
　追加したツールが呼び出された。
21 passed in 4.65s
すべてのテストを通過することができた。
- 気づき・疑問：ただしい方法で行うと容易にtoolを追加することができた。toolを正しく呼び出すためには正しい質問が必要であるので、十分な要件を満たすことで自動的に必要なtoolが呼び出されるということは、システムを設計するうえで使える設計であると思った。
