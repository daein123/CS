---
title: Java ArrayList
category: language
tags: [java, collections, list, arraylist, dynamic-array, amortized-analysis]
created: 2026-11-01
updated: 2026-11-01
---

# Java ArrayList

> **한 줄 요약:** `ArrayList`는 **크기가 고정된 배열(`Object[]`)을 꽉 차면 1.5배 큰 배열로 옮겨 담는 방식**으로 "늘어나는 배열"을 흉내 낸 `List` 구현체다. 인덱스 접근은 O(1), 끝에 추가는 분할 상환 O(1), 중간 삽입·삭제는 O(n)이다.

## 1. 왜 필요한가

- Java 배열(`int[]`, `String[]`)은 만들 때 크기가 **고정**된다. 몇 개가 들어올지 모르면 쓸 수 없다.
- 그렇다고 넉넉하게 크게 잡으면 메모리를 낭비하고, 작게 잡으면 넘친다.
- `ArrayList`는 "**배열의 빠른 인덱스 접근**은 유지하면서 **크기는 알아서 늘려 주는**" 자료구조, 즉 **동적 배열**(dynamic array)이다. C++의 `std::vector`, Python의 `list`도 같은 개념이다.

## 2. 핵심 동작 원리

### 2-1. 계층 구조

```mermaid
classDiagram
  Collection <|-- List
  SequencedCollection <|-- List
  List <|.. ArrayList
  List <|.. LinkedList
  List <|.. CopyOnWriteArrayList
  List <|.. Vector
  RandomAccess <|.. ArrayList
  class Collection { <<interface>> }
  class SequencedCollection { <<interface>> }
  class List { <<interface>> }
  class RandomAccess { <<marker interface>> }
```

- `List`는 인터페이스(규칙), `ArrayList`는 구현 클래스다. 선언은 `List<String> list = new ArrayList<>();`처럼 **왼쪽을 인터페이스로** 둔다.
- `RandomAccess`는 메서드가 없는 **표시용 인터페이스**다. "인덱스 접근이 O(1)이니 `get(i)`로 돌아도 된다"는 뜻이라, `Collections`의 일부 알고리즘이 이걸 보고 방식을 바꾼다. `LinkedList`에는 없다.

### 2-2. 내부 구조: size와 capacity는 다르다

```java
// OpenJDK ArrayList 핵심 필드 (단순화)
transient Object[] elementData;  // 실제 저장소
private int size;                // 들어 있는 원소 수
```

| 용어 | 뜻 | 확인 방법 |
|---|---|---|
| **size** | 실제로 들어 있는 원소 수 | `list.size()` |
| **capacity** | 내부 배열 길이 (넣을 수 있는 칸 수) | 공개 API 없음 |

- 제네릭은 컴파일 후 타입 정보가 지워져서(**타입 소거**) `new E[]`를 만들 수 없다. 그래서 내부는 `Object[]`이고, `get`할 때 형변환한다.
- `new ArrayList<>()`는 처음에 **길이 0인 빈 배열**을 가리키고, **첫 `add` 때 capacity 10**으로 만든다(Java 7u40+의 지연 할당).
- `new ArrayList<>(100)`은 capacity만 100이고 **size는 0**이다.

```java
List<Integer> list = new ArrayList<>(10);
list.set(0, 1);   // IndexOutOfBoundsException: size가 0이라 0번 칸이 "없음"
list.add(1);      // OK
```

### 2-3. 꽉 차면: 1.5배 확장

```mermaid
flowchart LR
  A["add(e)"] --> B{"size == capacity?"}
  B -- 아니오 --> D["elementData[size++] = e  (O(1))"]
  B -- 예 --> C["새 배열 = 기존 × 1.5<br/>Arrays.copyOf로 전부 복사 (O(n))"]
  C --> D
```

```java
// grow()의 핵심 (JDK 17 기준 단순화)
int newCapacity = oldCapacity + (oldCapacity >> 1);   // 1.5배
elementData = Arrays.copyOf(elementData, newCapacity);
```

- capacity는 10 → 15 → 22 → 33 → 49 → 73 … 으로 늘어난다.
- **자동으로 줄어들지는 않는다.** 100만 개를 넣었다 다 지워도 내부 배열은 100만 칸 그대로다. 줄이려면 `trimToSize()`를 부른다.
- 최대 크기는 대략 `Integer.MAX_VALUE - 8`이다(JVM이 배열 앞에 헤더를 두기 때문). 넘으면 `OutOfMemoryError`.

### 2-4. 분할 상환 분석: 가끔 O(n)인데 왜 O(1)이라 하나

복사가 일어나는 `add`는 O(n)이지만, **드물게** 일어난다. n개를 넣는 **전체 비용**을 보면:

- 원소 자체를 쓰는 비용: n
- 복사 비용: 마지막 확장에서 최대 n, 그 전은 n/1.5, n/1.5², … → 등비급수 합 ≈ **3n**
- 합계 ≈ 4n → 원소 하나당 **상수**. 이것을 **분할 상환(amortized) O(1)**이라 한다.

핵심은 **곱해서 늘린다**는 점이다. 만약 "10칸씩 더하기"로 늘리면 복사 비용이 10 + 20 + 30 + … ≈ n²/20이 되어 원소당 O(n)이 된다.

**왜 2배가 아니라 1.5배인가 (트레이드오프)**

| 배율 | 장점 | 단점 | 사용 예 |
|---|---|---|---|
| 2배 | 복사 횟수 적음 | 최대 절반이 빈 칸, 이전에 쓰던 메모리를 재사용하기 어려움 | GCC `std::vector` |
| 1.5배 | 낭비 적음, 해제된 이전 블록들 합이 새 크기를 넘을 수 있어 재사용 가능 | 복사 횟수 조금 더 많음 | Java `ArrayList`, MSVC `std::vector` |
| ~1.125배 + 상수 | 메모리 절약 | 복사 잦음 | CPython `list` |

정답은 없고, "얼마나 자주 복사할지 vs 얼마나 비워 둘지"의 선택이다. Java는 `Vector`(2배)에서 `ArrayList`(1.5배)로 오며 메모리 쪽을 택했다.

### 2-5. 중간 삽입·삭제: 뒤를 전부 민다

```java
list.add(1, "X");   // [A, B, C] → [A, X, B, C]: B, C가 한 칸씩 뒤로
list.remove(1);     // [A, X, B, C] → [A, B, C]: B, C가 한 칸씩 앞으로
```

- 내부적으로 `System.arraycopy`로 i 뒤의 원소를 한 칸씩 옮긴다. 옮기는 개수가 n - i라서 **O(n)**이다. **맨 앞**이 가장 느리고 **맨 끝**은 O(1)이다.
- 삭제 후 마지막 칸은 `elementData[--size] = null`로 비운다. 이걸 안 하면 이미 지운 객체를 배열이 계속 붙잡아 **GC가 못 치우는 메모리 누수**가 된다.
- `System.arraycopy`는 네이티브 메모리 복사라 루프보다 훨씬 빠르다. 그래서 "중간 삽입은 무조건 LinkedList"는 실제로는 틀린 경우가 많다(3-2 참고).

### 2-6. fail-fast와 modCount

```java
for (String s : list) {
    if (s.equals("B")) list.remove(s);   // ConcurrentModificationException
}
```

1. `ArrayList`는 구조가 바뀔 때(add, remove, clear, sort 등)마다 `modCount`를 1씩 올린다. `set`은 구조 변경이 아니라 올리지 않는다.
2. for-each는 `Iterator`를 쓰고, Iterator는 만들 때의 modCount를 `expectedModCount`로 기억한다.
3. `next()` 때 둘이 다르면 "누가 몰래 고쳤다"고 보고 즉시 **CME**를 던진다. 이것이 **fail-fast**다.

주의할 점

- 이름은 Concurrent지만 **단일 스레드에서도** 난다. 위 코드가 그 예다.
- fail-fast는 **최선을 다할 뿐 보장하지 않는다.** 예를 들어 **끝에서 두 번째** 원소를 지우면 `hasNext()`가 `cursor == size`로 false가 되어 예외 없이 루프가 끝나고, 마지막 원소는 검사되지 않는다. "예외가 안 났으니 맞다"고 믿으면 안 된다.
- 멀티스레드 동기화 수단이 아니라 **버그 탐지 장치**로 이해해야 한다.

## 3. 트레이드오프 / 비교

### 3-1. 연산별 시간 복잡도

| 연산 | 시간 | 이유 |
|---|---|---|
| `get(i)`, `set(i, e)` | **O(1)** | 주소 = 시작 + i × 칸 크기 |
| `add(e)` (끝에 추가) | **분할 상환 O(1)**, 확장 시 O(n) | 2-4 |
| `add(i, e)`, `remove(i)` | **O(n - i)** | 뒤를 밀거나 당김 |
| `removeLast()` (Java 21+) | O(1) | 옮길 원소 없음 |
| `removeFirst()` (Java 21+) | **O(n)** | 전부 당김. 큐로 쓰면 안 되는 이유 |
| `contains`, `indexOf`, `remove(Object)` | O(n) | 처음부터 `equals`로 비교 |
| `removeIf(조건)` | O(n) | 지울 위치를 먼저 표시하고 **한 번에** 당김 |
| `sort` | O(n log n) | 내부 배열에 `Arrays.sort`(TimSort, 안정 정렬) |
| `clear()` | O(n) | 참조를 null로 지움. capacity는 그대로 |

### 3-2. List 구현체 고르기

| 구현체 | 내부 | 스레드 안전 | 언제 쓰나 |
|---|---|---|---|
| **`ArrayList`** | 동적 배열 | X | **기본값.** 대부분 이것 |
| `LinkedList` | 이중 연결 리스트 | X | 거의 안 씀 (아래 설명) |
| `ArrayDeque` (List 아님) | 원형 배열 | X | **큐, 스택, 덱.** 앞뒤 추가·삭제 O(1) |
| `CopyOnWriteArrayList` | 쓸 때마다 배열 통째 복사 | O | 읽기가 압도적으로 많고 쓰기가 드문 경우 (리스너 목록) |
| `Collections.synchronizedList(...)` | 메서드마다 락 | O (순회는 직접 동기화) | 레거시 호환 |
| `Vector`, `Stack` | 동기화된 동적 배열 (2배 확장) | O | **쓰지 않음.** 레거시 |

**LinkedList가 이론과 달리 실전에서 지는 이유**

- "중간 삽입 O(1)"은 **이미 그 노드를 들고 있을 때** 얘기다. `add(i, e)`는 i까지 찾아가는 데 O(n)이 든다.
- 노드마다 객체 헤더 + prev/next 참조가 붙어 원소당 메모리가 수 배다.
- 노드가 힙 여기저기 흩어져 **캐시 지역성**이 나쁘다. 배열은 연속된 메모리라 CPU가 다음 데이터를 미리 읽어 온다(prefetch). 그래서 같은 O(n)이라도 `ArrayList`의 arraycopy가 훨씬 빠르다.
- 앞뒤 추가·삭제가 필요하면 `ArrayDeque`가 더 빠르고 가볍다.

### 3-3. 만드는 방법에 따라 성질이 다르다

| 생성 | 크기 변경 (add/remove) | 값 변경 (set) | null | 원본 배열과 연결 |
|---|---|---|---|---|
| `new ArrayList<>()` | O | O | O | - |
| `Arrays.asList(arr)` | **X** (UOE) | O | O | **연결됨** (set하면 원본 배열도 바뀜) |
| `List.of(...)` (Java 9+) | X | X | **X** (NPE, `contains(null)`도 NPE) | - |
| `stream.toList()` (Java 16+) | X | X | O | - |
| `Collectors.toList()` | 명세상 보장 없음 (현재 구현은 ArrayList) | | | - |

- 수정 가능한 리스트가 필요하면 `new ArrayList<>(List.of(...))`처럼 감싼다.
- `Arrays.asList(int[])`는 `List<int[]>`(원소 1개)가 된다. 기본형 배열은 `Arrays.stream(arr).boxed().toList()`를 쓴다.

### 3-4. 기본형을 담을 때의 비용 (박싱)

- `ArrayList<int>`는 안 된다. 제네릭은 객체만 받으므로 `ArrayList<Integer>`가 되고, 값마다 `Integer` 객체가 생긴다(**박싱**).
- `int[]`는 원소당 4바이트가 연속으로 놓이지만, `ArrayList<Integer>`는 **참조(보통 4바이트) + Integer 객체(약 16바이트)**이고 객체들은 흩어져 있다. 메모리 4~5배, 캐시 효율도 나쁘다.
- 크기를 알고 수가 많은 코딩테스트·성능 구간에서는 `int[]`가 낫다. Valhalla 프로젝트가 이 문제를 언어 차원에서 해결하려는 중이다.

## 4. 실무에서는

### 4-1. 자주 쓰는 메서드

```java
List<String> list = new ArrayList<>();

list.add("A");                  // 끝에 추가
list.add(0, "Z");               // 0번에 끼워 넣기 (O(n))
list.addAll(List.of("B", "C")); // 여러 개 추가
list.get(0);                    // 읽기
list.set(0, "Y");               // 바꾸기. 이전 값을 돌려줌
list.size();                    // 개수 (length 아님)
list.isEmpty();
list.contains("A");             // O(n)
list.indexOf("A");              // 없으면 -1
list.getFirst(); list.getLast();// Java 21+. 빈 리스트면 NoSuchElementException
list.reversed();                // Java 21+. 뒤집힌 "뷰" (복사 아님)
list.sort(Comparator.naturalOrder());
String[] arr = list.toArray(new String[0]);  // 배열로. 크기 0 배열을 넘기는 게 현재 권장
```

### 4-2. 함정: remove(int) vs remove(Object)

```java
List<Integer> nums = new ArrayList<>(List.of(10, 20, 30));
nums.remove(1);                    // 인덱스 1 삭제 → [10, 30]
nums.remove(Integer.valueOf(30));  // 값 30 삭제 → [10]
```

`int`를 넘기면 오버로딩에서 **박싱보다 정확한 타입 일치가 우선**이라 `remove(int index)`가 불린다. 값으로 지우려면 `Integer.valueOf`로 감싼다.

### 4-3. 함정: 순회 중 삭제

```java
// [2, 4, 5]에서 짝수를 지우려 함
for (int i = 0; i < list.size(); i++)
    if (list.get(i) % 2 == 0) list.remove(i);
// i=0에서 2를 지움 → 4가 0번으로 당겨짐 → i=1로 넘어가 4를 못 봄. 결과 [4, 5]
```

해결 (아래로 갈수록 권장)

1. 지운 뒤 `i--`
2. **뒤에서부터** 돌기: `for (int i = list.size() - 1; i >= 0; i--)`
3. `Iterator`의 `it.remove()`
4. **`list.removeIf(x -> x % 2 == 0);`**: 한 번에 O(n). 1~3은 지울 때마다 당겨서 최악 O(n²)이다.

### 4-4. 함정: subList는 복사가 아니라 뷰

```java
List<Integer> sub = list.subList(0, 3);
sub.clear();        // 원본 list에서도 0~2번이 지워짐
list.add(99);       // 원본을 구조 변경하면
sub.size();         // 이후 sub를 쓰는 순간 CME
```

독립된 리스트가 필요하면 `new ArrayList<>(list.subList(0, 3))`로 복사한다.

### 4-5. 성능 팁

- 크기를 대략 알면 `new ArrayList<>(n)`이나 `ensureCapacity(n)`으로 **확장 복사를 줄인다.** 100만 개를 넣으면 기본 생성자는 약 30번 확장한다.
- 큰 리스트를 비우고 오래 들고 있을 거면 `trimToSize()` 하거나 새로 만든다.
- 큐처럼 앞에서 꺼내는 용도(`remove(0)`, `removeFirst()`)라면 `ArrayDeque`로 바꾼다. BFS에서 `ArrayList`를 큐로 쓰면 O(n²)이 된다.
- `Integer` 비교는 `==`가 아니라 `equals`. -128~127 밖에서는 `==`가 false가 될 수 있다.

### 4-6. 멀티스레드

- `ArrayList`는 스레드 안전하지 않다. 두 스레드가 동시에 `add`하면 `size++`가 겹쳐 **값이 사라지거나**, 확장 중 끼어들어 `ArrayIndexOutOfBoundsException`이 날 수 있다.
- 공유가 필요하면: 읽기 위주 → `CopyOnWriteArrayList`, 그 외 → 락을 직접 걸거나 `Collections.synchronizedList`. 단, `synchronizedList`도 **순회는 `synchronized (list) { ... }`로 직접 감싸야** 한다.
- 더 나은 방법은 공유하지 않는 것이다. 스레드마다 따로 모은 뒤 합치거나, 불변 리스트(`List.copyOf`)를 넘긴다.

## 5. 스스로 답해보기

- [ ] Q1. ArrayList의 size와 capacity는 어떻게 다른가? `new ArrayList<>(10)` 직후 `set(0, x)`는 왜 실패하는가?
- [ ] Q2. 끝에 추가하는 `add`가 가끔 O(n)인데도 O(1)이라고 하는 이유는? 10칸씩 더하는 방식이면 어떻게 되는가?
- [ ] Q3. 확장 배율을 2배가 아닌 1.5배로 했을 때의 장단점은?
- [ ] Q4. `remove` 후 마지막 칸을 null로 바꾸는 이유는?
- [ ] Q5. fail-fast란? 단일 스레드에서 CME가 나는 예와, 예외 없이 잘못 동작하는 예를 들어 보라.
- [ ] Q6. 중간 삽입이 많을 때 LinkedList가 ArrayList보다 빠르지 않은 경우가 많은 이유는?
- [ ] Q7. `Arrays.asList`, `List.of`, `stream.toList()`의 차이는?
- [ ] Q8. `List<Integer>`에서 `remove(1)`은 무엇을 지우는가?

## 참고

- [Java SE 21 API: ArrayList](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayList.html)
- [Java SE 21 API: List](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html)
- [OpenJDK 소스: ArrayList.java](https://github.com/openjdk/jdk/blob/master/src/java.base/share/classes/java/util/ArrayList.java)
- [JEP 431: Sequenced Collections](https://openjdk.org/jeps/431)
- [Project Valhalla](https://openjdk.org/projects/valhalla/)
- 관련 노트: [Java Map](./java-map.md), [Java Set](./java-set.md)

---

**약어/용어 풀이**

- **O(1), O(n), O(n log n)** (Big-O 표기법): 데이터가 늘어날 때 연산 시간이 얼마나 늘어나는지 나타내는 표기
- **동적 배열**(dynamic array): 꽉 차면 더 큰 배열로 옮겨 담아 크기가 늘어나는 것처럼 보이게 한 배열
- **분할 상환 분석**(amortized analysis): 가끔 비싼 연산이 있어도, 전체 비용을 연산 횟수로 나눠 평균 비용을 따지는 방법
- **size / capacity**: 실제 원소 수 / 내부 배열의 칸 수
- **타입 소거**(type erasure): 제네릭 타입 정보가 컴파일 후 지워지는 Java의 동작
- **GC** (Garbage Collector): 더 이상 참조되지 않는 객체의 메모리를 자동으로 회수하는 JVM 기능
- **JVM** (Java Virtual Machine): Java 바이트코드를 실행하는 가상 머신
- **캐시 지역성**(cache locality): 가까운 메모리를 연달아 읽으면 CPU 캐시 덕에 빨라지는 성질
- **prefetch**: CPU가 곧 쓸 것 같은 메모리를 미리 캐시로 읽어 오는 것
- **박싱**(boxing): `int` 같은 기본형을 `Integer` 같은 객체로 감싸는 것
- **fail-fast**: 잘못된 상태를 감지하면 나중으로 미루지 않고 즉시 예외를 던지는 방식
- **modCount**: 리스트 구조가 바뀐 횟수. Iterator가 몰래 수정됐는지 확인하는 데 씀
- **CME** (ConcurrentModificationException): 순회 중인 컬렉션이 순회 밖에서 수정됐을 때 나는 예외
- **UOE** (UnsupportedOperationException): 지원하지 않는 연산(예: 고정 크기 리스트에 add)을 했을 때 나는 예외
- **NPE** (NullPointerException): null인 값을 쓰려고 할 때 나는 예외
- **TimSort**: 병합 정렬과 삽입 정렬을 섞은 안정 정렬. 이미 일부 정렬된 데이터에서 특히 빠름
- **안정 정렬**(stable sort): 값이 같은 원소의 원래 순서를 유지하는 정렬
- **뷰**(view): 데이터를 복사하지 않고 원본을 다른 모양으로 보여 주는 객체. 원본이 바뀌면 같이 바뀜
- **BFS** (Breadth-First Search): 가까운 노드부터 차례로 탐색하는 너비 우선 탐색. 큐를 씀
- **JEP** (JDK Enhancement Proposal): Java 새 기능 제안 문서
- **GCC / MSVC**: 대표적인 C++ 컴파일러 (GNU Compiler Collection / Microsoft Visual C++)
- **CPython**: 가장 널리 쓰이는 Python 기본 구현체
