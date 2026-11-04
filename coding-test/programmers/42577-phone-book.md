# [프로그래머스 42577] 전화번호 목록

```
문제: https://school.programmers.co.kr/learn/courses/30/lessons/42577
난이도: Lv. 2
유형: 해시
관련 개념: ../../language/java-map-set.md
풀이 일자: 2026-11-03
결과: 실패 후 재풀이 (HashSet에 번호 전체를 넣고 접두어 조회로 성공)

접근:
  - "어떤 번호가 다른 번호의 접두어인가"를 묻는 문제
  - 번호 전체를 HashSet에 넣고, 각 번호의 앞부분(접두어)을 잘라서 Set에 있는지 물어본다

복잡도: 시간 O(N·L²), 공간 O(N·L)  (N = 번호 수, L = 번호 길이 ≤ 20)

회고:
  - 첫 글자/끝 글자만 보면 "접두어"를 판단할 수 없다. 접두어는 앞에서부터 여러 글자다
  - "123으로 시작하는 번호가 있나?"(전체를 훑음)가 아니라
    "12345의 앞부분 중 Set에 있는 게 있나?"(최대 19번 조회)로 방향을 뒤집는 게 핵심
```

## 1. 문제 요약

- 전화번호부 `phone_book`에서 **어떤 번호가 다른 번호의 접두어**이면 `false`, 아니면 `true`.
- 예: `["119", "97674223", "1195524421"]` → `"119"`가 `"1195524421"`의 접두어 → `false`
- 제약: 길이 1 ~ 1,000,000, 각 번호 길이 1 ~ 20, **같은 번호는 중복해서 들어 있지 않다.**

## 2. 첫 시도: 첫 글자/끝 글자 Set (실패)

번호마다 첫 글자와 끝 글자를 `char` Set에 모아서 겹치는지 보려던 코드다. 판단(`return`) 부분까지 가기 전에 막혔다.

```java
HashSet<Character> start_set = new HashSet<>();
HashSet<Character> end_set = new HashSet<>();
for (int i = 0; i<phone_book.length; i++) {
    String phone = phone_book[i];
    char firstChar = phone.charAt(0);
    char endChar = phone.charAt(phone.length() - 1);
    start_set.add(firstChar);
    endChar.add(endChar);   // ← 컴파일 에러
}
```

### 문제 1: 컴파일 에러

`endChar`는 기본형 `char`라서 `.add()` 메서드가 없다. 의도는 `end_set.add(endChar)`였다.

### 문제 2: 접근 자체가 틀렸다 (더 큰 문제)

접두어는 "앞에서부터 **여러 글자**가 같다"는 뜻이라, 한 글자만 보면 구분이 안 된다.

| 입력 | 첫 글자 | 실제 접두어? | "첫 글자가 겹치면 false"로 판단하면 |
|---|---|---|---|
| `"119"`, `"1195524421"` | 둘 다 `1` | ⭕ (`false`가 정답) | `false` ⭕ |
| `"123"`, `"145"` | 둘 다 `1` | ❌ (`true`가 정답) | `false` ❌ |

- 숫자는 `0` ~ `9` 열 개뿐이라, 번호가 11개 이상이면 첫 글자는 반드시 겹친다(비둘기집 원리). 번호가 많은 입력은 전부 `false`가 된다.
- 끝 글자는 접두어와 아무 관계가 없다.

## 3. 해결: 번호 전체를 HashSet에, 접두어로 조회

방향을 뒤집는 게 핵심이다.

| 방향 | 하는 일 | 비용 |
|---|---|---|
| ❌ "`123`으로 **시작하는** 번호가 있나?" | 다른 번호를 전부 훑어야 함 | 번호마다 O(N) → 전체 O(N²) |
| ⭕ "`12345`의 **앞부분** 중 Set에 있는 게 있나?" | `1`, `12`, `123`, `1234`만 조회 | 번호마다 최대 19번 조회 |

```mermaid
flowchart TD
  A[모든 번호를 HashSet에 넣기] --> B[번호 하나 꺼내기]
  B --> C["앞부분 substring(0, i) 만들기<br/>i = 1 ~ 길이-1"]
  C --> D{Set에 있나?}
  D -- 예 --> E[false 반환]
  D -- 아니오 --> F{남은 i 있나?}
  F -- 예 --> C
  F -- 아니오 --> G{남은 번호 있나?}
  G -- 예 --> B
  G -- 아니오 --> H[true 반환]
```

`i`를 **길이 − 1까지만** 도는 게 중요하다. 길이까지 돌면 자기 자신(`substring(0, 길이)`)이 Set에 있으니 항상 `false`가 된다.

## 4. 최종 코드 (제출한 코드)

```java
import java.util.HashSet;
import java.util.Map;
class Solution {
    public boolean solution(String[] phone_book) {
        HashSet<String> set = new HashSet<>();
        for (int i = 0; i<phone_book.length; i++) {
            set.add(phone_book[i]);
        }
        for (int k = 0; k<phone_book.length; k++) {
            String phone = phone_book[k];

            for(int i = 1; i<phone.length(); i++) {
                String str = phone.substring(0, i);
                if (set.contains(str)) return false;
            }
        }
        boolean answer = true;
        return answer;
    }
}
```

### 다듬은 버전

```java
import java.util.Arrays;
import java.util.HashSet;
import java.util.Set;

class Solution {
    public boolean solution(String[] phone_book) {
        Set<String> set = new HashSet<>(Arrays.asList(phone_book));
        for (String phone : phone_book) {
            for (int i = 1; i < phone.length(); i++) {
                if (set.contains(phone.substring(0, i))) return false;
            }
        }
        return true;
    }
}
```

### 복잡도

- Set 만들기: N번 추가, 각각 문자열 해시 계산 O(L) → O(N·L)
- 접두어 조회: 번호마다 최대 L−1개의 접두어. 그런데 `substring`은 **새 문자열을 복사**하고, 새 문자열의 `hashCode`도 처음부터 다시 계산한다. 접두어 하나에 O(L)
- **전체 시간 O(N·L²), 공간 O(N·L)**. L ≤ 20이라 L²은 최대 약 190(1 + 2 + … + 19)으로 상수지만, "O(N)"이라고 부르면 실제 비용을 숨기게 된다.

## 5. 테스트케이스

| # | phone_book | 기댓값 | 최종 코드 | 첫 글자 비교 | 확인하는 것 |
|---|---|---|---|---|---|
| 1 | ["119", "97674223", "1195524421"] | false | false | false | 기본 예제 |
| 2 | ["123", "456", "789"] | true | true | true | 기본 예제 |
| 3 | ["12", "123", "1235", "567", "88"] | false | false | false | 기본 예제 |
| 4 | ["1"] | true | true | true | 번호 1개 |
| 5 | ["123", "145"] | true | true | **false** ❌ | 첫 글자만 같고 접두어 아님 |
| 6 | ["1195524421", "119"] | false | false | false | 짧은 번호가 뒤에 있음 |
| 7 | ["12", "21"] | true | true | true | 뒤집으면 같아도 접두어 아님 |
| 8 | ["0", "01"] | false | false | false | 0으로 시작 (숫자로 바꾸면 안 되는 이유) |
| 9 | ["10", "1"] | false | false | false | 길이 1짜리 접두어 |
| 10 | ["123", "1234", "12345"] | false | false | false | 접두어가 여러 겹 |
| 11 | 20자리 번호 1,000,000개 (접두어 없음) | true | true | | 최악의 경우 시간 |

#1 ~ #11을 로컬(JDK 21)에서 돌려 최종 코드가 모두 기댓값과 일치했다. "첫 글자 비교" 열은 첫 시도의 아이디어를 "첫 글자가 겹치면 false"로 완성했다고 가정하고 따로 구현해서 돌린 결과다.

## 6. 시니어 관점 리뷰

1. **정답성 → 맞다.** 모든 번호를 먼저 Set에 넣고 나서 검사하므로, 짧은 번호가 배열 뒤쪽에 있어도(#6) 잡힌다. 넣으면서 동시에 검사하면 이 경우를 놓친다.
2. **쓰지 않는 `import java.util.Map` → 지운다.** 컴파일은 되지만, 읽는 사람이 "Map을 어디서 쓰지?" 하고 찾게 만든다. IDE의 Optimize Imports로 정리하는 습관을 들인다.
3. **`boolean answer = true; return answer;` → `return true;`.** 프로그래머스 기본 코드에 있던 변수를 그대로 둔 것이다. 값이 바뀌지 않는 변수는 의미 없는 줄이다.
4. **선언 타입과 반복문.** `HashSet<String> set`보다 `Set<String> set`이 정석이다(인터페이스로 선언). 인덱스를 쓰지 않는 반복은 for-each가 짧고 실수(`i`/`k` 혼동)가 없다. Set은 `new HashSet<>(Arrays.asList(phone_book))`으로 한 줄에 만들 수 있다. `Set.of(phone_book)`은 중복이 있으면 `IllegalArgumentException`이 나므로 입력을 믿을 수 없을 때는 쓰지 않는다.
5. **"해시니까 O(1)"을 믿으면 안 된다: 실측하면 정렬이 더 빨랐다.** 20자리 번호 100만 개(접두어 없음, 최악)로 로컬에서 3번씩 재 보니
   - HashSet 버전: **약 3.6 ~ 9초**
   - 정렬 + `startsWith` 버전: **약 0.8 ~ 1.2초**

   HashSet 버전은 접두어 1,900만 개를 `substring`으로 새로 만들고, 각각 해시를 계산하고, 그만큼 GC가 일한다. 정렬은 비교할 때 앞 몇 글자에서 대부분 끝나고 새 객체를 만들지 않는다. 시간 편차가 큰 것도 GC 때문이다. 프로그래머스 채점 데이터에서는 둘 다 통과한다. 그래도 "점근 복잡도가 낮다 = 실제로 빠르다"는 아니라는 걸 기억해 둔다.
6. **대안: 정렬 후 이웃끼리만 비교**

   ```java
   Arrays.sort(phone_book);
   for (int i = 0; i + 1 < phone_book.length; i++) {
       if (phone_book[i + 1].startsWith(phone_book[i])) return false;
   }
   return true;
   ```

   - **왜 이웃만 보면 되나:** 사전순으로 정렬하면 `a`가 `b`의 접두어일 때 `a`와 `b` 사이에 있는 문자열도 전부 `a`로 시작한다. 그래서 `a` 바로 다음 칸만 보면 된다.
   - **복잡도:** 문자열 비교 한 번이 최대 O(L)이라 정렬은 O(N log N · L). 이론상은 HashSet 버전보다 크지만, 위 5번처럼 실제로는 더 빨랐다.
   - **주의:** 반드시 **문자열**로 정렬한다. `Long.parseLong`으로 바꾸면 `"0"`과 `"01"`이 같은 0, 1이 되어 접두어 관계가 사라지고(#8), 20자리는 `long` 범위(약 9.2 × 10¹⁸, 19자리)도 넘는다.
   - 원본 배열을 정렬해서 바꾼다(부수 효과). 실무 함수라면 `phone_book.clone()`을 정렬한다.
7. **중복 번호가 들어오면 두 방법의 답이 갈린다.** 제약상 중복은 없지만, `["12", "12"]`를 넣으면 HashSet 버전은 자기 길이 미만의 접두어만 보므로 `true`, 정렬 버전은 `"12".startsWith("12")`가 참이라 `false`를 돌려준다. 실무 데이터라면 "같은 번호도 접두어로 볼 것인가"를 먼저 정해야 한다.
8. **트라이(Trie)도 정석 풀이다.** 번호를 한 글자씩 트리에 넣으며 "끝 표시가 있는 노드를 지나가는가"를 보면 O(N·L)이다. 다만 Java에서는 노드 객체가 최대 2,000만 개 생겨 메모리가 크다. 이 문제에서는 과하다.

---

**약어/용어 풀이**
- **Lv.** (Level): 프로그래머스 난이도 단계.
- **O(N·L²), O(N log N · L)** (Big-O 표기법): 입력이 늘어날 때 실행 시간이 늘어나는 정도. N은 번호 수, L은 번호 길이.
- **접두어**(prefix): 문자열의 앞부분. `"119"`는 `"1195524421"`의 접두어.
- **GC** (Garbage Collection): 더 이상 쓰지 않는 객체의 메모리를 JVM이 자동으로 회수하는 작업. 객체를 많이 만들수록 자주 돈다.
- **JVM** (Java Virtual Machine): Java 바이트코드를 실행하는 가상 머신.
- **JDK** (Java Development Kit): Java 컴파일러와 표준 라이브러리 묶음.
- **IDE** (Integrated Development Environment): IntelliJ 같은 통합 개발 환경.
- **비둘기집 원리**: 칸보다 넣을 것이 많으면 반드시 한 칸에 두 개 이상 들어간다는 원리.
- **트라이**(Trie): 문자열을 한 글자씩 트리로 저장해 접두어 검색에 특화된 자료구조.
- **부수 효과**(side effect): 함수가 반환값 말고 바깥 상태(여기선 입력 배열)를 바꾸는 것.
