## Context
- confファイルが空の場合、存在するのはmainコンテキストのみ
- main context以外のコンテキストは"{}"で囲まれる
- 以下context levelの高い順（eventsとhttpは同レベル）
----------------------------------------------------------------
- If the conf file is empty, only the main context exists.
- Contexts other than the main context are enclosed in "{}".
- The following are listed in order of context level, from highest to lowest (events and http are on the same level).

### main
- 1つしか存在しえない
- Only one can exist.

### events
- main contextに１つだけ存在する
- configに必ず必要
- Only one can exist in the main context.
- Required in the config.

### http
- main contextに1つだけ存在する
- events contextとhttp contextがあるだけでも、どこにも接続できない
- Only one can exist in the main context.
- Even if the events context and http context exist, they cannot connect anywhere by themselves.

### server
- http contextに複数存在可能
- 1つでも存在すれば、localhost:80/　に接続でき、デフォルトページが出力される
- Multiple can exist in the http context.
- If at least one exists, connecting to localhost:80/ will display the default page.

### location
- リクエストURIに応じて設定を行う
- locationのネストも本プログラムでは扱わない
- Configured based on the request URI.
- Nested locations are not handled by this program.

**URIマッチングの流れ**
1. root-directiveを参照し、uriを生成する
2. root-directiveが存在しない場合、defaultのuriを参照する
3. uriが完全に一致する場合、それがレスポンスになる
```
Syntax: | location uri { ... }
Default: none
Context: server
```

### limit_except
- locationコンテキスト内に1つだけ存在する
- 指定されたメソッド以外のすべてのメソッドに対して、allow/denyディレクティブを使って設定を適用
- 当てはまったら405を返す
- Only one can exist within a location context.
- Use the allow/deny directives to apply settings to all methods except those specified.
- Returns 405 if matched.

```
Syntax: limit_except method ... { ... }
Default: —
Context: location: 
```

```
limit_except POST {
   allow 192.168.1.0/32;
   deny all;
}

limit_except GET POST DELETE {
   allow 192.168.1.0/32;
   deny all;
}
```
この設定は192.168.1.0/32からの接続以外において、POSTメソッド以外のリクエストを禁止することになる<br>
This configuration prohibits any request methods other than POST from sources outside 192.168.1.0/32.

## directive
- Contextの中に表記される
- セミコロン終端
- 重複不可のdirectiveは同じコンテクスト内での重複不可を意味する
- Listed within a context.
- Terminated with a semicolon.
- Directives that cannot be duplicated mean they cannot be duplicated within the same context.

### access_log
- リクエストログを出力する
- offだった場合、そのコンテキストのアクセスログは無効。
- pathのディレクトリが存在しない場合、エラーを出力して終了: error01
- fileのpermissionがない場合（write権限）は、エラーを出力して終了: error02
- ファイルが存在しない場合は作成
- 同じパスが複数設定されていたら、その分書き込む。
- 処理が終了するlocation contextで書き込まれる<br>例えば、リダイレクトで処理される場所が変わった場合、元の場所でなく、移動先でログが書き込まれる
- Outputs request logs.
- If off, access logs for that context are disabled.
- If the directory in the path does not exist, it outputs an error and terminates: error01.
- If the file lacks write permissions, it outputs an error and terminates: error02.
- Creates the file if it does not exist.
- If the same path is set multiple times, it writes logs that many times.
- Writes logs in the location context where processing ends. For example, if the processing location changes due to a redirect, logs are written at the destination location.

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
http://example.com:80/java/にアクセスされ、~/logs/java.logに書き込まれる。<br>
Accessing [http://example.com:80/java/](http://example.com/java/) writes to ~/logs/java.log.
```
- ログフォーマット
- Log format
```
ip_address - - [day/Month/Year:hour:minutes:seconds GMT] "request_method request_uri HTTP_version" status_code response_size "User-Agent"

ex)
127.0.0.1 - - [26/Dec/2023:19:56:40 GMT] "GET /hello/ HTTP/1.1" 200 274 "Mozilla/5.0"
```

```
Syntax: access_log path; | access_log off;
Default: access_log logs/access.log combined;
Context: http, server, location

重複: yes
　　　context間で重複する場合、より低いレベルのcontextがaccess_logの対象となる
　　　同じcontextレベルで複数ある場合、それら全てにログが書き込まれる
Duplicate: yes
      If duplicated between contexts, the lower-level context is the target for access_log.
      If duplicated within the same context level, it writes logs to all of them.
```

### alias
- rootとlocationで指定されたpathを置換する
- Replaces the path specified in location and root directive.

```
server {
   root /home/ayase-mstk/nginx;

   location /image {
      alias /home/ayase-mstk/data/;
      index hello.html;
   }
} // Tries to open /home/ayase-mstk/data/hello.html.

server {
   root /home/ayase-mstk/nginx;

   location /image {
      root /home/ayase-mstk/data/;
      index hello.html;
   }
} // Tries to open /home/ayase-mstk/data/image/hello.html
```

```
Syntax: alias path;
Default: none
Context: location

重複: no
Duplicate: no
```

### allow
- 指定したリクエストの送信元アドレスを許可する
- CIDRはsubnet maskの値を`/`を挟んで表す
- allはどのIPアドレスからのアクセスも許可する
- Allows requests from specified source addresses.
- CIDR represents the subnet mask value with a `/`.
- `all` allows access from any IP address.

```
location / {
   deny   192.168.1.1;
   allow  192.168.1.0/24;
   allow  10.1.1.0/16;
   allow  2001:0db8::/32;
   deny   all;
}
```
適用されるルールが見つかるまで順番に適用される<br>
この例では、アドレス 192.168.1.1 を除く IPv4 ネットワーク 10.1.1.0/16 と 192.168.1.0/24、および IPv6 ネットワーク 2001:0db8::/32 に対してのみアクセスが許可される<br>
Applies rules in order until a match is found.<br>
In this example, only access to the IPv4 networks 10.1.1.0/16 and 192.168.1.0/24, and the IPv6 network 2001:0db8::/32, excluding address 192.168.1.1, is allowed.

```
Syntax: allow address | CIDR | all;
Default: none
Context: http, server, location, limit_except

重複: yes
Duplicate: yes
```

### autoindex
- indexディレクティブがインデックスファイルを表示できない場合、rootにあるディレクトリのリストを表示する
- スラッシュ文字 (' /') で終わるリクエストを処理し、ディレクトリのリストを作成する
- Displays a list of directories in root if the index directive cannot display an index file.
- Handles requests ending with a slash ('/') and creates a directory listing.


```
Syntax: autoindex on | off;
Default: autoindex off;
Context: http, server, location
Module: ngx_http_autoindex_module

重複: no
Duplicate: no
```

### client_max_body_size
- クライアントが送るrequest bodyの最大サイズを設定する
- これを超えたら、`413 Payload Too Large` を返す
- ブラウザーではこのエラーは正しく表示されない
- 0に設定するとこれによるチェックは無効になる
- Sets the maximum size of the request body sent by the client.
- Returns `413 Payload Too Large` if exceeded.
- Browsers do not display this error correctly.
- Setting to 0 disables this check.

```
Syntax: client_max_body_size size[k / K / m / M]; (size >= 0)　default unit is mega byte
Default: client_max_body_size 1m;
Context: http

重複: no
Duplicate: no
```

### deny
- 指定したリクエストの送信元アドレスまたはネットワークからの接続を拒否する
- denyされているクライアントからの接続は`403 forbidden`
- CIDRはsubnet maskの値を/を挟んで表す
- allはどのIPアドレスからのアクセスも許可する
- Denies connections from specified source addresses or networks.
- Returns `403 forbidden` for denied clients.
- CIDR represents the subnet mask value with a `/`.
- `all` denies access from any IP address.

```
Syntax: deny address | CIDR | all;
Default: none
Context: http, server, location, limit_except

重複:　yes
Duplicate: yes
```

### error_log
- エラー出力先とエラーレベルが指定できる
- エラーレベルは以下の三つがある
- Specifies the error output destination and the error level.
- Error levels are:
  - debug
  - info
  - notice
  - warn
  - error
  - crit
  - alert
  - emerg 

- pathのディレクトリが存在しない場合、エラーを出力して終了: error01
- fileのpermissionがない場合（write権限）は、エラーを出力して終了: error02
- ファイルが存在しない場合は作成
- 同じパスが複数設定されていたら、その分書き込む。
- Outputs an error and terminates if the directory in the path does not exist: error01.
- Outputs an error and terminates if the file lacks write permissions: error02.
- Creates the file if it does not exist.
- If the same path is set multiple times, it writes errors that many times.

- ログの書式
  `年/月/日 時/分/秒 [エラーレベル]:  message`
- Log format:
  `Year/Month/Day Hour/Minute/Second [Error level]: message`

```
2024/01/08 16:04:42 [error]: *3 directory index of "/home/hagewahi/test_nginx/hello/" is forbidden, client: 127.0.0.1, server: , request: "GET /hello/ HTTP/1.1", host: "localhost"
```

```
Syntax:	error_log file [level];
Default:	error_log logs/error.log error;
Context:	main, http, server, location

重複: yes
　　　context間で重複する場合、より低いレベルのcontextがerror_logの対象となる
　　　同じcontextレベルで複数ある場合、それら全てにエラーが書き込まれる
Duplicate: yes
　　　If duplicated between contexts, the lower-level context is the target for error_log.
　　　If duplicated within the same context level, it writes errors to all of them.　　　
```

### error_page
- サーバー内で発生したHTTPエラーステータスコードに対して表示されるエラーページやリダイレクト先を指定する
- 主にサーバー内でのエラー（500系のエラーに）対するエラーページを指定するのに使用されることが多い
- Specifies the error page or redirect destination displayed for HTTP error status codes that occur within the server.
- Mainly used to specify error pages for server errors (500 series errors).
```
error_page 500 502 503 504 /50x.html;
```
- 上記の場合、クライアントのリクエストメソッドがGETメソッドに変更されて、指定されたURLに内部リダイレクトさせる
- 現在のコンテキストに`error_page`ディレクティブがあれば、その設定が優先される
- 現在のコンテキストに`error_page`ディレクティブが定義されていない場合に限り、上位コンテキストで定義されものを引き継ぐ
- uriをrootで設定されたuriにつなげたところに内部リダイレクトされる<br>
ただし、ステータスコードはそのまま
- In the above example, the client's request method is changed to GET, and an internal redirect to the specified URL occurs.
- If the current context has an `error_page` directive, that setting takes precedence.
- If the current context does not define an `error_page` directive, it inherits the definition from the higher context.
- Internally redirects to the URI connected by the root directive. The status code remains the same.<br>

```
server {
    error_page 500 502 503 504 /50x.html;
    root /usr/local/nginx;

    location /50.html {
        root /usr/local/nginx/html/error_page;
    }
}
```
- 上記の例の場合
  - `/usr/local/nginx/html/error_page/50x.html`を探す
  - `/50x.html`のlocationがない場合は、/usr/local/nginx/50x.htmlを探す
  - error_pageで設定されたuriのファイルがない場合や、locationがない場合は、デフォルトのエラーページが表示される
- In the above example:
  - Searches for `/usr/local/nginx/html/error_page/50x.html`.
  - If there is no location for `/50x.html`, searches for `/usr/local/nginx/50x.html`.
  - If the file specified in the error_page or the location does not exist, the default error page is displayed.

```
error_page 404 =301 /new-path.html;
```
- `=response`がある場合
  - そのあとに続くuriはリダイレクト先になり、レスポンスを作り出す際に、Locationヘッダーが生成され、その値がここで指定されたuriになる
  - この時の、uriは相対パスでも許容される
  - リダイレクトしたときは302をかえす。
- If there is `=response`, 
  - the subsequent URI becomes the redirect destination, generating a Location header with that value.
  - The URI can be a relative path in the root.
  - The redirect status code is always 302.

```
error_page 404 =404;
```
ここでuriが指定されなかった場合、=responseはuriとして認識されてしまい、リダイレクトが繰り返し行われてしまう。<br>
上記の例で404が起こると、無限リダイレクトが発生しする。<br>
If uri is not specified here, =response will be recognized as uri and the redirect will be repeated.<br>
If a 404 occurs in the above example, infinite redirects will occur.

- 内部リダイレクトできる回数は最大10回。10回を超えたら500エラーを返し、コネクションを閉じる
- Maximum number of internal redirections allowed is 10; after 10 redirections, return 500 error and close the connection

```
Syntax: errror_page code ... [=[response]] uri (300 <= code <= 599)
Default: none
Context: http, server, location

重複: yes
　　　同じcontextレベルで重複した場合、先に設定してものが適応される。
　　　contextレベルが低い設定が優先される。
Duplicate: yes
　　　If duplicated between contexts, the lower-level context is the target for error_page.
```

### index
- インデックスとして使用するファイルを定義する
- 順番にファイルを見ていって、見つかったら検索終了し、それを返す
- 複数のファイルを指定できる
- リストの最後の要素には絶対パスを持つファイルを指定できる
- Specifies the index file to be displayed when a directory is accessed.
- If there is no file specified in the URI and an index file exists, it is returned as the response.
- Can specify multiple index files.
The last element of the list can be a file with an absolute path.

```
Syntax: index file ...;
Default: index index.html;
Content: http, server, location
Module: ngx_http_index_module

重複: yes
　　　重複している場合、先に指定されたものが優先される
Duplicate: yes
　　　If duplicated between contexts, the lower-level context is the target for index.
```

### keepalive_timeout
- クライアントとのTCPコネクションをどれだけの期間保持するか（タイムアウトまでの期間）設定する
- Keep-Alive接続は、HTTPプロトコルにおいて、一度のTCP接続を通じて複数のHTTPリクエストとレスポンスをやり取りする仕組み
 →通常、HTTPではクライアントがサーバーに対してリクエストを送信すると、サーバーはレスポンスを返し、その後にTCP接続を閉じる
- Keep-Alive接続が有効な場合は、TCP接続を閉じずに複数のリクエストとレスポンスをやり取りすることができる
- 0を設定した場合、timeoutは設定しない + レスポンスのConnectionsヘッダーをcloseにする
- 本サーバーの仕様としてreadし終わってからwriteが始まるまでの間にも設定する。
- Sets how long to keep a TCP connection with a client (duration until timeout)
- Keep-Alive connections in the HTTP protocol allow multiple HTTP requests and responses to be exchanged over a single TCP connection
→ Normally, in HTTP, when a client sends a request to the server, the server responds and then closes the TCP connection
- When Keep-Alive connections are enabled, multiple requests and responses can be exchanged without closing the TCP connection
- If set to 0, the timeout is not set + the Connection header in the response is set to close
- It is also set between reading and writing as per the server specifications.

```
Syntax: keepalive_timeout timeout [header_timeout];
Default: keepalive_timeout 60s;
Context: http, server, location

重複: no
Duplicate: no
```

### listen
- サーバーがリクエストを受け取るための、IPのアドレスやポートをセットする
- アドレスはIPv4のみ可
- 同じIPアドレス:ポート番号を指定できない
- Sets the IP address and port for the server to receive requests
- Only IPv4 addresses are allowed
- Cannot specify the same IP address

```
Syntax: listen address[:port] [default_server]
        listen port [default_server]
Default: listen 127.0.0.1:80
Context: server

重複: yes
Duplicate: no
```

### return
- 特定の条件に基づいて直ちにリクエストを終了し、クライアントに指定されたステータスコードとメッセージを返す
- Immediately terminates the request based on specific conditions and returns the specified status code and message to the client
- 以下のコードはリダイレクト先のURLを設定できる
- The following codes can be used to set the redirect destination URL
  - 301
  - 302
  - 303
  - 307
  - 308
```
Syntax:	return code [text];
　　　　 return code URL;
　　　　 return URL; リダイレクト先 Redirect destination
Default:	—
Context:　location

重複: yes
　　　重複している場合、先に指定されたものが優先される 
Duplicate: yes
      If duplicated, the first specified one takes precedence
```

### root
- リクエストのルートディレクトリを設定する
- locationコンテキストでファイルへのパスを指定するときは、rootディレクティブの値にURIを追加するだけで構築される
- また、URIを変更する必要がある場合は、aliasディレクティブを使用する必要がある
- Sets the root directory for the request
- When specifying a path to a file in the location context, the value of the root directive is added to the URI to construct the path
- If the URI needs to be changed, the alias directive must be used

```
Syntax: root path
Default: root html
Context: http, server, location

重複: no
　　　contextレベルが低い設定が優先される。
Duplicate: no
      The lower-level context setting takes precedence.
```

### send_timeout
- クライアントへの応答送信のタイムアウトを設定する
- 本サーバーでは、cgiへのbody送信に対しても設定される。
- タイムアウトは、連続する2つの書き込み操作の間にのみ設定される
- この時間内にクライアントが何も受信しない場合、接続は閉じる
- Sets the timeout for sending a response to the client
- In this server, it is also set for sending body to cgi.
- The timeout is set only between two successive write operations
- If the client does not receive anything within this time, the connection is closed

```
Syntax: send_timeout time;
Default: send_timeout 60s;
Context: http, server, location

重複: no
Duplicate: no
```

### receive_timeout
- クライアントへの応答受信のタイムアウトを設定する
- 本サーバーでは、cgiからの応答受信のタイムアウトに対しても設定される。
- タイムアウトは、連続する2つの読み込み操作の間にのみ設定される
- この時間内にクライアントからリクエストが送信されない場合、接続は閉じる
- Sets the timeout for receiving a response from the client
- In this server, it is also set for the timeout for receiving a response from cgi.
- The timeout is set only between two successive read operations
- If the client does not send a request within this time, the connection is closed

```
Syntax: receive_timeout time;
Default: receive_timeout 60s;
Context: http, server, location

重複: no
Duplicate no
```

### server_name
- 特定のサーバーブロック（server context）に対するホスト名の指定に使用される
- これにより、同じサーバー上で異なるドメイン名やホスト名に対する異なる設定を行うことができる
- 異なるブロックで同じserver_nameを指定することができる。その場合、listenディレクティブで指定されたポートを見て適切なserverブロックが選択される
- ip adressやportも同じ場合、デフォルトサーバーとして指定されたサーバーが使用される。
- 1つのサーバーブロックに対して複数回設定可能
- 一度に複数のホスト名を設定することもできる
- Used to specify hostnames for a specific server context
- This allows different settings for different domain names and hostnames on the same server
- It is possible to specify the same server_name in different server context, in which case the appropriate server block is selected by looking at the port specified in the listen directive.
- If ip address and port are also the same, the server specified as the default server is used.
- server_nane directive can be configured multiple times.
- Multiple hostnames can be set at once

```
Syntax: server name ...;
Default: server_name "";
Context: server

重複: yes
Duplicate: yes
```

### try_files
- 指定された順番でファイルの存在を確認し、最初に見つかったファイルをリクエスト処理に使用する
- ファイルへのパスは、rootディレクティブとaliasディレクティブに従って、fileパラメータから構築される
- locationのuriは検索時のパスに含まれない。
- 最後のパラメータには、コードも指定できる
- ファイルが1つも見つからなかった場合は、コードを指定しなければ、最後のパラメータで指定されたuriへの内部リダイレクトが行われる
- Checks for the existence of files in the specified order and uses the first file found to process the request
- The path to the file is constructed from the file parameter according to the root and alias directives.
- The uri in location is not included in the search path.
- The last parameter can also be a code.
- If no files are found, an internal redirect to the uri specified in the last parameter is performed if no code is specified.

```
root /home/mahayase/www;
location /hello {
   try_files nothing.html /goodnight;
}
location /goodnight {
   index goodnight.html;
}

```
/helloへのリクエストは、nothing.htmlがなければ、最後のパラメータである/goodnightへ内部リダイレクトされ、location /goodnightで処理される<br>
もちろん最後のパラメータをディレクトリでなく、ファイルにすれば、リダイレクトはされずにそれを表示する
A request for /hello will be internally redirected to /goodnight, the last parameter, if there is no nothing.html, and processed at location /goodnight<br>.
Of course, if the last parameter is a file instead of a directory, no redirect is made and it is displayed.

- try_filesでcodeが指定されずに、指定されたファイルやディレクトリが見つからない場合、その状況に即したエラーページが表示される
  - `404 File not Found`
  - `500 Internal Server Error`
- If no code is specified in try_files and the specified file or directory is not found, an error page will be displayed for that situation.
  - `404 File not Found`
  - `500 Internal Server Error`.

```
Syntax: try_files file ... uri; // (!=url) internal redirect
        try_files file ... =code;
Default: none
Context: server, location

重複: no
Duplicate: no
```

### use
- 使用するpolling関数を指定する
- Specify the polling function to be used

- Available methods
  - select
  - poll
  - epoll
  - kqueue

```
Syntax: use method;
Default: none （webserv実行環境で最適なmethodが使用される）(The optimal method is used in the webserv execution environment.)
Context: events

重複: no
Duplicate: no
```

以下のuserid~ directiveは未実装
The following userid~ directive is not implemented

### userid
- クッキーの設定と受信したクッキーのログを有効または無効にする
- `on`: バージョン2クッキーの設定と受信クッキーのロギングを有効にする
- `off`: クッキーの設定と受け取ったクッキーのロギングを無効にする
- Enable or disable cookie settings and logging of received cookies
- `on`: Enable version 2 cookie setting and logging of received cookies
- `off`: Disable cookie setting and logging of received cookies

```
Systax: userid on | off;
Default: userid off;
Context: http, server, location

重複: no
Duplicate: no
```

### userid_domain
- クッキーを設定するドメインを定義する
- `none`: パラメータはクッキーのドメイン設定を無効にする
- Defines the domain to set the cookie for.
- `none`: parameter disables setting the domain for cookies

```
Syntax: userid_domain name | none;
Default: userid_domain none;
Context: http, server, location

重複: no
Duplicate: no
```

### userid_expires
- ブラウザがクッキーを保持する時間を設定する
- `off`: ブラウザセッションの終了時にクッキーの有効期限が切れる
- Sets the length of time the browser will retain cookies.
- `off`: cookie expires at the end of the browser session

```
Syntax: userid_expires time | off;
Default: userid_expires off;
Context: http, server, location

重複: no
Duplicate: no
```

### userid_path
- クッキーが設定されるパスを定義する
- Define the path where the cookie will be set

```
Syntax: userid_path path;
Default: userid_path /;
Context: http, server, location

重複: no
Duplicate: no
```

### userid_service
- 識別子が複数サーバ（サービス）から発行される場合、クライアントの識別子が一意であることを保証するために、各サービスに独自の番号を割り当てる必要がある
- デフォルト値はサーバのIPアドレスの最後の4オクテットから構成される番号
- If identifiers are issued from multiple servers (services), each service must be assigned a unique number to ensure that the client's identifier is unique
- The default value is a number consisting of the last 4 octets of the server's IP address

```
Syntax: userid_service number;
Default: userid_service IP address of the server;
Context: http, server, location

重複: no
Duplicate: no
```

### worker_connections
- 同時接続数の最大数を設定する
- これはクライアントコネクション以外のすべてのコネクション（Listen SocketやCgi Socket）も含んでいる
- Set the maximum number of simultaneous connections.
- This includes all connections other than client connections.(Listen Socket and Cgi Socket)

```
Syntax: worker_connections number;
Default: worker_connections 512;
Context: events

重複: no
Duplicate: no
```

以下は未実装
The following are not yet implemented

### session_timeout
- セッションクッキーやセッションIDの有効期限によって決まる
- セッションIDを用いたユーザーのセッション管理では、ユーザーがサーバーに対してアクションを行ったタイミングから一定時間経過するとセッションが無効になる
- 具体的なタイムアウトの設定は、使用しているwebサーバーやアプリケーションフレームワークに依存する
- It is determined by the expiration date of the session cookie or session ID.
- Session IDs are used to manage user sessions, which become invalid after a certain amount of time has elapsed from when the user performs an action on the server.
- Specific timeout settings depend on the web server and application framework used.

```
Syntax: session_timeout time;
Default: session_timeout 5s;
Context: http
```

- error_pageとreturnの違い
  - error_page: サーバー内のエラーへの対処を提供する
  - return: リクエスト全体の制御を直ちに変更する
- Difference between error_page and return
  - error_page: Provides a response to an error in the server
  - return: immediately changes control of the entire request

## unit
- size
  - size >= 0
  - default unit: bytes
  - Available unit
    - kilobytes: `k` or `K`
    - megabytes: `m` or `M`

- time
  - time >= 0
  - default unit: seconds
  - Available unit
    - milliseconds: `ms`
    - seconds: `s`
    - hours: `h`
    - days: `d`

- code
  - range: 100 ~ 599

## Comment out
- `#`でコメントアウトする
- Comment out with `#`.

```
events {}
# this is a comment
```