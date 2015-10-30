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