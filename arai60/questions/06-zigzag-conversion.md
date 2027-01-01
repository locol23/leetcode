# 取り組み方

- step1:
  5分考えて分からなかったら答えを見る。答えを理解したら、答えを隠して書く。筆が進まず 5 分立ったら答えを見て、全て消して書き直す。ゴールは答えを送信して正解するまで。
- step2: コードを読みやすくするようにできるだけ整える。動くコードになったら OK。
- step3: 時間を計りながら書く。10分以内に3回連続でアクセプトされるまで。
- step4: レビューのフィードバックを反映したコードを書く。

# step1

- rows という string の vectorを準備し、row と step 変数を使用し、1 段ずつずらしながら 1 文字ずつ各段の vector へ追加していく。最終的に各段の文字を結合し、return する
  - 出力結果の result の文字数は s と同じため、result.reserve(s.length())でメモリを事前に確保しておくことで、連結途中の再確保とコピーを防止

```cpp
class Solution {
public:
    string convert(string s, int numRows) {
      vector<string> rows(numRows);
      int row = 0;
      int step = 0;
      int len = s.length();

      if (numRows == 1 || len < numRows) {
        return s;
      }

      for (char c : s) {
        rows[row].push_back(c);

        if (row == 0) {
          step = 1;
        } else if (row == numRows - 1) {
          step = -1;
        }

        row += step;
      }

      string result;
      result.reserve(s.length());

      for (const string& row : rows) {
        result += row;
      }

      return result;
    }
};
```

# step2

- AI と壁打ちし、いくつか改善点がわかりました
  - zigzag にならずに s を return すれば良い場合（早期リターン時）にも vector でヒープ領域のメモリを確保していたので、vector の変数宣言する位置を早期リターンの後ろにしました。
  - 文字列の長さと numRows が同じ場合も入力の s を返却すれば良いので、早期リターンの条件を len
    < numRows から len <= numRows へ見直しました。
  - 変数名 row が重複（シャドーイング）していたため、current_rowとrowに変えました。
  - step の初期値を 0 にしていたのを最初は段が下がっていることを明示するために 1 へ変更
  - 別案として、2 *
    (numRows - 1) の周期計算を使用した方法があることも学びました。

```cpp
class Solution {
public:
    string convert(string s, int numRows) {
      int len = s.length();

      if (numRows == 1 || len <= numRows) {
        return s;
      }

      vector<string> rows(numRows);

      int current_row = 0;
      int step = 1;

      for (char c : s) {
        rows[current_row].push_back(c);

        if (current_row == 0) {
          step = 1;
        } else if (current_row == numRows - 1) {
          step = -1;
        }

        current_row += step;
      }

      string result;
      result.reserve(len);

      for (const string& row : rows) {
        result += row;
      }

      return result;
    }
};
```

# step3

- 3 回目のコードを載せます。

```cpp
class Solution {
public:
    string convert(string s, int numRows) {
      int len = s.length();
      if (numRows == 1 || len <= numRows) {
        return s;
      }

      vector<string> rows(numRows);
      int current_row = 0;
      int step = 1;
      for (char c : s) {
        rows[current_row].push_back(c);

        if (current_row == 0) {
          step = 1;
        } else if (current_row == numRows -1) {
          step = -1;
        }

        current_row += step;
      }

      string result;
      result.reserve(len);
      for (const string& row : rows) {
        result += row;
      }

      return result;
    }
};
```

# step4

- レビューのフィードバックを反映したコードを載せます。

```cpp

```
