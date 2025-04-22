# TODO
- AWS Lambdaで利用可能なランタイムの比較（python使うありき）
- pythonをLambdaで使うときのポイント
  - [Python Lambda 関数のベストプラクティスに従ってください。](https://docs.aws.amazon.com/ja_jp/lambda/latest/dg/python-handler.html#python-handler-best-practices)
  - 読み込むライブラリは最小限
  - レイヤーの活用方法
  - Powertools
  - Well-Architected 系
    - retry/exponential-backoff
    - ruff 
    - pip-audit
    - pip freeze > requests.txt
    - pydantic
    - client　エラー処理 [python](https://docs.aws.amazon.com/ja_jp/amazondynamodb/latest/developerguide/programming-with-python.html#programming-with-python-error-handling)
- pythonのポイント
  - docstring
  - logging [logging](https://qiita.com/smats-rd/items/c5f4345aca3a452041c7)
  - pyTest
  - venv [venv](https://qiita.com/kenichixgt/items/2d77e028e375b5fbf8d4)

# AWS Lambdaで利用可能なランタイムの比較（python使うありき）
| ランタイム  | 最新バージョン | 静的・動的型付け | コールドスタート | 実行速度 | 非同期・並列処理 | パッケージ管理 | Layer利便性 | デプロイ容易性 | テスト容易性 | サポート期間 |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| python  | 3.13  | 動的  | 〇（インタプリタ）  | △（数値・並列処理弱い）  | ×（同期処理多い）  | 〇（pip）  | 〇（軽量かつ依存が少ない）  | 〇（zip対応）  | 〇（pytestなど充実） | 〇（2029 年 6 月 30 日）  |
| Node.js  | 22.x  | 動的（保守はやや不安）  | 〇（イベントループで起動早い）  | △（イベント駆動に強いがCPU処理は苦手）  | 〇（非道きI/OやPromiseが標準）  | 〇（npm）  | 〇（小さい依存も分けやすい）  | 〇（npmスクリプトで対応）  | 〇（Jestなど）  | △（2027 年 4 月 30 日）  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
