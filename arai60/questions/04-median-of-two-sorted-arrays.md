# 取り組み方

- step1:
  5分考えて分からなかったら答えを見る。答えを理解したら、答えを隠して書く。筆が進まず 5 分立ったら答えを見て、全て消して書き直す。ゴールは答えを送信して正解するまで。
- step2: コードを読みやすくするようにできるだけ整える。動くコードになったら OK。
- step3: 時間を計りながら書く。10分以内に3回連続でアクセプトされるまで。
- step4: レビューのフィードバックを反映したコードを書く。

# step1

- 2 つの配列をマージし、sort 後に merged_array.size() が奇数のときは length /
  2 + 1 番目の値を、偶数のときは length / 2 と length / 2 +
  1 番目の2つの値を足して 2 で割った値が回答になると思いました。
  - しかし、AI と会話した結果、上記のやり方では The overall run time complexity
    should be O(log (m+n)). の制約を満たせないことが判明し、Binary
    Search を使用した実装を試みました。

```cpp
class Solution {
public:
    double findMedianSortedArrays(std::vector<int>& nums1, std::vector<int>& nums2) {
        if (nums1.size() > nums2.size()) {
            return findMedianSortedArrays(nums2, nums1);
        }

        int m = nums1.size();
        int n = nums2.size();

        int left = 0;
        int right = m;
        int half_len = (m + n + 1) / 2;

        while (left <= right) {
            int partitionA = left + (right - left) / 2;
            int partitionB = half_len - partitionA;

            int maxLeftA = (partitionA == 0) ? INT_MIN : nums1[partitionA - 1];
            int minRightA = (partitionA == m) ? INT_MAX : nums1[partitionA];

            int maxLeftB = (partitionB == 0) ? INT_MIN : nums2[partitionB - 1];
            int minRightB = (partitionB == n) ? INT_MAX : nums2[partitionB];

            if (maxLeftA <= minRightB && maxLeftB <= minRightA) {
                if ((m + n) % 2 == 0) {
                    return (std::max(maxLeftA, maxLeftB) + std::min(minRightA, minRightB)) / 2.0;
                } else {
                  return std::max(maxLeftA, maxLeftB);
                }
            } else if (maxLeftA > minRightB) {
              right = partitionA - 1;
            } else {
              left = partitionA + 1;
            }
        }

        return 0.0;
    }
};
```

# step2

- AI と壁打ちし、いくつか改善点がわかりました。
  - return 0.0 に到達することはないため、例外を throw した方がよい
  -

```cpp
class Solution {
public:
  double findMedianSortedArrays(std::vector<int>& nums1, std::vector<int>& nums2) {
      if (nums1.size() > nums2.size()) {
        return findMedianSortedArrays(nums2, nums1);
      }

      int m = nums1.size();
      int n = nums2.size();

      int left = 0;
      int right = m;
      int half_len = (m + n + 1) / 2;

      while (left <= right) {
        int partitionA = left + (right - left) / 2;
        int partitionB = half_len - partitionA;

        int maxLeftA = (partitionA == 0) ? INT_MIN : nums1[partitionA - 1];
        int minRightA = (partitionA == m) ? INT_MAX : nums1[partitionA];

        int maxLeftB = (partitionB == 0) ? INT_MIN : nums2[partitionB - 1];
        int minRightB = (partitionB == n) ? INT_MAX : nums2[partitionB];

        if (maxLeftA <= minRightB && maxLeftB <= minRightA) {
          if ((m + n) % 2 == 0) {
            return (std::max(maxLeftA, maxLeftB) + std::min(minRightA, minRightB)) / 2.0;
          } else {
            return std::max(maxLeftA, maxLeftB);
          }
        } else if (maxLeftA > minRightB) {
          right = partitionA - 1;
        } else {
          left = partitionA + 1;
        }
      }

      throw std::invalid_argument("Seems like the input array isn't sorted or wrong value.");
    }
};
```

# step3

- 3 回目のコードを載せます。

```cpp

```

# step4

- レビューのフィードバックを反映したコードを載せます。

```cpp

```
