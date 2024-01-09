## Context
confファイルが空の場合、存在するのはmainコンテキストだけです。
main context以外のコンテキストは"{}"で囲まれます。
以下context levelの高い順に説明します。（eventとhttpは同レベル）

### main context
1つしか存在しえない。

### event context
main contextに１つだけ存在します。これがないとparse error。
逆にこれさえあれば、parse errorは出ない。
しかし、http contextがないと、接続はできない。（本家nginxではmaster processとworker processはひとつずつ起動している。）

### http context
main contextに1つだけ存在します。
event contextとhttp contextがあるだけでも、どこにも接続できない。

### server context
http contextに複数存在可能。
1つでもこれがあれば、localhost:80/　に接続できて、デフォルトページが出力される。この時のためにもrootのデフォルトパスは要検討。<br>

それぞれのserver contextは1つの仮想サーバーの設定を行います。<br>
IP ベース (IP アドレスに基づく) 仮想サーバーと名前ベース (「ホスト」リクエスト ヘッダー フィールドに基づく) 仮想サーバーの間には明確な区別はありません。代わりに、listenディレクティブはサーバーへの接続を受け入れる必要があるすべてのアドレスとポートを記述し、server_nameディレクティブはすべてのサーバー名をリストします。<br>
どのサーバーがリクエストを処理するかは以下を参照。<br>
https://nginx.org/en/docs/http/request_processing.html<br>
全く同じserverコンテキストを書くと、<br>
`nginx: [warn] conflicting server name "" on 0.0.0.0:8080, ignored`
というエラーを吐く。<br>

### location
リクエストURIに応じて設定を行う。<br>
locationのネストも本プログラムでは扱わない。<br>

**URIマッチングの流れ**
マッチングは、"%XX" 形式でエンコードされたテキストをデコードし、相対パスの構成要素 "." と ".." への参照を解決し、2 つ以上の隣接するスラッシュを 1 つのスラッシュに圧縮した後に、正規化された URI に対して実行されます。(本プログラムでは正規文字は扱わない。)<br>
1. 最長一致
　リクエストURIと最も長くマッチするlocationブロックを選択する
2. デフォルトのマッチ
　どのlocationブロックも一致しない場合、404エラーを返す。<br>

```
Syntax: | location uri { ... }
Default: none
Context: server
```

## directive
Contextの中に表記される。<br>
セミコロンで終わる。<br>

### access_log
* 概要
リクエストログを出力する。
処理が終了するlocation contextで書き込まれる。例えば、リダイレクトで処理される場所が変わった場合、元の場所でなく、移動先でログが書き込まれる。
```
access_log /home/mahayase/www/logs/access.log;
server {
        listen  80;
        server_name  example.com;
        root /home/mahayase/test_nginx;

        location /hello {
                index hello.htm;
        }
        location /java {
　　　　　　　　 access_log /home/mahayase/www/logs/java.log;
                return 301 /hello;
        }
}
http://example.com:80/java/にアクセスされ、~/logs/java.logに書き込まれる。

127.0.0.1 - - [26/Dec/2023:19:56:40 +0900] "GET /hello/ HTTP/1.1" 200 274 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36"
```

```
Syntax: access_log path; | access_log off;
Default: access_log logs/access.log combined;
Context: http, server, location

重複: yes
　　　context間で重複する場合、より低いレベルのcontextがaccess_logの対象となる。
　　　同じcontextレベルで複数ある場合、それら全てにログが書き込まれる
```

### alias
* 概要
locationで指定されたpathを置換する。

ex)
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

重複: yes
　　　同context内の重複は禁止。
```

### allow
指定したリクエストの送信元アドレスを許可する。<br>
CIDRはsubnet maskの値を/を挟んで表します。<br>
allはどのIPアドレスからのアクセスも許可します。<br>

```
location / {
   deny   192.168.1.1;
   allow  192.168.1.0/24;
   allow  10.1.1.0/16;
   allow  2001:0db8::/32;
   deny   all;
}
```
適用されるルールが見つかるまで順番に適用される。この例では、アドレス 192.168.1.1 を除く IPv4 ネットワーク 10.1.1.0/16 と 192.168.1.0/24、および IPv6 ネットワーク 2001:0db8::/32 に対してのみアクセスが許可される。

```
Syntax: allow address | CIDR | all;
Default: none
Context: http, server, location, limit_except

重複: yes
```

### auto_index
* 概要
indexディレクティブがインデックスファイルを表示できない場合、rootにあるディレクトリのリストを表示する。<br>
スラッシュ文字 (' /') で終わるリクエストを処理し、ディレクトリのリストを作成します。<br>
![image](https://github.com/YungTatyu/webserv/assets/76233513/1c0d309f-45b7-454b-9760-f0a42c9a87f8)

```
Syntax: autoindex on | off;
Default: autoindex off;
Context: http, server, location
Module: ngx_http_autoindex_module

重複: yes
　　　同context内での重複は禁止
```

**以下3つのbuffering系はnginxを参考に実装する**
### client_body_buffer_size
クライアントリクエストボディを読み取るためのバッファサイズを設定します。<br>
リクエストボディがバッファよりも大きい場合、ボディ全体またはその一部のみが client_body_temp_pathで指定された一次ファイルに書き込まれます。
デフォルトのバッファサイズは2メモリページに等しくなります。32bitだと8kで64bitだと16kです。<br>

```
Syntax: client_body_buffer_size size (k | K | m | M);
Default: client_body_buffer_size 8k | 16k;
Context: http
```

重複: no

### client_body_temp_path
* 概要
クライアントのリクエスト本文を保持する一時ファイルを保存するディレクトリを定義します。

```
Syntax: client_body_temp_path path;
Default: client_body_temp_path client_body_temp;
Context: http

重複: no 全部同じところでバッファ使うことになっちゃう？
```

### client_header_buffer_size
* 概要
クライアントのリクエストヘッダを読み込むためのバッファサイズを設定する。ほとんどのリクエストでは、1Kバイトのバッファで十分です。しかし、リクエストに長いクッキーが含まれていたり、WAP（Wireless Profiled TCP）クライアントからのリクエストの場合、1Kバイトに収まらないことがあります。リクエスト行やリクエストヘッダーフィールドがこのバッファに収まらない場合、large_client_header_buffersディレクティブで設定された、より大きなバッファが割り当てられます。<br>
つまり、client_header_buffer_size < large_client_header_buffersです。

```
Syntax: client_header_buffer_size size;
Default: client_header_buffer_size 1k;
Context: http

重複: no
```

### client_max_body_size
* 概要
クライアントが送るrequest bodyの最大サイズを設定する。
これを超えたら、413 Payload Too Large を返す。<br>
ブラウザーではこのエラーは正しく表示されません。<br>
0に設定するとこれによるチェックは無効になります。<br>

```
Syntax: client_max_body_size size[k / K / m / M]; (size >= 0)
Default: client_max_body_size 1m;
Context: http

重複: yes
　　　同context内での重複はno
　　　contextレベルが低い設定が優先される。
```

### deny
指定したリクエストの送信元アドレスまたはネットワークからの接続を拒否する。
denyされているクライアントからの接続は403 forbidden。<br?
CIDRはsubnet maskの値を/を挟んで表します。<br>
allはどのIPアドレスからのアクセスも許可します。<br>
```
Syntax: deny address | CIDR | all;
Default: none
Context: http, server, location, limit_except

重複:　yes
```

### error_log
・概要<br>
エラー出力先の指定と、エラーレベルは指定できない。<br>
エラーレベルは、warn, error, emergがある。<br>
pathのディレクトリが存在しない場合、エラーを出力して終了: error01<br> ファイルが存在しない場合は作成<br>
fileのpermissionがない場合（write権限さえあればいい？）は、エラーを出力して終了: error02<br>

・ログの書式<br>
「年/月/日 時/分/秒 [エラーレベル]: *リクエストID message(: コネクションID)」<br>
リクエストID：リクエストに対する一意のID。これにより特定のリクエストに関するログを追跡できる。<br>
コネクションID：クローズされたHTTPコネクションの一意のID。<br>
ex)
```
2024/01/08 16:04:42 [error]: *3 directory index of "/home/hagewahi/test_nginx/hello/" is forbidden, client: 127.0.0.1, server: , request: "GET /hello/ HTTP/1.1", host: "localhost"
```

```
Syntax:	error_log file;
Default:	error_log logs/error.log;
Context:	main, http, server, location

重複: yes
　　　context間で重複する場合、より低いレベルのcontextがerror_logの対象となる
　　　同じcontextレベルで複数ある場合、それら全てにエラーが書き込まれる　　　
```

### error_page

サーバー内で発生したHTTPエラーステータスコードに対して表示されるエラーページやリダイレクト先を指定する。そのため、主にserverブロック内に配置されることが多い。<br>
主にサーバー内でのエラー（500系のエラーに）対するエラーページを指定するのに使用されることが多い。<br>
ex) ```error_page 500 502 503 504 /50x.html```<br>
これにより、クライアントのリクエストメソッドがGETメソッドに変更されて、指定されたURLに内部リダイレクトさせる。<br>
現在のコンテキストにerror_pageディレクティブがあれば、その設定が優先される。現在のコンテキストにerror_pageディレクティブが定義されていない場合に限り、上位コンテキストで定義されものを引き継ぐ。

```
Syntax: errror_page code ...[=[response]]
Default: none
Context: http, server, location

重複: yes
　　　同じcontextレベルで重複した場合、先に設定してものが適応される。
　　　contextレベルが低い設定が優先される。
```

### index
* 概要
インデックスとして使用するファイルを定義する。<br>
順番にファイルを見ていって、見つかったら検索終了し、それを返す。<br>
ファイル名には変数を含めることができない。ファイルは順番にチェックされる。<br>
リストの最後の要素には絶対パスを持つファイルを指定できる。（インデックスファイルを使うと内部リダイレクトが起こり、リクエストは別の場所で処理されることに注意。<br>

```
Syntax: index file ...;
Default: index index.html;
Content: http, server, location
Module: ngx_http_index_module

重複: yes
　　　重複している場合、先に指定されたものが優先される
```

### keepalive_timeout
* 概要
クライアントとのTCPコネクションをどれだけの期間保持するか（タイムアウトまでの期間）設定する。
これにより、同じクライアントからの後続のリクエストに対して既存のコネクションを使用するため、オーバーヘッドが減ります。
0を設定するとkeepaliveが無効。

```
Syntax: keepalive_timeout timeout [header_timeout];
Default: keepalive_timeout 60s;
Context: http, server, location

重複: yes
　　　同context内での重複は禁止
```

### large_client_header_buffers
* 概要
大きなクライアントリクエストヘッダ（例：GET /index.html HTTP/1.1）を読み込むために使用されるバッファの最大数とサイズを設定する。一つの**リクエスト行**が一つのバッファのサイズを超えることはできません。さもないと、414(Request-URI Too Large)エラーがクライアントに返されます。**リクエストヘッダーフィールド**も同様に1つのバッファーのサイズを超えることはできず、さもなければ400(Bad Request)エラーがクライアントに返されます。バッファは必要に応じてのみ割り当てられます。デフォルトでは、バッファサイズは8Kバイトに等しい。リクエスト処理の終了後、コネクションがKeepAlive状態に移行すると、 バッファは解放されます。KeepAlive状態がオフであれば、リクエスト処理終了後すぐに解放される。<br>
client_header_buffersも参照すること<br>

```
Syntax: large_client_header_buffers number size;
Default: large_client_header_buffers 4 8k;
Context: http

重複: no
```

### limit_except
locationコンテキスト内で指定されたメソッド以外のすべてのメソッドに対して、allow/denyディレクティブを使って設定を適用します。

```
limit_except POST {
   allow 192.168.1.0/32;
   deny all;
}
```
この設定は192.168.1.0/32からの接続以外において、POSTメソッド以外のリクエストを禁止することになる。

```
Syntax: limit_except method ... { ... }
Default: none
Context: location

重複: yes
　　　同context内の重複はno
```

### listen
サーバーがリクエストを受け取るための、IPのアドレスやポートをセットする。どっちかだけを設定することもでき、その場合はデフォルト値が適応される。アドレスはホスト名を指定することもできます。<br>
アドレスはIPv4/IPv6どちらも可
重複可能だが、同じポート番号を指定した場合はemergエラー<br>

```
Syntax: listen address[:port] [default_server]
        listen port [default_server]
Default: listen 127.0.0.1:80
Context: server

重複: yes
　　　1つのserver contextには１つのみ。
```

### return
* 概要
特定の条件に基づいて直ちにリクエストを終了し、クライアントに指定されたステータスコードとメッセージを返します。<br>
リクエストを処理する場所であるlocationに直接書かれることが多いので、locationコンテキスト内だけでよいと思う。<br>
300台のHTMLコードなどリダイレクト先が必要な場合は、URLを追記する必要がある。<br>
逆に必要のないコードの場合は、テキストとして扱われる。

```
Syntax:	return code [text];
　　　　 return code URL;
　　　　 return URL; リダイレクト先
Default:	—
Context:　location

重複: yes
　　　重複している場合、先に指定されたものが優先される
```

### root
* 概要
リクエストのルートディレクトリを設定します。
locationコンテキストでファイルへのパスを指定するときは、rootディレクティブの値にURIを追加するだけで構築されます。また、URIを変更する必要がある場合は、aliasディレクティブを使用する必要があります。

```
Syntax: root path
Default: root html　要検討
Context: http, server, location

重複: yes
　　　同context内での重複はno
　　　contextレベルが低い設定が優先される。
```

### send_timeout
クライアントへの応答送信のタイムアウトを設定します。
タイムアウトは、連続する2つの書き込み操作の間にのみ設定されます。この時間内にクライアントが何も受信しない場合、接続は閉じます。

```
Syntax: send_timeout time;
Default: send_timeout 60s;
Context: http

重複: no
```

### server_name
* 概要
特定のサーバーブロック（server ブロック）に対するホスト名の指定に使用されます。これにより、同じNginxサーバー上で異なるドメイン名やホスト名に対する異なる設定を行うことができます。<br>
ホストネームとは、ネットワーク上のデバイスやサービスを一意に識別するための人が理解できる名前です。通常、ホスト名はドメイン名（例: www.example.com）や単一のワード（例: my-computer）などが使用されます。ホスト名は、IPアドレスと関連付けられ、DNS（Domain Name System）を使用して解決されます。<br>
例えば、ウェブサイトへのアクセス時には、ブラウザがホスト名をDNSサーバーに問い合わせて対応するIPアドレスを取得し、そのIPアドレスを用いて通信が行われます。<br>
/etc/hosts ファイルでDNS解決する。<br>

異なるブロックで同じserver_nameを指定することはできる。その場合、listenディレクティブで指定されたポートを見て適切なserverブロックが選択される。
portも同じ場合、locationディレクティブを見て、そのURIで適切なserverブロックが選択される。<br>

1つのサーバーブロックに対して複数回設定した場合の挙動は不明。しかし、一度に複数のホスト名を設定することはできる。その場合、1つ目がプライマリーサーバーネームになる。<br>

```
Syntax: server name ...;
Default: server_name "";
Context: server

重複: no
```

### try_files
指定された順番でファイルの存在を確認し、最初に見つかったファイルをリクエスト処理に使用する。
ファイルへのパスは、rootディレクティブとaliasディレクティブに従って、 fileパラメータから構築される。<br>
"uri/"のように、uriの最後にスラッシュを指定することで、ディレクトリの存在を確認することができる。<br>
最後のパラメータには、コードも指定できる。<br>
ファイルが1つも見つからなかった場合は、コードを指定しなければ、最後のパラメータで指定されたuriへの内部リダイレクトが行われる。<br>
ex)
```
root /home/mahayase/www;
location /hello {
   try_files nothing.html /goodnight;
}
location /goodnight {
   index goodnight.html;
}

/helloへのリクエストは、nothing.htmlがなければ、最後のパラメータである/goodnightへ内部リダイレクトされ、location /goodnightで処理される。
もちろん最後のパラメータをディレクトリでなく、ファイルにすれば、リダイレクトはされずにそれを表示する。
```

try_filesでcodeが指定されずに、指定されたファイルやディレクトリが見つからなければ、404 File not Foundや500 Internal Server Errorなどその状況に即したエラーページが表示される。
```
root /home/mahayase/www;
location /hello {
   try_files nothing.html /nothing;
}
/helloへのリクエストは505表示する。
```

環境変数の利用は禁止。ちなみに$uri=rootディレクトリ+locationディレクトリ
ex)
```
root /home/mahayase/www;
location /hello {
   try_files $uri/index.html;
}
この時のtry_filesが示すところは、/home/mahayase/www/hello/index.htmlである。
```

```
Syntax: try_files file ... uri;
        try_files file ... =code;
Default: none
Context: server, location

重複: yes
　　　同じcontext内の重複は禁止。
```

### use
使用する接続処理関数を指定する。<br>
poll, epoll, kqueue対応予定。<br>

```
Syntax: use method;
Default: none （その環境で一番早い関数が使用される。）
Context: events

重複: no
```

### userid
クッキーの設定と受信したクッキーのログを有効または無効にします。
on: バージョン2クッキーの設定と受信クッキーのロギングを有効にします。
off: クッキーの設定と受け取ったクッキーのロギングを無効にします。

```
Systax: userid on | off;
Default: userid off;
Context: http, server, location

重複: yes
　　　重複している場合、先に指定されたものが優先される
```

### userid_domain
クッキーを設定するドメインを定義します。<br>
none パラメータはクッキーのドメイン設定を無効にします。

```
Syntax: userid_domain name | none;
Default: userid_domain none;
Context: http, server, location

重複: yes
　　　重複している場合、先に指定されたものが優先される
```

### userid_expires
ブラウザがクッキーを保持する時間を設定します。
パラメータoffを指定すると、ブラウザセッションの終了時にクッキーの有効期限が切れます。

```
Syntax: userid_expires time | off;
Default: userid_expires off;
Context: http, server, location

重複: yes
　　　重複している場合、先に指定されたものが優先される
```

### userid_path
クッキーが設定されるパスを定義します。

```
Syntax: userid_path path;
Default: userid_path /;
Context: http, server, location

重複: yes
　　　重複している場合、先に指定されたものが優先される
```

### userid_service
識別子が複数サーバ（サービス）から発行される場合、クライアントの識別子が一意であることを保証するために、各サービスに独自の番号を割り当てる必要があります。<br>
バージョン2のクッキーでは、デフォルト値はサーバのIPアドレスの最後の4オクテットから構成される番号です。

```
Syntax: userid_service number;
Default: userid_service IP address of the server;
Context: http, server, location

重複: yes
　　　重複している場合、先に指定されたものが優先される
```

### worker_connections
* 概要
同時接続数の最大数を設定する。<br>
これはクライアントコネクション以外のすべてのコネクションも含んでいる。<br>
0や負数、非数はエラー

```
Syntax: worker_connections number;
Default: worker_connections 512;
Context: main

重複: no
```


* セッションのタイムアウト
セッションクッキーやセッションIDの有効期限によって決まる。<br>
セッションIDを用いたユーザーのセッション管理では、ユーザーがサーバーに対してアクションを行ったタイミングから一定時間経過するとセッションが無効になる。具体的なタイムアウトの設定は、使用しているwebサーバーやアプリケーションフレームワークに依存する。<br>
session_timeoutのようなディレクティブをつくってもいいかも？
```
Syntax: session_timeout time;
Default: session_timeout 5s;
Context: http
```

* error_pageとreturn の違い
error_pageディレクティブはサーバー何でのエラーへの対処を提供し、returnディレクティブはリクエスト全体の制御を直ちに変更します。
* client_body_timeout、client_header_timeoutはデフォルト実装でいいと思う。
* HTTPステータスコード
https://developer.mozilla.org/ja/docs/Web/HTTP/Status

## unit
- size
  - size >= 0
  - default unit: bytes
  - 指定可能な単位
    - kilobytes: "k" or "K"
    - megabytes: "m" or "M"

- time
  - time >= 0
  - default unit: seconds
  - 指定可能な単位
    - milliseconds: "ms"
    - seconds: "s"
    - hours: "h"
    - days: "d"

- code
  - range: 100 ~ 599