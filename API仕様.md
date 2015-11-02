* **ローカル環境でAPIを実行する前の準備**
  1. apachを起動する
  2. tomcatを起動する
  3. apisプロジェクトの「build.xml」を右クリックし、「実行」→「Antビルド」をクリックする

  ~~1. mongoDBを起動する~~

  ~~2. citytoriのプロジェクトフォルダでcmdを起動~~

  ~~3. cmd上で「set JAVA_HOME=c:\pbl\java\jdk1.7.0_67\jre」を実行~~

  ~~4. cmd上で「c:\pbl\apache-maven-3.3.3\bin\mvn package」を実行~~

  ~~5. cmd上で「c:\pbl\glassfish4\bin\asadmin start-domain」を実行~~

  ~~6. cmd上で「c:\pbl\apache-maven-3.3.3\bin\mvn glassfish:deploy」を実行(2回目以降はdeploy⇒redeploy)~~

  ~~7. 各APIを利用可能になる~~


* **mongoDBの初期化方法**
  1. mongoDBを起動


  ~~2. citytoriプロジェクト内の「src/main/java」→「moe.lisp.jaxrswebapp.controller」→「DBInitializer.java」を開く~~

  2. apisプロジェクト内の「src」→「jp.kobe_u.cspiral.controller」→「DBInitializer.java」を開く
  3. 「controller.initializeAll();」のみコメントアウトを外れていることを確認する。
  4. 「DBInitializer.java」を実行する。


* **各種API**
* `POST /api/sessions`
  - 概要: セッションを作成
  - リクエスト:
    - `name`: ユーザ名
  - レスポンス: Object
    - `userId`: セッションとして使用するユーザID

* `POST /api/rooms/answers`
  - 概要: ルームに対して回答を送信する
  - リクエスト:
    - `locationName`: 地名
    - `phonetic`: 地名の読み (ひらがな)
    - `userId`: ユーザID
  - レスポンス:
    - `nextStartWith`: 次に応えるべき単語の頭の文字 (お題)
    - `result`: 回答結果
    - `locationName`:回答した地名
    - `phonetic`:回答した地名の読み(ひらがな)

* `GET /api/rooms/initialValue`
  - 概要: ゲーム開始時の各種初期値を取得
　- リクエスト:
    - `userId`: ユーザID
　- レスポンス
    - `latLon`: ゲームエリアの中心経緯度
    - `theme`: 最初のお題
    - `wordNum`:目標回答数
