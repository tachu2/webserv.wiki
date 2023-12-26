## Context
### server context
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
### access_log
* 概要\
リクエストログを出力する。
処理が終了するlocation contextで書き込まれる。例えば、リダイレクトで処理される場所が変わった場合、元の場所でなく、移動先でログが書き込まれる。
```
設定
server {
        listen  80;
        server_name  example.com;
        root /home/hagewahi/test_nginx;
        location / {
                index  index.html;
        }
        location /hello {
                index hello.htm;
        }
        location /java {
                return 301 /hello;
        }
}

http://example.com:80/**java/**にアクセス

127.0.0.1 - - [26/Dec/2023:19:56:40 +0900] "GET **/hello/** HTTP/1.1" 200 274 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36"
```

### alias
* 概要\
locationで指定されたpathを置換する。\

ex)\
```
server {
   root /home/ayase-mstk/nginx;

   location /image {
      alias /home/ayase-mstk/data/;
      index hello.html;
   }
} // /home/ayase-mstk/data/hello.html を開こうとする。

server {
   root /home/ayase-mstk/nginx;

   location /image {
      root /home/ayase-mstk/data/;
      index hello.html;
   }
} // /home/ayase-mstk/data/image/hello.html を開こうとする。
```

```
Syntax: alias path;
Default: none
Context: location
```

### auto_index
* 概要\
indexディレクティブがインデックスファイルを表示できない場合、rootにあるディレクトリのリストを表示する。\
スラッシュ文字 (' /') で終わるリクエストを処理し、ディレクトリのリストを作成します。\
![image](https://github.com/YungTatyu/webserv/assets/76233513/1c0d309f-45b7-454b-9760-f0a42c9a87f8)

```
Syntax: autoindex on \| off;
Default: autoindex off;
Context: http, server, location
Module: ngx_http_autoindex_module
```

### client_body_buffer_size
クライアントリクエストボディを読み取るためのバッファサイズを設定します。\
リクエストボディがバッファよりも大きい場合、ボディ全体またはその一部のみが 一次ファイルに書き込まれます。\
デフォルトのバッファ サイズは2メモリ ページに等しくなります。32bitだと8kで64bitだと16kです。\

```
Syntax: client_body_buffer_size size;
Default: client_body_buffer_size 8k | 16k;
Context: http
```

### client_body_temp_path
クライアントのリクエスト本文を保持する一時ファイルを保存するディレクトリを定義します。

```
Syntax: client_body_temp_path path [level1 [level2 [level3]]];
Default: client_body_temp_path client_body_temp;
Context: http
```

### client_header_buffer_size

### client_max_body_size
クライアントが送るrequest bodyの最大サイズを設定する。
これを超えたら、413 Payload Too Large を返す。\
ブラウザーではこのエラーは正しく表示されません。\
0に設定するとこれによるチェックは無効になります。\
もちろんマイナス値はエラーではじきます。\

```
Syntax: client_max_body_size size;
Default: client_max_body_size 1m;
Context: http
```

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
```2023/12/19 17:24:15 [debug] 26536#26536: *4 close http connection: 3
2023/12/19 17:24:15 [info] 26536#26536: *4 client 127.0.0.1 closed keepalive connection```\

```
Syntax:	error_log file [level];
Default:	error_log logs/error.log error;
Context:	main, http, server, location
```

### error_page

サーバー内で発生したHTTPエラーステータスコードに対して表示されるエラーページやリダイレクト先を指定する。そのため、主にserverブロック内に配置されることが多い。\
通常サーバー内でのエラー（500系のエラーに）対するエラーページを指定するのに使用される。\
ex)\
```error_page 500 502 503 504 /50x.html```
これにより、クライアントのリクエストメソッドがGETメソッドに変更されて、指定されたURLに内部リダイレクトさせる。\
現在のコンテキストにerror_pageディレクティブがあれば、その設定が優先される。現在のコンテキストにerror_pageディレクティブが定義されていない場合に限り、上位コンテキストで定義されものを引き継ぐ。\

```
Syntax: errror_page code ...[=[response]]
Default: none
Context: http, server, location
```

### index
* 概要\

```
Syntax: index file ...;
Default: index index.html;
Content: http, server, location
Module: ngx_http_index_module
```

### keepalive_timeout
* 概要\
クライアントとのTCPコネクションをどれだけの期間保持するか（タイムアウトまでの期間）設定する。\
これにより、同じクライアントからの後続のリクエストに対して既存のコネクションを使用するため、オーバーヘッドが減ります。\
これを設定すると、0を設定するときにkeepaliveが無効となる場合が発生するのでそれでもいいか確認したいです。\

```
Syntax: keepalive_timeout timeout [header_timeout];
Default: keepalive_timeout 60s;
Context: http
```

### listen
サーバーがリクエストを受け取るための、IPのアドレスやポートをセットする。どっちかだけを設定することもでき、その場合はデフォルト値が適応される。アドレスはホスト名を指定することもできます。\
アドレスはIPv4/IPv6どちらも可
重複可能だが、同じポート番号を指定した場合はemergエラー
```
Syntax: listen address[:port] [default_server]
        listen port [default_server]
Default: listen *:80
Context: server```

### return
* 概要\
特定の条件に基づいて直ちにリクエストを終了し、クライアントに指定されたステータスコードとメッセージを返します。\
リクエストを処理する場所であるlocationに直接書かれることが多いので、locationコンテキスト内だけでよいと思う。\

```
Syntax:	return code [text]; 404などURLの必要ないコード
　　　　 return code URL; 300台などリダイレクト先の必要なもの
　　　　 return URL; リダイレクト先
Default:	—
Context:	location
```

### root
* 概要\
リクエストのルートディレクトリを設定します。
locationコンテキストでファイルへのパスを指定するときは、rootディレクティブの値にURIを追加するだけで構築されます。また、URIを変更する必要がある場合は、aliasディレクティブを使用する必要があります。\

```
Syntax: path
Default: html
Context: http, server, location
```

### send_timeout
クライアントへの応答送信のタイムアウトを設定します。
タイムアウトは、連続する2つの書き込み操作の間にのみ設定されます。この時間内にクライアントが何も受信しない場合、接続は閉じます。

```
Syntax: send_timeout time;
Default: send_timeout 60s;
Context: http
```

### server_name
* 概要\
特定のサーバーブロック（server ブロック）に対するホスト名の指定に使用されます。これにより、同じNginxサーバー上で異なるドメイン名やホスト名に対する異なる設定を行うことができます。\
ホストネームとは、ネットワーク上のデバイスやサービスを一意に識別するための人が理解できる名前です。通常、ホスト名はドメイン名（例: www.example.com）や単一のワード（例: my-computer）などが使用されます。ホスト名は、IPアドレスと関連付けられ、DNS（Domain Name System）を使用して解決されます。\
例えば、ウェブサイトへのアクセス時には、ブラウザがホスト名をDNSサーバーに問い合わせて対応するIPアドレスを取得し、そのIPアドレスを用いて通信が行われます。\
/etc/hosts ファイルでDNS解決する。\

異なるブロックで同じserver_nameを指定することはできる。その場合、listenディレクティブで指定されたポートを見て適切なserverブロックが選択される。
portも同じ場合、locationディレクティブを見て、そのURIで適切なserverブロックが選択される。\

1つのサーバーブロックに対して複数回設定した場合の挙動は不明。しかし、一度に複数のホスト名を設定することはできる。その場合、1つ目がプライマリーサーバーネームになる。\

```
Syntax: server name ...;
Default: server_name "";
Context: server
```

### try_files
これ実装するか？たぶん環境変数必要になるからやらない？

### worker_connections
* 概要\
同時接続数の最大数を設定する。\
これはクライアントコネクション以外のすべてのコネクションも含んでいる。\

```
Syntax: worker_connections number;
Default: worker_connections 512;
Context: main
```


### worker_shutdown_timeout
* 概要\
（本当はワーカープロセスを）サーバーをシャットダウンするタイムアウト時間を設定する。\
これを設定しないにしても、タイムアウト時間は設定してもいいかも？\
```
Syntax: worker_shutdown_timeout time;
Default: none
Context: main
```

* error_pageとreturn の違い\
error_pageディレクティブはサーバー何でのエラーへの対処を提供し、returnディレクティブはリクエスト全体の制御を直ちに変更します。
* HTTPステータスコード
https://developer.mozilla.org/ja/docs/Web/HTTP/Status