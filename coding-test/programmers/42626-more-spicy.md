# [프로그래머스 42626] 더 맵게

```
문제: https://school.programmers.co.kr/learn/courses/30/lessons/42626
난이도: Lv. 2
유형: 힙(Heap), 우선순위 큐
관련 개념: ../../data-structure/ (힙 노트 작성 시 링크)
풀이 일자: 2026-11-01
결과: 실패 후 재풀이 (PriorityQueue로 성공)

접근:
  - "남은 것 중 가장 작은 두 개"를 반복해서 꺼내고, 섞은 값을 다시 넣는 문제
  - 최솟값을 넣고 빼는 게 O(log n)인 자료구조 = 최소 힙(PriorityQueue)

복잡도: 시간 O(n log n), 공간 O(n)

회고:
  - 한 번 정렬하고 끝내면 "섞은 값이 들어간 뒤의 순서"가 깨진다
  - 매번 최솟값이 바뀌는 문제는 정렬이 아니라 힙을 먼저 떠올리기
```

## 1. 문제 요약

- 모든 음식의 스코빌 지수를 `K` 이상으로 만들고 싶다.
- 섞는 식: `가장 작은 값 + 두 번째로 작은 값 × 2`
- 최소 섞기 횟수를 반환. 불가능하면 `-1`.
- 제약: `scoville` 길이 2 ~ 1,000,000, 원소 0 ~ 1,000,000, `K` 0 ~ 1,000,000,000

## 2. 첫 시도: 한 번 정렬 후 순서대로 섞기 (실패)

```java
import java.util.Arrays;
class Solution {
    public int solution(int[] scoville, int K) {
        int answer = 0;
        Arrays.sort(scoville);

        for (int i = 0; i < scoville.length; i++) {
            if (i == scoville.length - 1) {
                if (scoville[i] >= K) return answer;
                else return -1;
            }
            int firstVal, secondVal;
            if (scoville[i] < scoville[i + 1]) {
                firstVal = scoville[i];
                secondVal = scoville[i + 1];
            } else {
                firstVal = scoville[i + 1];
                secondVal = scoville[i];
            }
            if (firstVal >= K && secondVal >= K) return answer;

            int result = firstVal + secondVal * 2;
            scoville[i + 1] = result;   // ← 섞은 값을 옆 칸에 넣고 재정렬하지 않음
            answer++;
        }
        return -1;
    }
}
```

런타임 에러는 없었지만 테스트가 대부분 실패했다.

### 원인

섞은 값을 `scoville[i + 1]`에 넣은 뒤 **다시 정렬하지 않았다.** 그래서 다음 단계에서 "남은 것 중 가장 작은 두 개"가 아니라 **"방금 섞은 값 + 그 옆 칸"**을 섞게 된다. 섞은 값이 항상 다음 섞기에 끼어들어 체인처럼 이어진다.

### 반례: `[1, 1, 2, 2]`, K = 3 → 정답 2

```
정답 흐름:  [1,1,2,2] → 1+1×2=3 → [2,2,3] → 2+2×2=6 → [3,6]   → 2번
내 코드:    i=0: 1,1 섞음 → [1,3,2,2]
           i=1: 2,3 섞음 → 2+3×2=8 → [1,3,8,2]   ← 2,2를 섞었어야 함
           i=2: 2,8 섞음 → 2+8×2=18
           → 3 반환 ❌
```

예제 케이스는 우연히 순서가 맞아서 통과했던 것.

### 매번 다시 정렬하면?

정답은 나오지만 섞을 때마다 O(n log n) 정렬 → 전체 O(n² log n). n = 1,000,000이면 효율성 테스트에서 시간 초과.

## 3. 해결: PriorityQueue (최소 힙)

**PriorityQueue는 넣은 순서와 상관없이 항상 가장 작은 값부터 꺼내 주는 큐**다.

| 메서드 | 하는 일 | 시간 |
|---|---|---|
| `offer(x)` / `add(x)` | 넣기 | O(log n) |
| `poll()` | 최솟값 꺼내기 (비었으면 `null`) | O(log n) |
| `peek()` | 최솟값 보기 | O(1) |
| `size()`, `isEmpty()` | 크기, 비었는지 | O(1) |

내부는 배열로 만든 **완전 이진 트리**이고 "부모 ≤ 자식" 규칙 하나만 지킨다. 그래서 루트는 항상 최솟값이고, 넣거나 뺄 때 트리 높이(log n)만큼만 자리를 바꾼다. **전체를 정렬해 두지 않는다**는 게 핵심이다.

```mermaid
flowchart TD
  A[모든 값을 힙에 넣기] --> B{peek < K 이고 size > 1?}
  B -- 예 --> C[poll 두 번: a, b]
  C --> D[a + b×2 를 offer, answer++]
  D --> B
  B -- 아니오 --> E{peek >= K?}
  E -- 예 --> F[answer 반환]
  E -- 아니오 --> G[-1 반환]
```

이 구조를 쓰면 첫 시도의 `firstVal`/`secondVal` 비교도 필요 없다. 꺼내는 순서가 항상 작은 것부터라서 **맨 앞이 K 이상인지만** 보면 된다.

## 4. 최종 코드

```java
import java.util.PriorityQueue;
class Solution {
    public int solution(int[] scoville, int K) {
        int answer = 0;

        PriorityQueue<Integer> priQueue = new PriorityQueue<>();
        for (int i = 0; i < scoville.length; i++) {
            priQueue.add(scoville[i]);
        }

        while (priQueue.peek() < K && priQueue.size() > 1) {
            int firstLow = priQueue.poll();
            int secondLow = priQueue.poll();

            priQueue.add(firstLow + secondLow * 2);
            answer++;
        }

        return priQueue.peek() >= K ? answer : -1;
    }
}
```

### 복잡도

- 힙 만들기: n번 `add` → O(n log n)
- 섞기: 한 번 섞을 때마다 원소가 1개 줄어서 최대 n−1번, 각각 O(log n) → O(n log n)
- **전체 시간 O(n log n), 공간 O(n)**

## 5. 테스트케이스

| # | scoville | K | 기댓값 | 확인하는 것 |
|---|---|---|---|---|
| 1 | [1, 2, 3, 9, 10, 12] | 7 | 2 | 기본 예제 |
| 2 | [7, 8, 9] | 7 | 0 | 처음부터 모두 K 이상 |
| 3 | [3, 1] | 7 | 1 | 정렬 안 된 입력. 1 + 3×2 = 7 |
| 4 | [1, 2] | 5 | 1 | 마지막 한 번에 딱 K (`>=`) |
| 5 | [1, 2] | 6 | -1 | 하나 남았는데 K 미만 |
| 6 | [1] | 2 | -1 | 섞을 수 없음 (실제 제약상 길이 ≥ 2) |
| 7 | [0, 0, 0] | 1 | -1 | 섞어도 계속 0 |
| 8 | [0, 0] | 0 | 0 | K = 0 |
| 9 | [1, 1, 1, 1] | 4 | 3 | 섞은 값끼리 다시 섞음 |
| 10 | [1, 1, 2, 2] | 3 | 2 | 첫 시도의 반례 |
| 11 | 길이 1,000,000 | 1e9 | 시간 안에 | 효율성 |

최종 코드로 #1 ~ #11을 로컬에서 돌려 모두 기댓값과 일치했다 (#11은 약 0.3초).

## 6. 시니어 관점 리뷰

1. **빈 큐 `peek()` → 안전.** 제약상 길이 ≥ 2이고, 루프는 `size() > 1`일 때만 두 개를 꺼낸 뒤 하나를 다시 넣으므로 큐에는 항상 1개 이상 남는다. 단 `while` 조건 순서가 `peek() < K`가 먼저라, 빈 배열이 들어오면 `null` 언박싱으로 NPE가 난다. 제약 밖 입력까지 막으려면 `size() > 1`을 앞에 두는 편이 읽기에도 명확하다.
2. **int 오버플로 → 실제로 터진다.** 섞은 값의 상한은 `a + 2b`이고 `a, b < K ≤ 10⁹`이면 최대 약 3×10⁹로 `int` 최댓값(약 2.1×10⁹)을 넘는다. 원소 100만 개를 모두 1,000,000, K = 10⁹로 돌려 보니 `int` 버전은 **999,027**, `long` 버전은 **992,188**로 결과가 달랐다. 넘친 값이 음수가 되어 힙의 맨 앞으로 오기 때문이다. 프로그래머스 채점 데이터에는 이 경우가 없어서 통과하지만, 제약 기준으로는 `PriorityQueue<Long>`이 맞다.
3. **(선택) 힙 생성 O(n).** 컬렉션을 생성자에 넘기면 heapify로 O(n)에 만든다. 전체 복잡도는 섞기 때문에 여전히 O(n log n)이라 차이는 상수 수준이다.
   ```java
   PriorityQueue<Long> pq = new PriorityQueue<>(
       Arrays.stream(scoville).asLongStream().boxed().collect(Collectors.toList()));
   ```
4. **`for`/`println`으로 힙 순회 주의.** 힙 배열 순서 그대로 나오고 정렬 순서가 아니다. 정렬 순서는 `poll()`로 꺼낼 때만 보장된다.

---

**약어 풀이**
- **NPE** (NullPointerException): `null`인 값을 쓰려 할 때 나는 예외.
- **O(n log n)** (Big-O 표기법): 입력 크기 n에 대한 실행 시간의 증가 정도. log n은 100만 개여도 약 20.
- **Lv.** (Level): 프로그래머스 난이도 단계.
