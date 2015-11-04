* **ローカルでのパス**

  `http://localhost:8080/citytori`

* `POST /api/sessions`
  - 概要: セッションを作成
  - リクエスト:
    - `name`: ユーザ名
  - レスポンス:
    - `userId`: セッションとして使用するユーザID

* `POST /api/rooms`
  - 概要: 新しいルームを作る
  - リクエスト:
    - `userId`: ユーザID
    - `name`: ルーム名
    - `gameMode`: ゲームモード
    - `wordNum`: 目標数
    - `limitTime`: 制限時間
  - レスポンス:
    - `id`: ルーム名

* `POST /api/rooms/{id}/answers`
  - 概要: ルームに対して回答を送信する
  - パラメータ:
    - `id`:ルームID
  - リクエスト:
    - `locationName`: 地名
    - `phonetic`: 地名の読み (ひらがな)
    - `userId`: ユーザID
  - レスポンス:
    - `nextStartWith`: 次に応えるべき単語の頭の文字 (お題)
    - `result`: 回答結果
    - `locationName`:回答した地名
    - `phonetic`:回答した地名の読み(ひらがな)

* `GET /api/rooms/{id}/initialValue`
  - 概要: ゲーム開始時の各種初期値を取得
  - パラメータ:
    - `id`: ルームID
  - レスポンス:
    - `latLon`: ゲームエリアの中心経緯度
    - `theme`: 最初のお題
    - `wordNum`:目標回答数
