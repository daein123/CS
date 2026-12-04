# [LeetCode 5] Longest Palindromic Substring

```
문제: https://leetcode.com/problems/longest-palindromic-substring/
난이도: Medium
유형: 문자열, 투 포인터, 중심 확장(Expand Around Center)
관련 개념: -
풀이 일자: 2026-12-04
결과: 성공 (브루트포스 전수 대조로 검증)

접근:
  - 회문은 가운데에서 양쪽으로 같은 글자가 이어지는 모양이다
  - 모든 위치를 중심으로 놓고 홀수(i 하나), 짝수(i와 i+1) 두 경우로 양쪽 확장

복잡도: 시간 O(n²), 공간 O(1) (반환할 부분 문자열 제외)

회고:
  - 처음엔 i를 1부터 돌려서 "bb"처럼 0번에서 시작하는 짝수 회문을 놓쳤다. 0부터로 고쳐 해결
  - maxLen을 루프 시작 때 한 번만 구하는 부분은 결과가 맞지만, 맞는 이유를 증명해야 알 수 있다
  - 홀수/짝수 확장을 함수 하나로 묶으면 같은 로직을 두 번 쓰지 않아도 된다
```

## 1. 문제 요약

- 문자열 `s`에서 **가장 긴 회문 부분 문자열**을 반환한다. 답이 여럿이면 아무거나.
- 제약: `1 <= s.length <= 1000`, 영문자와 숫자만.

```
"babad" → "bab" (또는 "aba")
"cbbd"  → "bb"
```

**회문 중심은 두 종류다.** 길이가 홀수면 가운데 글자 하나(`aba`의 `b`), 짝수면 글자 사이(`abba`의 `bb` 사이)가 중심이다. 그래서 중심 후보는 글자 n개 + 글자 사이 n-1개, 총 2n-1개.

## 2. 내 풀이

```java
class Solution {
    public String longestPalindrome(String s) {
        int[] pos = new int[2];
        for (int i = 0; i < s.length() - 1; i++) {
            int maxLen = pos[1] - pos[0];
            int left = 0;
            int right = 0;
            int idx = 1;

            // i - idx vs i + idx 비교법(좌-i-우)
            while (i - idx >= 0 && i + idx < s.length()) {
                if (s.charAt(i - idx) != s.charAt(i + idx)) break;
                left = i - idx;
                right = i + idx;
                idx += 1;
            }
            if (right - left > maxLen) { pos[1] = right; pos[0] = left; }

            left = 0; right = 0; idx = 1;
            // i - (idx - 1) vs i + idx 비교법(i-우)
            while (i - (idx - 1) >= 0 && i + idx < s.length()) {
                if (s.charAt(i - (idx - 1)) != s.charAt(i + idx)) break;
                left = i - (idx - 1);
                right = i + idx;
                idx += 1;
            }
            if (right - left > maxLen) { pos[1] = right; pos[0] = left; }
        }
        return s.substring(pos[0], pos[1] + 1);
    }
}
```

- `pos`에 지금까지 찾은 가장 긴 회문의 **양 끝 인덱스(포함)** 를 저장한다. 처음 `{0, 0}`은 "첫 글자 하나"라는 뜻이라 회문이 없어도 길이 1짜리 답이 보장된다.
- 첫 번째 while은 **홀수 회문**(중심 i), 두 번째 while은 **짝수 회문**(중심 i와 i+1 사이)을 넓힌다.

**검증:** 글자 `a/b/c`로 만들 수 있는 길이 1~10 문자열 **전부(88,572개)** 를 모든 부분 문자열을 검사하는 브루트포스와 비교해 오답 0. `"bb"`, `"aab"`, `"bbbaa"` 같은 경계 입력도 정답. `"a"` 1000개(최악 입력)는 1ms 안팎. LeetCode에 직접 제출한 결과는 아니다.

## 3. 리뷰: 맞지만 짚어 볼 점

### 3-1. 반복 범위 0 ~ len-2는 맞다

마지막 글자(`i = len-1`)를 건너뛰지만 잃는 게 없다. 홀수 확장은 오른쪽에 글자가 없어서 바로 멈추고, 짝수 확장은 `i+1`이 범위 밖이라 시작조차 못 한다. 길이 1 문자열은 반복이 한 번도 돌지 않고 `pos = {0, 0}`으로 첫 글자를 반환한다.

> 처음 버전은 `i = 1`부터 시작해서 `"bb"` → `"b"`, `"aab"` → `"a"`처럼 0번에서 시작하는 짝수 회문을 놓쳤다. 홀수 회문은 양 끝이 중심일 수 없지만 **짝수 회문의 중심 (0, 1)은 가능**하다는 점이 함정이었다.

### 3-2. maxLen을 루프 시작 때 한 번만 계산 (결과는 맞지만 위험)

홀수 검사로 `pos`가 바뀌어도, 짝수 검사는 **바뀌기 전 maxLen**과 비교한다. 이론상 짝수 결과가 방금 찾은 홀수 결과보다 짧아도 덮어쓸 수 있는 구조다.

그런데 전수 테스트에서 maxLen을 매번 새로 구한 버전과 **결과가 한 번도 다르지 않았다.** 이유는 이렇다.

- i에서 홀수 회문(반지름 k)과 짝수 회문(길이 2m)이 둘 다 있다고 하자.
- m > k면 짝수 쪽이 더 기니까 덮어써도 맞다.
- m ≤ k면 짝수 회문은 홀수 회문 안에 들어 있다. 이를 i 기준으로 뒤집으면 같은 길이의 짝수 회문이 중심 (i-1, i)에 있고, 그건 **i-1 차례에 이미 기록됐다.** 그래서 옛 maxLen도 짝수 결과보다 짧지 않아 덮어쓰기가 일어나지 않는다.

즉 **i를 0부터 빠짐없이 돈다는 다른 조건에 기대서 우연히 맞는 코드**다. 실제로 i를 1부터 돌던 처음 버전에서는 `"bbbaa"`가 `"bbb"` 대신 `"bb"`를 반환했다. 범위를 건너뛰는 최적화를 넣는 순간 다시 터진다. 비교 기준은 항상 **현재** 최댓값이어야 한다.

**수정:** 두 번째 비교 직전에 `maxLen = pos[1] - pos[0];`을 다시 구하거나, 아래 4장처럼 갱신과 비교를 한곳에 모은다.

### 3-3. left = right = 0 초기값 (버그는 아님)

확장에 실패하면 `right - left = 0`이라 갱신되지 않는다. "0이면 못 찾음"이라는 약속에 기대는 방식이라 읽는 사람이 한 번 더 따져 봐야 한다. 길이를 반환하는 함수로 바꾸면 이런 약속이 필요 없다.

### 3-4. 같은 확장 로직이 두 벌

홀수와 짝수 while문은 시작 위치만 다르고 똑같다. `i - (idx - 1)` 같은 인덱스 계산을 두 벌로 유지하다 보면 한쪽만 고치는 실수가 생긴다. 시작 좌우 인덱스를 받는 함수 하나로 합치면 된다.

## 4. 다듬은 풀이 (중심 확장)

```java
class Solution {
    public String longestPalindrome(String s) {
        int start = 0, maxLen = 1;
        for (int i = 0; i < s.length(); i++) {
            int odd = expand(s, i, i);       // 중심이 글자 하나: aba
            int even = expand(s, i, i + 1);  // 중심이 글자 사이: abba
            int len = Math.max(odd, even);
            if (len > maxLen) {
                maxLen = len;
                start = i - (len - 1) / 2;
            }
        }
        return s.substring(start, start + maxLen);
    }

    // l, r에서 시작해 양쪽으로 넓히고, 찾은 회문의 길이를 반환
    private int expand(String s, int l, int r) {
        while (l >= 0 && r < s.length() && s.charAt(l) == s.charAt(r)) {
            l--;
            r++;
        }
        return r - l - 1; // 루프를 빠져나올 때 l, r은 회문 바깥 한 칸
    }
}
```

```mermaid
flowchart TD
  A[start = 0, maxLen = 1] --> B{i < n ?}
  B -- 예 --> C["odd = expand(i, i)<br/>even = expand(i, i+1)"]
  C --> D{"max(odd, even) > maxLen ?"}
  D -- 예 --> E["maxLen 갱신<br/>start = i - (len-1)/2"]
  D -- 아니오 --> F[i++]
  E --> F
  F --> B
  B -- 아니오 --> G["s.substring(start, start + maxLen)"]
```

**짚을 점**

- `expand(s, i, i + 1)`은 i가 마지막 글자여도 `r < s.length()` 조건에서 바로 멈춘다. 범위를 따로 신경 쓸 필요가 없다.
- `start = i - (len - 1) / 2`: 홀수 len=5면 i-2, 짝수 len=4면 중심이 (i, i+1)이라 i-1. 정수 나눗셈 하나로 두 경우가 다 맞는다.
- 홀수/짝수 중 긴 쪽 하나만 `maxLen`과 비교하고 바로 갱신하므로 3-2 같은 문제가 구조적으로 생길 수 없다.

**검증:** 2장과 같은 전수 테스트와 랜덤 30만 개 비교에서 오답 0.

## 5. 복잡도

| 방법 | 시간 | 공간 | 비고 |
|---|---|---|---|
| 브루트포스 | O(n³) | O(1) | 부분 문자열 n² 개 × 회문 검사 n |
| DP | O(n²) | O(n²) | `dp[i][j] = s[i]==s[j] && dp[i+1][j-1]`. n=1000이면 boolean 100만 칸 |
| **중심 확장** | **O(n²)** | **O(1)** | 중심 2n-1개 × 확장 최대 n. 이 문제의 실전 정답 |
| Manacher | O(n) | O(n) | 아래 참고 |

중심 확장의 최악은 `"aaaa…"`처럼 모든 중심에서 끝까지 확장될 때다. n=1000이면 약 50만 번 비교라 충분히 빠르다. DP는 시간이 같은데 메모리만 더 쓰므로 이 문제에서 고를 이유가 없다.

**참고: Manacher 알고리즘.** 이미 찾은 큰 회문 안쪽에서는 거울 위치의 반지름을 재사용해서 확장을 건너뛴다. 오른쪽 끝이 한 방향으로만 늘어나서 O(n)이 된다. 홀수/짝수를 한 번에 처리하려고 글자 사이에 `#`을 끼운다(`aba` → `#a#b#a#`). 이 문제 제약(n ≤ 1000)에서는 구현 실수 위험에 비해 얻는 게 적어서, 면접에서 "더 빠른 방법이 있다"고 언급하는 정도면 충분하다.

---

**약어 풀이**
- **LC** (LeetCode): 커밋 메시지 접두어 `[LC 5]`에 쓰는 약칭.
- **DP** (Dynamic Programming, 동적 계획법): 작은 문제의 답을 저장해 큰 문제를 푸는 방법.
- **O(n²)** (Big-O 표기법): 입력 크기에 따라 실행 시간·메모리가 늘어나는 정도.
