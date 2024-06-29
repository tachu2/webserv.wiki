# branch naming rules
* issue番号-モジュール-詳細
```
issue6-rule_making-branch_name
```

# commit massage rules
* Git絵文字
```
🌱 :seedling: Add new files/directories.
🔥 :fire: Remove files/directories.
🐛 :bug: Fix a bug.
⚡️ :zap: Improve performance or feature.
🚧 :construction: Work in progress.
✅ :white_check_mark: pass tests
🗑️ :wastebasket: delete dead code/file
♻️ :recycle: refactoring
📄 :page_facing_up: add/update documentation
```

```
git commit -m ":bug:"
git commit -m ":construction:"
```

***

# coding rules
## コメント
* クラス、関数、変数、すべてにおいて、第三者がコードを理解するのに数秒立ち止まると思う場合はコメントを残しましょう
* 特にテストでは具体的に何をテストするのか、何をしている関数なのかを明示するためにコメントを活用しましょう

## 命名規則
0. 変数のスコープの範囲が短い場合は命名に意味を持たせなくてもOK
```
void print()
{
 std::vector<int> v = {1, 2, 3}; // vに特に意味はない
 for (int i = 0; i < v.size(), i++)
   std::cout << v[i];
}
```
1. 型の名前は大文字で始まり、単語の区切りごとに大文字
```
class Server
class SubServer
struct Token
```
2. 変数名(関数の引数も含む)や、データメンバ名には、snake_case(小文字始まり、単語間はアンダースコア)を使う
```
std::string table_name;
int token_num;
typedef hash_map<UrlTableProperties *, std::string> PropertiesMap;
```
3. 定数は頭に「k」を付けて、大文字小文字を織り交ぜて宣言する
```
const int kDaysInAWeek = 7;
const int kAndroid8_0_0 = 24;  // Android 8.0.0
const char* = kErrorMessage = "error\n";
```
4. 通常の関数は、型の名前は小文字で始まり、単語の区切りごとに大文字
```
addTableEntry()
deleteUrl()
openFileOrDie()
```
5. マクロを定義する場合は、すべて大文字でスネークケースにする。<br>
※マクロはできるだけ使わない。代わりにインライン関数や、列挙型、const変数を使う。<br>
マクロによって、あなたが見ているコードとコンパイラから見たコードが同じではなくなる。<br>
特にマクロはグローバルスコープなので、このことが意図しない挙動を引き起こすことがある。

```
MY_MACRO_THAT_SCARES_SMALL_CHILDREN_AND_ADULTS_ALIKE 
BUFFER_SIZE
```
6. namespaceは、すべて小文字にし、単語同士をアンダースコアで区切る
```
namespace string_utils;
namespace float_numbers_convert;
```

## スコープ
1. 通常の関数はいずれかの名前空間内におきましょう
```
namespace parse_utils
{
  int openFile();
}
```

## クラス
1. クラスはカノニカルフォームで設計する。使わないコンストラクタや=オペレータはprivateにする
```
class A
{
  private:
    A(const &A other);
    A& operator=(const &A other);
  public:
    A();
    ~A();
}
```
2. クラスのデータメンバは[定数]を除いてprivateにし、名前は_で終わるようにする
```
class A
{
  private:
     int id_;
     std::string name_;
  public:
     const int kMaxIdc_ = 10;
}
```
3. 同じクラスのインスタンスの変数名はotherにする
```
class A 
{
  public:
    A(const &A other);
    A& operator=(const &A other);
}
```
4. メンバ関数の返り値にconst参照にし、constメンバ関数にする（必要な場合のみ外す）
```
class A 
{
  private:
    std::string name;
  public:
    //↓const参照　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　↓constのメンバ関数（メンバ変数の値を変更しない）
    const std::string& getName() const;
}
```
5. メンバ変数のアクセスにはthisを明示的に記載する
```
const std::string& getName const 
{
  return this->name_;
}
```
6. structはデータを運ぶためのオブジェクトにのみ使用（メンバ関数なし）

## その他
1. 関数の引数がオブジェクトの場合、constの参照にする、コピーの場合は、constつけない
```
void print(const std::vector<int>& nums);
void print(const std::string& str, int fd);
```
2. constを前置する
```
const int* foo;
const char* = "test";
const *A clone(const std::string& str) const;
static const int kMinNum = 0;

int const *foo // NG
```
3. exceptionは要相談（throwの連鎖は避けたい）
4. {}は一行で書く
```
class A
{
...
}

const std::string& getName const
{
  return this->name_;
}

```