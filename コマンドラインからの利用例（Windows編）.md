# コマンドラインからの利用例（Windows編）
## 事前準備
* ユーザー環境変数またはシステム環境変数のPathにshtsumeのインストールディレクトリを追加する。  
* コマンドプロンプトを立ち上げ、chcp 65001と入力する。
* shtsume -h  または shtsume --help と入力する。
  
<img width="733" alt="commandline1" src="https://github.com/hkijin/drafts/assets/99144736/3bcb2af1-ebe7-4cb1-b842-fb9f22b7c0f5">

　上記の様な画面になれば準備完了です。  

 ## 詰将棋の入力および解図  
* サンプルとして、下記の詰将棋を使用します。

<img width="320" alt="tsmesample" src="https://github.com/hkijin/drafts/assets/99144736/40a842aa-37db-4819-8e8b-dd5e7c7a63a9">

* ここでは解図後、詰め手順の確認を行うため -d オプションをつけてみます。
* shtsume -d (詰将棋のsfen文字列）と入力する。ここでは　shtsume -d "4k4/9/PPPPPPPPP/9/9/9/9/9/9 b B4L2rb4g4s4n9p 1"

  
<img width="733" alt="commandline2" src="https://github.com/hkijin/drafts/assets/99144736/ac0dc1b5-b60a-4201-8bcc-edca39898703">

* リターンすると解図が完了し、以下の出力画面となります。

<img width="728" alt="commandline3" src="https://github.com/hkijin/drafts/assets/99144736/71456ecb-213e-42b3-bbc0-a2e07a0fd1d8">  

* dオプションを指定した場合、以降詰手順確認モードに移行します。


<img width="726" alt="commandline4" src="https://github.com/hkijin/drafts/assets/99144736/590b1a65-2385-405e-aab3-c005ecb9b760">

* 詰手順確認モードでは詰め手順中の各局面図および候補手が表示されます。詰め方手番ではpn値が0の着手のみが詰み着手です。左の数字が着手IDで指したい着手IDを入力することにより、局面を進めることができます。ここでは '0'と入力し、▲５二香打と進めてみましょう。

<img width="727" alt="commandline5" src="https://github.com/hkijin/drafts/assets/99144736/0c18d8f4-df8b-4133-b938-2c27baa3ebba">

* 玉方手番の局面では原則全ての候補手が詰みとなります。ここでは出力詰め手順で選択されなかった２番目の候補手をえらんでみましょう。

<img width="728" alt="commandline6" src="https://github.com/hkijin/drafts/assets/99144736/5b8b7805-6a56-4849-a33c-3397826651ad">

* このように出力詰手順中に現れない変化手順を確認することができます。また着手IDの代わりにに'b'と入力すれば１手前の局面に戻ることができます。終了する場合は'q'と入力します。
