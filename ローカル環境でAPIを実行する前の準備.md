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
