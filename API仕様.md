* **ローカル環境でAPIを実行する前の準備**

  ~~1. mongoDBを起動する~~

  ~~2. citytoriのプロジェクトフォルダでcmdを起動~~

  ~~3. cmd上で「set JAVA_HOME=c:\pbl\java\jdk1.7.0_67\jre」を実行~~

  ~~4. cmd上で「c:\pbl\apache-maven-3.3.3\bin\mvn package」を実行~~

  ~~5. cmd上で「c:\pbl\glassfish4\bin\asadmin start-domain」を実行~~

  ~~6. cmd上で「c:\pbl\apache-maven-3.3.3\bin\mvn glassfish:deploy」を実行(2回目以降はdeploy⇒redeploy)~~

  ~~7. 各APIを利用可能になる~~

* **mongoDBの初期化方法**
  1. mongoDBを起動
  2. citytoriプロジェクト内の「src/main/java」→「moe.lisp.jaxrswebapp.controller」→「DBInitializer.java」を開く
  3. 「controller.initializeAll();」のみコメントアウトを外れていることを確認する。
  4. 「DBInitializer.java」を実行する。

* **InitTimeAtk API**
  - アドレス：`/jaxrs/rest/InitTimeAtk`
  - HTTPメソッド：POST
  - 入力JSON：
    `{ “userId” : “ユーザのID” }`
  - 出力JSON：
    `{ “latLon” : “35.000000,135.0000000” , “theme” : “あ” , “wordNum” : 30 }`
* **JudgeAnswer API**
  - アドレス：`/jaxrs/rest/JudgeAnswer`
  - HTTPメソッド：POST
  - 入力JSON：
    ` { “userId” : “ユーザのID” , “locationName” : “地名” , “phonetic” : “地名の読み” }`
  - 出力JSON：
    `{ “judgeFlag” : “OK or Finish or NG:Current or NG:New” }`
    - OK⇒しりとりできている
    - Finish⇒しりとり目標数に到達
    - NG:Current⇒しりとりする文字が間違っている
    - NG:New⇒既出単語