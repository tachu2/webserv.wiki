### server context\
1つの仮想サーバーの設定を行う。\
IP ベース (IP アドレスに基づく) 仮想サーバーと名前ベース (「ホスト」リクエスト ヘッダー フィールドに基づく) 仮想サーバーの間には明確な区別はありません。代わりに、listenディレクティブはサーバーへの接続を受け入れる必要があるすべてのアドレスとポートを記述し、server_nameディレクティブはすべてのサーバー名をリストします。\
どのサーバーがリクエストを処理するかは以下を参照。\
https://nginx.org/en/docs/http/request_processing.html\
全く同じserverコンテキストを書くと、\
`nginx: [warn] conflicting server name "" on 0.0.0.0:8080, ignored`
というエラーを吐く。\

### types context\
デフォルトで実装\
随時追加\


## directive
### error_log
・概要\
エラー出力先の指定と、エラーレベルの指定。\
エラーレベルは、debug, info, notice, warn, error, crit, alert, or emergがあり、error以上から修正の必要が出てくる。\
debugはかなり細かいところまでログに出力している（各システムコールの使用だけでなく、各フェーズの報告など）ので、やるとしても完全実装でなく、デバッグに有用なところだけやるとかでもよさそう。\

・ログの書式\
「年/月/日 時/分/秒 [エラーレベル] プロセスID#スレッドID: *リクエストID message(: コネクションID)」\
プロセスID：nginxのプロセスID　今回は1プロセスだからいらないかも？\
スレッドID：nginxのプロセスがスレッドを使っていたら表示される。今回はいらない？\
リクエストID：リクエストに対する一意のID。これにより特定のリクエストに関するログを追跡できる。\
コネクションID：クローズされたHTTPコネクションの一意のID。\
ex)
`2023/12/19 17:24:15 [debug] 26536#26536: *4 close http connection: 3
2023/12/19 17:24:15 [info] 26536#26536: *4 client 127.0.0.1 closed keepalive connection`

`Syntax:	error_log file [level];
Default:	error_log logs/error.log error;
Context:	main, http, server, location`

### worker_rlimit_nofile
* 概要
サーバープロセスが作れるファイルディスクリプタの最大数の制限を変えることができる。

`Syntax: worker_rlimit_nofile number;
Default: none
Context: main`

### worker_connections
* 概要\
同時接続数の最大数を設定する。\
これはクライアントコネクション以外のすべてのコネクションも含んでいる。\
また、worker_rlimit_nofileで設定された上限は超えられない。\

`Syntax: worker_connections number;
Default: worker_connections 512;
Context: main`


### worker_shutdown_timeout
* 概要\
（本当はワーカープロセスを）サーバーをシャットダウンするタイムアウト時間を設定する。\
これを設定しないにしても、タイムアウト時間は設定してもいいかも？\
`Syntax: worker_shutdown_timeout time;
Default: none
Context: main`

### alias
* 概要\
locationで指定されたpathを置換する.\
ex)\
`location /i/ {
  alias /data/w3/images/;
}`\
requestが/i/top.gitだった場合、/data/w3/images/にあるtop.gifファイルが送信される。\

`Syntax: alias path;
Default: none
Context: location`

### server_name
* 概要\
特定のサーバーブロック（server ブロック）に対するホスト名の指定に使用されます。これにより、同じNginxサーバー上で異なるドメイン名やホスト名に対する異なる設定を行うことができます。\
ホストネームとは、ネットワーク上のデバイスやサービスを一意に識別するための人が理解できる名前です。通常、ホスト名はドメイン名（例: www.example.com）や単一のワード（例: my-computer）などが使用されます。ホスト名は、IPアドレスと関連付けられ、DNS（Domain Name System）を使用して解決されます。\
例えば、ウェブサイトへのアクセス時には、ブラウザがホスト名をDNSサーバーに問い合わせて対応するIPアドレスを取得し、そのIPアドレスを用いて通信が行われます。\
/etc/hosts ファイルでDNS解決する。\

異なるブロックで同じserver_nameを指定することはできる。その場合、listenディレクティブで指定されたポートを見て適切なserverブロックが選択される。
portも同じ場合、locationディレクティブを見て、そのURIで適切なserverブロックが選択される。\

1つのサーバーブロックに対して複数回設定した場合の挙動は不明。しかし、一度に複数のホスト名を設定することはできる。その場合、1つ目がプライマリーサーバーネームになる。\

`Syntax: server name ...;
Default: server_name "";
Context: server`

### listen
サーバーがリクエストを受け取るための、IPのアドレスやポートをセットする。どっちかだけを設定することもでき、その場合はデフォルト値が適応される。アドレスはホスト名を指定することもできます。

重複可能

*client_body_buffer_size*

Syntax: client_body_buffer_size size;
Default: client_body_buffer_size 8k | 16k;
Context: http

**client_max_body_size**
クライアントが送るrequest bodyの最大サイズを設定する。
これを超えたら、413 errorを返す。
ブラウザーではこのエラーは正しく表示されません。
0に設定するとこれによるチェックは無効になります。
もちろんマイナス値はエラーではじきます。

Syntax: client_max_body_size size;
Default: client_max_body_size 1m;
Context: http

**error_page **

指定されたエラーに対して表示されるURIを定義する。
ex)
`error_page 404 /404.html
error_page 500 502 503 504 /50x.html`
これにより、クライアントのリクエストメソッドがGETメソッドに変更されて、指定されたURLに内部リダイレクトさせる。
現在のコンテキストにerror_pageディレクティブがあれば、その設定が優先される。現在のコンテキストにerror_pageディレクティブが定義されていない場合に限り、上位コンテキストで定義されものを引き継ぐ。

Syntax: errror_page code ...[=[response]]
Default: none
Context: http, server, location

**root**
Syntax: path
Default: html
Context: http, server, location