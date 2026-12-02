# [LeetCode 2] Add Two Numbers

```
문제: https://leetcode.com/problems/add-two-numbers/
난이도: Medium
유형: 연결 리스트(Linked List), 수학, 재귀
관련 개념: ../../data-structure/data-structures-overview.md (2-2. 연결 리스트)
풀이 일자: 2026-12-02
결과: 성공

접근:
  - 숫자가 역순으로 저장돼 있으니 맨 앞(일의 자리)부터 그대로 더하면 된다
  - 한 자리씩 더하고 올림(carry)을 다음 자리로 넘김, 결과는 dummy 노드 뒤에 이어 붙임

복잡도: 시간 O(max(n, m)), 공간 O(max(n, m)) (결과 리스트, 추가 공간은 O(1))

회고:
  - 길이가 다른 리스트, 마지막 올림까지 한 루프 조건으로 처리한 것이 핵심
```

> 관련 노트: [자료구조 한눈에 보기 · 2-2. 연결 리스트](../../data-structure/data-structures-overview.md#_2-2-연결-리스트-포인터로-이은-노드)

## 1. 문제 요약

- 음이 아닌 두 정수가 **역순** 연결 리스트로 주어진다. 노드 하나에 숫자 한 자리.
- 두 수의 합을 같은 형식(역순 연결 리스트)으로 반환.
- 제약: 노드 수 1 ~ 100, `0 <= Node.val <= 9`, 숫자 0 자체를 빼면 앞자리 0은 없다.

```
l1 = 2 → 4 → 3      (342)
l2 = 5 → 6 → 4      (465)
답 = 7 → 0 → 8      (807)
```

**왜 역순이 편한가:** 손으로 덧셈할 때처럼 일의 자리부터 더해야 올림을 넘길 수 있다. 역순이면 리스트의 머리가 곧 일의 자리라서 앞에서부터 한 번만 훑으면 된다. 정방향이면 끝까지 가야 일의 자리가 나오기 때문에 스택이나 뒤집기가 필요하다.

## 2. 내 풀이

```java
class Solution {
    public ListNode addTwoNumbers(ListNode l1, ListNode l2) {
        ListNode dummy = new ListNode(0);
        ListNode tail = dummy;
        boolean plus = false;
        while (l1 != null || l2 != null || plus) {
            int val1 = l1 != null ? l1.val : 0;
            int val2 = l2 != null ? l2.val : 0;
            int result = val1 + val2;
            if (plus) result += 1;
            plus = false;
            if (result >= 10) { plus = true; }
            tail.next = new ListNode(result % 10);
            tail = tail.next;
            l1 = l1 != null ? l1.next : null;
            l2 = l2 != null ? l2.next : null;
        }
        return dummy.next;
    }
}
```

```mermaid
flowchart TD
  A[dummy 노드, tail = dummy, 올림 없음] --> B{l1 또는 l2 남음<br/>또는 올림 있음?}
  B -- 예 --> C[없는 쪽은 0으로 보고 두 자리 + 올림]
  C --> D[result % 10 노드를 tail 뒤에 붙임<br/>result >= 10 이면 올림]
  D --> E[l1, l2 한 칸씩 전진]
  E --> B
  B -- 아니오 --> F[dummy.next 반환]
```

---

**약어 풀이**
- **LC** (LeetCode): 커밋 메시지 접두어 `[LC 2]`에 쓰는 약칭.
- **O(n)** (Big-O 표기법): 입력 크기에 따라 실행 시간·메모리가 늘어나는 정도.
