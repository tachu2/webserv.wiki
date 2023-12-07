# branch naming rules
* 目的-モジュール-詳細
> ```
> 例
> dev-parse-parse_config_file
> test-parse-create_test
> ```

***

# coding rules
## 命名規則
1. 型の名前は大文字で始まり、単語の区切りごとに大文字
> ```
> 例
> class Server
> class SubServer
> struct Token
> typedef hash_map<UrlTableProperties *, std::string> PropertiesMap;
> ```
2. 変数名(関数の引数も含む)や、データメンバ名には、snake_case(小文字始まり、単語間はアンダースコア)を使う
> ```
> std::string table_name;
> int token_num;
> ```
3. 定数は頭に「k」を付けて、大文字小文字を織り交ぜて宣言する
```
const int kDaysInAWeek = 7;
const int kAndroid8_0_0 = 24;  // Android 8.0.0
const char* = kErrorMessage = "error\n";
```
