# 取り組み方

- step1:
  5分考えて分からなかったら答えを見る。答えを理解したら、答えを隠して書く。筆が進まず 5 分立ったら答えを見て、全て消して書き直す。ゴールは答えを送信して正解するまで。
- step2: コードを読みやすくするようにできるだけ整える。動くコードになったら OK。
- step3: 時間を計りながら書く。10分以内に3回連続でアクセプトされるまで。
- step4: レビューのフィードバックを反映したコードを書く。

# step1

- 1 回目のループでアルファベットが何回出現したかを alphabets という vector に保存し、2 回目のループで 1 回だけ出現したアルファベットがあれば、その位置を return し、なければ -1 をreturn するように実装しました。

```cpp
class Solution {
public:
    int firstUniqChar(string s) {
      vector<int> alphabets(26, 0);

      for (int i = 0; i < s.length(); i++) {
        alphabets[s[i] - 'a'] += 1;
      }

      for (int i = 0; i < s.length(); i++) {
        if (alphabets[s[i] - 'a'] == 1) {
          return i;
        }
      }

      return -1;
    }
};
```

# step2

- AI と壁打ちし、いくつか改善点がわかりました。
  - 引数を const
    string& に変えることにより、コピーを避けつつ、関数内で元の文字列を変更しないことを明示
  - vector はヒープ領域に動的にメモリ確保するため、高速なスタック領域を使用するために、array へ変更
  - alphabets はわかりにくいため、counts へ変更
  - 1 つ目のループでは i を使用しないため、範囲ベース for 分にして完結にした
  - s.length() の size_t 型を事前に int 型の変数 len に受け取ることで、int
    i と型を一致させた

```cpp
class Solution {
public:
    int firstUniqChar(const string& s) {
      array<int, 26> counts{};

      for (char c : s) {
        counts[c - 'a'] += 1;
      }

      int len = s.length();

      for (int i = 0; i < len; i++) {
        if (counts[s[i] - 'a'] == 1) {
          return i;
        }
      }

      return -1;
    }
};
```

# step3

- 3 回目のコードを載せます。

```cpp
class Solution {
public:
    int firstUniqChar(string s) {
      array<int, 26> counts{};

      for (char c: s) {
        counts[c - 'a']++;
      }

      int len = s.length();

      for (int i = 0; i < len; i++) {
        if (counts[s[i] - 'a'] == 1) {
          return i;
        }
      }

      return -1;
    }
};
```

# step4

- レビューのフィードバックを反映したコードを載せます。

```cpp

```
