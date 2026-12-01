---
title: 자료구조 한눈에 보기
category: data-structure
tags: [array, linked-list, stack, queue, deque, hash-table, tree, heap, graph, overview]
created: 2026-12-01
updated: 2026-12-01
---

# 자료구조 한눈에 보기

> **한 줄 요약:** 자료구조는 "데이터를 **메모리에 어떻게 놓느냐**"에 대한 선택이다. 놓는 방식이 정해지면 어떤 연산이 빠르고 어떤 연산이 느린지가 함께 정해진다. 공짜로 다 빠른 구조는 없다.

이 노트는 **지도**다. 각 구조를 깊게 파는 노트는 따로 쓰고 여기서 링크한다.

## 1. 왜 필요한가

같은 "숫자 100만 개"라도 무엇을 자주 하느냐에 따라 맞는 구조가 다르다.

| 자주 하는 일 | 맞는 구조 | 이유 |
|---|---|---|
| i번째 값 꺼내기 | 배열 | 주소 계산 한 번으로 끝 |
| 이 값 있어? | 해시 테이블 | key로 칸을 바로 찾음 |
| 가장 작은 값 계속 꺼내기 | 힙 | 최솟값이 항상 맨 위 |
| 범위로 찾기 (10~20 사이) | 균형 트리 / B+Tree | 정렬 상태 유지 |
| 연결 관계 따라가기 | 그래프 | 관계 자체를 저장 |

### 전체 지도

```mermaid
flowchart LR
  DS[자료구조] --> L[선형]
  DS --> N[비선형]
  L --> A[배열]
  L --> LL[연결 리스트]
  L --> SQ[스택 · 큐 · 덱]
  N --> H[해시 테이블]
  N --> T["트리<br/>BST · B+Tree · 힙"]
  N --> G[그래프]
```

> 해시 테이블은 내부가 "배열 + 버킷"이라 선형/비선형 어디에 넣을지 책마다 다르다. 분류보다 **어떤 연산이 빠른지**가 중요하다.

## 2. 핵심 동작 원리

### 2-1. 배열 / ArrayList: 붙어 있는 칸

```mermaid
flowchart TB
  a0["[0] = 10 · 주소 1000"] --- a1["[1] = 20 · 주소 1004"]
  a1 --- a2["[2] = 30 · 주소 1008"]
  a2 --- a3["[3] = 40 · 주소 1012"]
  a3 --- a4["[4] 빈칸 · 주소 1016"]
```

주소가 4씩(int 크기) **딱 붙어서** 늘어난다.

- i번째 칸 주소 = `시작 주소 + i × 칸 크기`. 그래서 **조회가 O(1)**.
- 중간에 넣거나 빼면 뒤 칸을 전부 민다. **O(n)**.
- `ArrayList`는 꽉 차면 1.5배 큰 배열을 새로 만들어 복사한다. 가끔 O(n)이지만 평균은 O(1) (분할 상환).
- 자세히: [Java ArrayList](../language/java-arraylist.md)

### 2-2. 연결 리스트: 포인터로 이은 노드

```mermaid
flowchart TB
  HEAD((head)) --> n1["10 · 주소 1000"]
  n1 -->|next| n2["20 · 주소 5020"]
  n2 -->|next| n3["30 · 주소 2048"]
  n3 -->|next| NULL((null))
```

주소가 **제각각**이다. 다음 칸은 `next`를 따라가야만 알 수 있다.

- 노드가 메모리 여기저기에 흩어져 있고 `next`로 이어진다.
- **이미 위치를 쥐고 있으면** 넣기/빼기가 O(1). 포인터만 바꾸면 된다.
- 하지만 i번째를 찾으려면 앞에서부터 따라가야 해서 **O(n)**.

> **비판적으로 보기:** 교과서는 "삽입이 잦으면 연결 리스트"라고 하지만, 현실에서는 **삽입할 위치를 찾는 데 이미 O(n)** 이 든다. 게다가 노드가 흩어져 있어 CPU 캐시를 못 탄다. 대부분의 경우 `ArrayList`가 더 빠르다. Java `LinkedList`를 쓸 이유는 거의 없다.

### 2-3. 스택 · 큐 · 덱: 넣고 빼는 방향만 다르다

**스택:** 위로 쌓고 위에서 뺀다.

```mermaid
flowchart TB
  s3["3 ← 넣고 빼는 곳 (top)"] --- s2[2] --- s1[1]
```

**큐:** 뒤로 넣고 앞에서 뺀다.

```mermaid
flowchart LR
  q1["1<br/>빼는 곳"] --- q2[2] --- q3["3<br/>넣는 곳"]
```

| 구조 | 규칙 | 쓰는 곳 |
|---|---|---|
| 스택 | 마지막에 넣은 것을 먼저 뺀다 | 함수 호출 스택, 괄호 검사, DFS, 되돌리기 |
| 큐 | 먼저 넣은 것을 먼저 뺀다 | BFS, 작업 대기열, 메시지 큐 |
| 덱 | 앞뒤 양쪽에서 넣고 뺀다 | 위 둘 다 대체, 슬라이딩 윈도우 |

**Java에서는 스택도 큐도 `ArrayDeque` 하나로 쓴다.**

```java
Deque<Integer> stack = new ArrayDeque<>();
stack.push(1); stack.pop();

Queue<int[]> queue = new ArrayDeque<>();
queue.offer(new int[]{0, 0}); queue.poll();
```

- `Stack` 클래스: `Vector`를 상속해서 모든 메서드에 불필요한 동기화가 붙어 있다. 공식 문서도 `Deque`를 쓰라고 한다.
- `LinkedList`를 큐로 쓰기: 동작은 하지만 원소마다 노드 객체가 생긴다. `ArrayDeque`는 원형 배열이라 메모리와 속도 모두 낫다.
- 예: [퍼즐 조각 채우기](../coding-test/programmers/84021-puzzle-piece-fill.md) 풀이는 `new LinkedList<>()`로 큐를 만들었다. `new ArrayDeque<>()`로 바꾸는 게 낫다. (단, `ArrayDeque`는 `null`을 넣을 수 없다.)

### 2-4. 해시 테이블: key를 칸 번호로 바꾼다

```mermaid
flowchart TB
  K1["apple"] -->|"hash % 8 = 2"| B2
  K2["melon"] -->|"hash % 8 = 2"| B2
  K3["kiwi"] -->|"hash % 8 = 5"| B5
  B2["버킷 [2]"] --> E1["apple"] --> E2["melon (충돌)"]
  B5["버킷 [5]"] --> E3["kiwi"]
```

1. key의 `hashCode()`로 버킷 번호를 계산한다.
2. 그 버킷만 보면 되니 평균 **O(1)**.
3. 다른 key가 같은 버킷에 오면 **충돌**. Java `HashMap`은 같은 버킷에 리스트로 잇는다 (체이닝).
4. Java 8+: 한 버킷의 원소가 **8개 이상**이고 테이블 크기가 **64 이상**이면 리스트를 **레드블랙 트리**로 바꾼다. 최악이 O(n) → O(log n). 6개 이하로 줄면 다시 리스트.
5. 원소 수가 `용량 × 0.75`(로드 팩터)를 넘으면 테이블을 2배로 늘리고 전부 다시 배치한다.

- 순서가 없다. 정렬된 순서가 필요하면 `TreeMap`, 넣은 순서가 필요하면 `LinkedHashMap`.
- 자세히: [Java Map과 Set](../language/java-map-set.md)

### 2-5. 트리: 계층과 정렬

**이진 탐색 트리(BST):** 왼쪽 < 부모 < 오른쪽.

```mermaid
flowchart TD
  r((50)) --> a((30))
  r --> b((70))
  a --> c((20))
  a --> d((40))
  b --> e((60))
  b --> f((80))
```

- 40을 찾으면 50 → 30 → 40. 한 번 비교할 때마다 절반을 버려서 **O(log n)**.
- 문제: 1, 2, 3, 4, 5 순서로 넣으면 한쪽으로만 자라 **사실상 연결 리스트(O(n))** 가 된다.
- 해결: **레드블랙 트리**처럼 스스로 균형을 맞추는 트리. Java `TreeMap`, `TreeSet`이 이것.

**B+Tree:** 디스크용 트리. DB 인덱스의 표준.

```mermaid
flowchart TD
  root["[ 30 | 60 ]"] --> l1["[ 10 | 20 ]"]
  root --> l2["[ 30 | 40 | 50 ]"]
  root --> l3["[ 60 | 70 ]"]
```

잎 노드는 옆으로도 이어져 있다. 한 번 시작점을 찾으면 옆으로 쭉 읽으면 된다.

```mermaid
flowchart LR
  l1["[ 10 | 20 ]"] --> l2["[ 30 | 40 | 50 ]"] --> l3["[ 60 | 70 ]"]
```

- 노드 하나에 key를 **수백 개** 넣는다 (디스크 페이지 하나 크기). 그래서 높이가 낮다. 수천만 행도 보통 3~4단계면 끝.
- 실제 데이터는 맨 아래 **잎 노드**에만 있고, 잎끼리 옆으로 이어져 있다. 그래서 `BETWEEN`, `ORDER BY` 같은 **범위 조회가 빠르다.**
- MySQL InnoDB의 기본 키(클러스터드 인덱스)와 보조 인덱스가 B+Tree다.
- 왜 디스크에 BST를 안 쓰나: 노드 하나 = 디스크 읽기 한 번이다. 이진 트리는 높이가 약 20(100만 건)이라 디스크를 20번 읽는다.
- DB 인덱스 자체(커버링 인덱스, 복합 인덱스 순서 등)는 database/에 따로 정리할 예정.

### 2-6. 힙: 최솟값(최댓값)만 빨리

**최소 힙:** 부모 ≤ 자식. 형제끼리 순서는 상관없다. 그래서 정렬된 상태는 아니다.

```mermaid
flowchart TD
  h0(("1<br/>[0]")) --> h1(("3<br/>[1]"))
  h0 --> h2(("2<br/>[2]"))
  h1 --> h3(("7<br/>[3]"))
  h1 --> h4(("4<br/>[4]"))
  h2 --> h5(("5<br/>[5]"))
```

- 트리처럼 그리지만 **실제로는 배열** `[1, 3, 2, 7, 4, 5]`에 저장한다. 포인터가 없다.
  - i번 칸의 자식: `2i + 1`, `2i + 2` / 부모: `(i - 1) / 2`
- 맨 위(최솟값) 보기 O(1), 넣기/빼기 O(log n). 배열을 통째로 힙으로 만들기는 O(n).
- Java `PriorityQueue`가 이것. 기본은 최소 힙, 최대 힙은 `new PriorityQueue<>(Comparator.reverseOrder())`.
- 예: [더 맵게](../coding-test/programmers/42626-more-spicy.md). "가장 작은 두 개를 꺼내 섞고 다시 넣기"를 반복하니 매번 정렬(O(n log n))하는 대신 힙(O(log n))을 쓴다.

### 2-7. 그래프: 관계를 저장한다

```mermaid
flowchart LR
  A((A)) --- B((B))
  A --- C((C))
  B --- D((D))
  C --- D
  D --- E((E))
```

같은 그래프를 저장하는 두 가지 방법:

| | 인접 리스트 | 인접 행렬 |
|---|---|---|
| 모양 | `A: [B, C]`, `B: [A, D]`, … | `V × V` 크기 0/1 표 |
| 메모리 | O(V + E) | O(V²) |
| A-B 연결됐나? | O(A의 이웃 수) | O(1) |
| 이웃 전부 돌기 | 이웃 수만큼 | 항상 V번 |
| 언제 | **대부분** (간선이 적은 그래프) | 정점이 적고 간선이 빽빽할 때 |

- 탐색: **BFS**(큐, 가까운 것부터, 최단 거리)와 **DFS**(스택 또는 재귀, 끝까지 파고들기).
- 2차원 격자도 그래프다. 칸 = 정점, 상하좌우 = 간선. [퍼즐 조각 채우기](../coding-test/programmers/84021-puzzle-piece-fill.md)가 격자를 BFS로 돈 예.

## 3. 트레이드오프 / 비교

### 3-1. 연산별 시간 복잡도 (평균)

| 구조 | 조회(i번째) | 검색(값) | 삽입 | 삭제 | Java 구현 |
|---|---|---|---|---|---|
| 배열 / ArrayList | O(1) | O(n) | 끝 O(1)\*, 중간 O(n) | 중간 O(n) | `ArrayList` |
| 연결 리스트 | O(n) | O(n) | 위치 알면 O(1) | 위치 알면 O(1) | `LinkedList` |
| 스택 / 큐 / 덱 | - | - | O(1)\* | O(1) | `ArrayDeque` |
| 해시 테이블 | - | O(1) | O(1)\* | O(1) | `HashMap`, `HashSet` |
| 균형 BST | - | O(log n) | O(log n) | O(log n) | `TreeMap`, `TreeSet` |
| 힙 | 최솟값 O(1) | O(n) | O(log n) | 최솟값 O(log n) | `PriorityQueue` |

\* 분할 상환. 가끔 배열을 키우느라 O(n)이 걸린다.

### 3-2. 고르는 순서

```mermaid
flowchart TD
  Q1{"key로 찾나?"} -->|예| HM["HashMap<br/>정렬 필요 시 TreeMap"]
  Q1 -->|아니오| Q3{"최솟값만<br/>반복해서 꺼내나?"}
  Q3 -->|예| PQ[PriorityQueue]
  Q3 -->|아니오| Q4{"앞·뒤에서만<br/>넣고 빼나?"}
  Q4 -->|예| AD[ArrayDeque]
  Q4 -->|아니오| AL["ArrayList (기본값)"]
```

### 3-3. Big-O가 말해 주지 않는 것

시니어 관점에서 Big-O만 보고 고르면 틀리는 지점:

1. **상수항.** O(1)인 해시 조회도 `hashCode()` 계산, `equals()` 비교, 박싱 비용이 있다. 원소가 수십 개면 배열을 그냥 훑는 O(n)이 더 빠를 수 있다.
2. **메모리 지역성.** CPU는 메모리를 64바이트 단위(캐시 라인)로 가져온다. 배열은 한 번 읽을 때 옆 칸까지 딸려 오고, 연결 리스트는 노드마다 캐시 미스가 난다. 같은 O(n) 순회라도 몇 배씩 차이 난다.
3. **객체 오버헤드.** Java에서 `Integer` 하나는 약 16바이트, `LinkedList` 노드는 약 24바이트가 추가로 붙는다. `int[]`는 칸당 4바이트. 데이터가 크면 `int[]`나 기본형 전용 컬렉션을 고려한다.
4. **최악의 경우.** 해시 테이블 O(1)은 "평균"이다. 나쁜 `hashCode()`나 일부러 충돌을 노린 입력이 들어오면 무너진다. Java 8의 트리화는 이것에 대한 방어다.
5. **동시성.** 위 Java 구현체는 전부 스레드 안전하지 않다. 여러 스레드가 쓰면 `ConcurrentHashMap`, `ConcurrentLinkedQueue`, `BlockingQueue` 계열을 쓴다.

## 4. 실무에서는

- **기본값은 `ArrayList`와 `HashMap`.** 다른 구조는 이유가 있을 때 고른다. 이유를 말할 수 없으면 기본값이 맞다.
- **`Stack`, `Vector`, `Hashtable`은 쓰지 않는다.** 전부 Java 1.0 시절 클래스이고 대체재가 있다 (`ArrayDeque`, `ArrayList`, `HashMap`/`ConcurrentHashMap`).
- **크기를 알면 미리 잡는다.** `new ArrayList<>(n)`, `HashMap.newHashMap(n)` (Java 19+). 확장과 재배치를 줄인다.
- **코딩테스트 패턴:**
  - "가장 작은/큰 것을 반복해서" → `PriorityQueue`
  - "최단 거리", "몇 번 만에" → BFS + `ArrayDeque`
  - "있는지 확인", "개수 세기" → `HashSet`, `HashMap`
  - "정렬된 상태에서 이웃 찾기" → `TreeMap.floorKey()`, `ceilingKey()`
- **DB 인덱스가 B+Tree라는 사실에서 나오는 결론:** 인덱스가 있어도 `LIKE '%abc'`(앞이 와일드카드)나 컬럼에 함수를 씌운 조건은 정렬 순서를 못 써서 인덱스를 못 탄다.

## 5. 스스로 답해보기

- [ ] Q1. 배열은 i번째 조회가 O(1)인데 연결 리스트는 왜 O(n)인가? 메모리 배치로 설명하라.
- [ ] Q2. "삽입·삭제가 잦으면 연결 리스트"라는 말은 왜 실무에서 대부분 틀리는가?
- [ ] Q3. Java에서 스택이 필요할 때 `Stack` 대신 무엇을 쓰고, 그 이유는?
- [ ] Q4. 해시 충돌이 일어나면 Java `HashMap`은 어떻게 처리하는가? Java 8에서 무엇이 바뀌었나?
- [ ] Q5. BST가 O(n)으로 나빠지는 입력은? 이를 막는 방법은?
- [ ] Q6. DB 인덱스는 왜 이진 트리가 아니라 B+Tree를 쓰는가?
- [ ] Q7. 힙은 트리인데 왜 배열에 저장할 수 있는가? 부모·자식 인덱스 공식은?
- [ ] Q8. 인접 리스트와 인접 행렬 중 어느 것을 언제 쓰는가?

## 참고

- [Java SE 21 API: `ArrayDeque`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayDeque.html) (스택·큐로 `Stack`, `LinkedList`보다 빠르다는 문구)
- [Java SE 21 API: `Stack`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Stack.html) (`Deque` 사용 권장)
- [OpenJDK `HashMap.java` 소스](https://github.com/openjdk/jdk/blob/master/src/java.base/share/classes/java/util/HashMap.java) (`TREEIFY_THRESHOLD = 8`, `MIN_TREEIFY_CAPACITY = 64`)
- [MySQL 8.4 Reference: The Physical Structure of an InnoDB Index](https://dev.mysql.com/doc/refman/8.4/en/innodb-physical-structure.html)
- Cormen 외, *Introduction to Algorithms* (CLRS) 10~13장, 18장(B-Tree), 22장(그래프)

---

**약어/용어 풀이**

- **O(1), O(log n), O(n)** (Big-O 표기법): 데이터가 늘어날 때 연산 시간이 얼마나 늘어나는지 나타내는 표기
- **분할 상환**(amortized): 가끔 비싼 연산이 있어도 전체를 평균 내면 싸다는 분석 방법
- **LIFO** (Last In, First Out): 마지막에 넣은 것을 먼저 꺼냄. 스택
- **FIFO** (First In, First Out): 먼저 넣은 것을 먼저 꺼냄. 큐
- **덱**(Deque, Double-Ended Queue): 앞뒤 양쪽에서 넣고 뺄 수 있는 큐
- **BST** (Binary Search Tree, 이진 탐색 트리): 왼쪽 < 부모 < 오른쪽 규칙을 지키는 이진 트리
- **레드블랙 트리**(Red-Black Tree): 노드에 색을 칠해 높이를 O(log n)으로 유지하는 균형 BST
- **B+Tree**: 노드 하나에 key를 많이 담고, 데이터는 잎에만 두며 잎끼리 이어 놓은 트리. DB·파일 시스템 인덱스에 쓰임
- **InnoDB**: MySQL의 기본 스토리지 엔진
- **클러스터드 인덱스**(clustered index): 테이블 데이터 자체가 인덱스 순서대로 저장되는 인덱스. InnoDB에서는 기본 키
- **로드 팩터**(load factor): 테이블이 얼마나 차면 크기를 늘릴지 정하는 비율. HashMap 기본값 0.75
- **해시 충돌**(hash collision): 서로 다른 key가 같은 버킷에 배정되는 것
- **체이닝**(chaining): 충돌한 원소를 같은 버킷에 리스트로 이어 붙이는 충돌 처리 방법
- **V, E** (Vertex, Edge): 그래프의 정점 수, 간선 수
- **BFS** (Breadth-First Search, 너비 우선 탐색): 가까운 정점부터 차례로 넓혀 가는 탐색. 큐를 씀
- **DFS** (Depth-First Search, 깊이 우선 탐색): 한 방향으로 끝까지 들어갔다가 되돌아오는 탐색. 스택이나 재귀를 씀
- **CPU 캐시 / 캐시 라인**(cache line): CPU 옆의 작고 빠른 메모리. 메인 메모리에서 보통 64바이트씩 묶어서 가져옴
- **캐시 미스**(cache miss): 필요한 데이터가 캐시에 없어 느린 메인 메모리까지 가야 하는 상황
- **박싱**(boxing): `int` 같은 기본형을 `Integer` 객체로 감싸는 것
- **CLRS**: 저자 4명(Cormen, Leiserson, Rivest, Stein)의 앞글자. 알고리즘 교과서의 표준
