---
title: Java Set
category: language
tags: [java, collections, set, hashset, treeset]
created: 2026-10-30
updated: 2026-12-02
---

# Java Set

> **한 줄 요약:** `Set`은 중복 없는 값의 모음을 정한 **인터페이스**이고, `HashSet`은 그것을 해시로 구현한 **클래스**다. 정렬과 범위 검색이 필요하면 `TreeSet`을 쓴다.

## 1. 왜 필요한가

- 리스트에서 "이미 있는 값인가?"를 찾으려면 처음부터 끝까지 봐야 한다(O(n)).
- `HashSet`은 해시로 바로 위치를 찾아 평균 **O(1)**에 추가, 조회, 삭제한다.
- 쓰임새: 중복 제거, 방문 체크, 집합 연산(합집합, 교집합, 차집합)
- 원소마다 딸린 정보(개수, 인덱스)가 필요하면 `Map`을 쓴다([Java Map](./java-map.md)).

## 2. 핵심 동작 원리

### 2-1. 계층 구조

```mermaid
classDiagram
  Collection <|-- Set
  Set <|.. HashSet
  HashSet <|-- LinkedHashSet
  Set <|.. TreeSet
  class Collection { <<interface>> }
  class Set { <<interface>> }
```

- `Set`은 **인터페이스**(규칙), `HashSet`은 **구현 클래스**다.
- 인터페이스는 객체로 만들 수 없다.

```java
Set<String> s = new Set<>();        // 컴파일 에러: Set is abstract; cannot be instantiated
Set<String> s = new HashSet<>();    // 정석: 왼쪽은 인터페이스, 오른쪽은 구현체
Set<String> s = Set.of("a", "b");   // 정적 팩토리 메서드. 수정 불가
```

- 왼쪽을 인터페이스로 두면, 나중에 순서가 필요할 때 오른쪽만 `new LinkedHashSet<>()`으로 바꾸면 된다.
- 왼쪽에는 `Set<String>`처럼 타입을 꼭 적는다. 오른쪽의 `<>`(다이아몬드 연산자)만 비울 수 있다.

### 2-2. HashSet은 내부적으로 HashMap이다

`HashSet`은 값을 `HashMap`의 **key**로 넣고, value 자리에는 더미 객체 하나를 채운다. 그래서 성능 특성과 null 규칙이 `HashMap`의 key와 같다. 해시 충돌과 트리화는 [Java Map 2-3](./java-map.md)에 정리했다.

### 2-3. 중복 판단: hashCode → equals

1. `hashCode()`로 들어갈 버킷을 찾는다.
2. 같은 버킷 안에서 `equals()`로 같은 객체인지 비교한다.

```java
// 둘 중 하나만 재정의하면 "같은 값"이 중복으로 걸러지지 않는다
record Point(int x, int y) {}   // record는 equals/hashCode를 자동 생성 (Java 16+)
```

- 규칙: `a.equals(b)`가 true면 `a.hashCode() == b.hashCode()`여야 한다.
- key로 쓰는 객체는 **불변**이어야 한다. 넣은 뒤 필드가 바뀌면 hashCode가 달라져 다시 찾을 수 없다.
- `TreeSet`은 예외다. `equals`가 아니라 `compareTo`/Comparator로 중복을 판단한다(4-6).

## 3. 트레이드오프 / 비교

### 3-1. Set vs HashSet vs HashMap

| | 저장 형태 | 중복 | null | 순서 |
|---|---|---|---|---|
| **Set** (인터페이스) | 값 | 불가 | 구현체마다 다름 | 구현체마다 다름 |
| **HashSet** | 값 | 불가 | 1개 허용 | 보장 안 함 |
| **HashMap** | key → value | key만 불가, value는 허용 | key 1개, value 여러 개 | 보장 안 함 |

### 3-2. 구현체 고르기

| 필요한 것 | 구현체 | 시간 |
|---|---|---|
| 순서 상관없음, 가장 빠름 | `HashSet` | 평균 O(1) |
| 넣은 순서 유지 | `LinkedHashSet` | 평균 O(1) |
| 정렬, 범위 검색 | `TreeSet` | O(log n) |
| 바뀌지 않는 값 | `Set.of(...)` | |
| 멀티스레드 | `ConcurrentHashMap.newKeySet()` | 평균 O(1) |

- `TreeSet`, `ConcurrentHashMap.newKeySet()`, `Set.of`는 **null을 넣을 수 없다**(NPE).
- `Set.of`는 중복 값을 넣으면 `IllegalArgumentException`이 나고, 순회 순서가 실행할 때마다 달라질 수 있다.
- Java 21부터 `LinkedHashSet`, `TreeSet`은 `SequencedSet`을 구현해서 `getFirst()`, `getLast()`, `reversed()`를 바로 쓸 수 있다.

## 4. 실무에서는

### 4-1. Set 만들기

```java
Set<String> a = new HashSet<>();                  // 빈 Set
Set<String> b = new HashSet<>(list);              // 컬렉션으로 만들기 (중복 제거)
Set<String> c = Set.of("x", "y");                 // 수정 불가, null/중복이면 예외
Set<String> d = Set.copyOf(list);                 // 수정 불가 복사본 (Java 10+)
Set<String> e = new HashSet<>(Set.of("x", "y"));  // 수정 가능하게 감싸기
```

- `Set.of`는 중복 값을 넣으면 예외가 나지만, `Set.copyOf`는 중복을 **조용히 걸러낸다.** 둘 다 null은 NPE다.
- `Set.copyOf`는 원본이 이미 수정 불가 Set이면 복사하지 않고 그대로 돌려줄 수 있다.

**배열에서 만들 때 주의**

```java
String[] arr = {"a", "b", "a"};
Set<String> s1 = new HashSet<>(Arrays.asList(arr));   // ⭕ {a, b}

int[] nums = {1, 2, 2};
Set<Integer> s2 = Arrays.stream(nums).boxed()
        .collect(Collectors.toSet());                  // ⭕ {1, 2}
Set<int[]> s3 = Set.of(nums);                          // ❌ 원소가 배열 1개
```

- `int[]`는 기본형 배열이라 `Arrays.asList(nums)`도 `List<int[]>`가 된다. `boxed()`로 `Integer`로 바꿔야 한다.

### 4-2. 기본 메서드와 반환값

| 메서드 | 하는 일 | 반환 |
|---|---|---|
| `add(e)` | 넣기 | 새로 들어가면 true, 이미 있으면 false |
| `remove(e)` | 지우기 | 지웠으면 true |
| `contains(e)` | 있는지 확인 | true/false |
| `size()` | 원소 개수 | int |
| `isEmpty()` | 비었는지 | true/false |
| `clear()` | 전부 비우기 | 없음 |

```java
Set<Integer> seen = new HashSet<>();
seen.add(3);        // true
seen.add(3);        // false → 중복
seen.remove(9);     // false, 예외 없음
seen.size();        // 1
```

- `List`처럼 `get(i)`가 없다. 인덱스가 없으니 꺼내려면 순회하거나(4-4) 리스트로 바꾼다(4-5).
- `add` 반환값으로 중복을 판별하는 패턴은 4-8 참고.

### 4-3. 집합 연산: 원본이 바뀐다

```java
Set<Integer> a = new HashSet<>(Set.of(1, 2, 3));
Set<Integer> b = Set.of(2, 3, 4);
```

| 연산 | 메서드 | `a`의 결과 |
|---|---|---|
| 합집합 A∪B | `a.addAll(b)` | {1, 2, 3, 4} |
| 교집합 A∩B | `a.retainAll(b)` | {2, 3} |
| 차집합 A−B | `a.removeAll(b)` | {1} |
| 부분집합 B⊂A? | `a.containsAll(b)` | false (a는 그대로) |
| 공통 원소 없음? | `Collections.disjoint(a, b)` | false |

- `containsAll`을 뺀 세 메서드는 **`a` 자체를 바꾸고**, 반환값은 "바뀌었는가"(boolean)다. 결과 Set을 돌려주지 않는다.
- 원본을 지키려면 복사본에서 연산한다.

```java
Set<Integer> inter = new HashSet<>(a);   // 복사
inter.retainAll(b);                      // a는 그대로
```

- `Set.of`로 만든 Set에 `addAll`을 하면 `UnsupportedOperationException`이 난다.
- 대칭차집합(A△B, 한쪽에만 있는 것)은 메서드가 없다. 합집합 복사본에서 교집합을 `removeAll`한다.
- **성능 함정**: `hashSet.removeAll(list)`에서 Set이 list보다 작거나 같으면, Set을 돌면서 `list.contains()`를 부른다. list는 O(m)이라 전체 O(n×m)이 된다. 인자를 `new HashSet<>(list)`로 넘기거나 `list.forEach(set::remove)`를 쓴다.

### 4-4. 순회와 삭제

```java
for (String s : set) { }                  // 기본
set.forEach(System.out::println);         // 람다
set.removeIf(s -> s.startsWith("x"));     // 조건 삭제 (Java 8+)

Iterator<String> it = set.iterator();     // 순회하며 직접 지우기
while (it.hasNext()) {
    if (it.next().isEmpty()) it.remove();
}
```

- `for` 안에서 `set.remove(s)`를 하면 Map과 똑같이 CME가 난다([Java Map 4-3](./java-map.md)).
- `HashSet` 순회 순서는 넣은 순서도, 정렬 순서도 아니다. 출력 순서에 기대는 코드는 JDK 버전이나 원소 수가 바뀌면 깨진다.

### 4-5. 변환: List, 배열, 스트림

```java
List<String> list = new ArrayList<>(set);          // Set → List
Set<String> set2 = new HashSet<>(list);            // List → Set
String[] arr = set.toArray(new String[0]);         // Set → 배열
int[] nums = intSet.stream()
        .mapToInt(Integer::intValue).toArray();    // Set<Integer> → int[]

Set<String> longWords = set.stream()
        .filter(w -> w.length() > 3)
        .collect(Collectors.toSet());              // 걸러서 새 Set
```

- `Collectors.toSet()`은 어떤 Set 구현이 나올지, 수정 가능한지 **보장하지 않는다.** 꼭 필요하면 `Collectors.toCollection(TreeSet::new)`처럼 정한다.
- `toArray(new String[0])`처럼 크기 0 배열을 넘기는 게 요즘 권장 방식이다. 크기를 맞춰 넘겨도 빠르지 않다.
- **순서를 지키며 중복 제거**: `new ArrayList<>(new LinkedHashSet<>(list))` 또는 `list.stream().distinct().toList()`.
- **정렬 + 중복 제거**: `new TreeSet<>(list)`.

### 4-6. TreeSet 탐색 메서드

`TreeSet`은 정렬된 상태를 유지해서 "가장 가까운 값"을 O(log n)에 찾는다. `HashSet`에는 없는 기능이다.

```java
TreeSet<Integer> t = new TreeSet<>(List.of(10, 20, 30, 40));
```

| 메서드 | 뜻 | 결과 |
|---|---|---|
| `first()` / `last()` | 최소 / 최대 | 10 / 40 |
| `floor(25)` | 25 **이하** 중 최대 | 20 |
| `ceiling(25)` | 25 **이상** 중 최소 | 30 |
| `lower(20)` | 20 **미만** 중 최대 | 10 |
| `higher(20)` | 20 **초과** 중 최소 | 30 |
| `pollFirst()` | 최소를 꺼내고 삭제 | 10 |
| `pollLast()` | 최대를 꺼내고 삭제 | 40 |

- 해당 값이 없으면 `floor`/`ceiling`/`lower`/`higher`는 **null**을 돌려준다. `int x = t.floor(5);`는 언박싱 NPE다. `Integer`로 받고 null을 확인한다.
- 빈 Set에서 `first()`는 `NoSuchElementException`, `pollFirst()`는 null이다.

**범위 잘라내기**

| 메서드 | 범위 | 결과 |
|---|---|---|
| `headSet(30)` | 30 미만 | [10, 20] |
| `tailSet(30)` | 30 이상 | [30, 40] |
| `subSet(20, 40)` | 20 이상 40 미만 | [20, 30] |
| `subSet(20, true, 40, true)` | 20 이상 40 이하 | [20, 30, 40] |
| `descendingSet()` | 역순 | [40, 30, 20, 10] |

- 기본은 **시작 포함, 끝 미포함**이다. 끝을 포함하려면 boolean 인자를 넘긴다.
- 결과는 복사본이 아니라 원본의 **뷰**다. 원본을 고치면 뷰도 바뀌고, 뷰 범위 밖 값을 뷰에 넣으면 `IllegalArgumentException`이 난다.

**정렬 기준 바꾸기와 함정**

```java
TreeSet<Integer> desc = new TreeSet<>(Comparator.reverseOrder());
TreeSet<String> byLen = new TreeSet<>(Comparator.comparingInt(String::length));
byLen.add("ab");
byLen.add("cd");   // false! 길이가 같아 "같은 값"으로 판단
```

- `TreeSet`은 `equals`가 아니라 **`compareTo`/Comparator가 0이면 중복**으로 본다. 동점이면 `.thenComparing(Comparator.naturalOrder())`로 2차 기준을 붙인다.
- Java 21부터는 `getFirst()`, `getLast()`, `reversed()`도 쓸 수 있다(SequencedSet).

### 4-7. Set 코딩테스트 패턴

```java
// 종류 개수 (예: 폰켓몬)
int kinds = new HashSet<>(Arrays.asList(arr)).size();

// 방문 체크: 처음이면 true
if (!visited.add(node)) continue;

// 2차원 좌표 방문: record를 원소로
record P(int r, int c) {}
Set<P> seen = new HashSet<>();
seen.add(new P(1, 2));
seen.contains(new P(1, 2));   // true

// 가장 가까운 값 찾기
Integer lo = tree.floor(x), hi = tree.ceiling(x);
```

- **`int[]`를 원소로 쓰지 않는다.** 배열은 `equals`가 주소 비교라 `new int[]{1, 2}`를 다시 만들어 `contains`하면 false다. `record`나 `List.of(r, c)`를 쓴다.
- `r + "," + c` 같은 문자열 key도 동작은 하지만 매번 문자열을 만들어 느리다. 범위가 작으면 `boolean[][] visited`가 가장 빠르다.
- **`Set<Character>`에서 `'a'`와 `"a"`는 다르다.** `seen.contains("a")`는 `'a'`가 있어도 false인데, `contains(Object)`라 컴파일 에러도 안 난다. 제네릭에는 `char` 대신 `Character`를 적는다.
- **넣은 뒤 원소를 바꾸지 않는다.** `List`를 Set에 넣고 `add`로 고치면 hashCode가 바뀌어 `contains`가 false가 된다(2-3).

### 4-8. HashMap vs HashSet: 무엇을 고를까

**같은 일을 하는 메서드 비교**

| 하는 일 | HashMap | HashSet |
|---|---|---|
| 넣기 | `put(k, v)` → 이전 값 반환(없으면 null) | `add(e)` → 새로 들어가면 true |
| 이미 있을 때 넣으면 | 값을 **덮어씀** | **무시**하고 false 반환 |
| 있는지 확인 | `containsKey(k)` | `contains(e)` |
| 값 꺼내기 | `get(k)`, `getOrDefault(k, d)` | 없음 (있다/없다만 앎) |
| 지우기 | `remove(k)` → 지운 값 | `remove(e)` → true/false |

- `add`의 반환값을 쓰면 "처음 보는 값인가"를 한 번에 확인할 수 있다. `if (!seen.add(x)) { /* 중복 */ }`. `contains` 후 `add`로 두 번 찾을 필요가 없다.

**코딩테스트 선택 기준**

- 원소마다 **딸린 정보**(개수, 인덱스, 첫 등장 위치)가 필요하면 → `HashMap`
- **있다/없다만** 필요하면(중복 제거, 방문 체크, "이 값이 존재하나?") → `HashSet`
- 예: [전화번호 목록](../coding-test/programmers/42577-phone-book.md)은 "이 접두어가 번호로 존재하나?"만 물으므로 `HashSet<String>`

## 5. 스스로 답해보기

- [ ] Q1. `Set`과 `HashSet`의 차이는? `new Set<>()`은 왜 안 되는가?
- [ ] Q2. `HashSet`은 내부적으로 어떻게 구현되어 있는가?
- [ ] Q3. `equals`만 재정의하고 `hashCode`를 재정의하지 않으면 `HashSet`에서 어떤 일이 생기는가?
- [ ] Q4. 같은 값을 두 번 `add`하면 어떻게 되고 무엇을 돌려주는가? 이것을 중복 판별에 어떻게 쓰는가?
- [ ] Q5. `a.retainAll(b)` 후 `a`는 어떻게 되는가? 원본을 지키며 교집합을 구하려면?
- [ ] Q6. `TreeSet`의 `floor`, `ceiling`, `lower`, `higher`는 각각 무엇을 돌려주고, 값이 없으면?
- [ ] Q7. 길이 Comparator로 만든 `TreeSet`에 `"ab"`, `"cd"`를 넣으면 왜 하나만 남는가?
- [ ] Q8. `Set<int[]>`로 좌표 방문 체크를 하면 왜 안 되는가? 대안은?
- [ ] Q9. `Set<Character>`에서 `contains("a")`가 `'a'`를 못 찾는 이유는?

## 참고

- [Java SE 21 API: Set](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Set.html)
- [Java SE 21 API: TreeSet](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/TreeSet.html)
- [JEP 431: Sequenced Collections](https://openjdk.org/jeps/431)
- 관련 노트: [Java Map](./java-map.md), [Java ArrayList](./java-arraylist.md)

---

**약어/용어 풀이**

- **O(1), O(log n), O(n)** (Big-O 표기법): 데이터가 늘어날 때 연산 시간이 얼마나 늘어나는지 나타내는 표기
- **인터페이스**(interface): 구현체가 만들어야 하는 메서드 목록만 정해 둔 타입
- **정적 팩토리 메서드**(static factory method): `new` 대신 객체를 만들어 돌려주는 static 메서드
- **버킷**(bucket): 해시값으로 나뉜 저장 칸
- **해시 충돌**(hash collision): 서로 다른 key가 같은 버킷에 배정되는 것
- **NPE** (NullPointerException): null인 값을 쓰려고 할 때 나는 예외
- **CME** (ConcurrentModificationException): 순회 중인 컬렉션을 순회 밖의 방법으로 수정했을 때 나는 예외
- **Iterator**: 컬렉션을 하나씩 순회하는 객체. 순회 중 안전하게 지우는 `remove()`가 있음
- **스트림**(Stream, Java 8+): 컬렉션을 filter, map, max 같은 연산을 이어 붙여 처리하는 방식
- **메서드 참조**(`Integer::sum`): `(a, b) -> a + b` 같은 람다를 줄여 쓴 문법
- **박싱/언박싱**(boxing/unboxing): 기본형 ↔ 래퍼 객체 자동 변환. null을 언박싱하면 NPE
- **record** (Java 16+): equals, hashCode, toString을 자동으로 만들어 주는 불변 데이터 클래스
- **JEP** (JDK Enhancement Proposal): Java 새 기능 제안 문서
- **뷰**(view): 데이터를 복사하지 않고 원본의 일부를 보여주는 객체. 원본이 바뀌면 같이 바뀜
- **Comparator**: 두 객체의 정렬 순서를 정하는 비교 규칙. 0을 돌려주면 같은 값으로 취급
- **compareTo**: 객체가 스스로 가진 기본 정렬 기준(`Comparable` 인터페이스의 메서드)
- **SequencedSet** (Java 21+): 첫 원소, 마지막 원소, 역순 보기를 공통으로 제공하는 Set 인터페이스
- **UnsupportedOperationException**: 수정 불가 컬렉션을 고치려 할 때 나는 예외
- **NoSuchElementException**: 꺼낼 원소가 없을 때 나는 예외
