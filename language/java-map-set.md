---
title: Java Map과 Set
category: language
tags: [java, collections, map, set, hashmap, hashset]
created: 2026-10-30
updated: 2026-10-30
---

# Java Map과 Set

> **한 줄 요약:** `Set`은 중복 없는 값의 모음, `Map`은 key → value 쌍의 모음을 정한 **인터페이스**이고, `HashSet`/`HashMap`은 그것을 해시로 구현한 **클래스**다.

## 1. 왜 필요한가

- 리스트에서 "이미 있는 값인가?"를 찾으려면 처음부터 끝까지 봐야 한다(O(n)).
- `HashSet`/`HashMap`은 해시로 바로 위치를 찾아 평균 **O(1)**에 추가, 조회, 삭제한다.
- 쓰임새
  - 중복 제거, 방문 체크 → `Set`
  - 개수 세기, 그룹 묶기, 캐시, id로 객체 찾기 → `Map`

## 2. 핵심 동작 원리

### 2-1. 계층 구조: 셋은 같은 급이 아니다

```mermaid
classDiagram
  Collection <|-- Set
  Set <|.. HashSet
  HashSet <|-- LinkedHashSet
  Set <|.. TreeSet
  Map <|.. HashMap
  HashMap <|-- LinkedHashMap
  Map <|.. TreeMap
  class Collection { <<interface>> }
  class Set { <<interface>> }
  class Map { <<interface>> }
```

- `Set`, `Map`은 **인터페이스**(규칙), `HashSet`, `HashMap`은 **구현 클래스**다.
- `Map`은 `Collection`을 상속하지 **않는다.** 값 하나가 아니라 쌍을 다루기 때문이다.
- 인터페이스는 객체로 만들 수 없다.

```java
Set<String> s = new Set<>();        // 컴파일 에러: Set is abstract; cannot be instantiated
Set<String> s = new HashSet<>();    // 정석: 왼쪽은 인터페이스, 오른쪽은 구현체
Set<String> s = Set.of("a", "b");   // 정적 팩토리 메서드. 수정 불가
```

- 왼쪽을 인터페이스로 두면, 나중에 순서가 필요할 때 오른쪽만 `new LinkedHashSet<>()`으로 바꾸면 된다.
- 왼쪽에는 `Set<String>`처럼 타입을 꼭 적는다. 오른쪽의 `<>`(다이아몬드 연산자)만 비울 수 있다.

### 2-2. HashSet은 내부적으로 HashMap이다

`HashSet`은 값을 `HashMap`의 **key**로 넣고, value 자리에는 더미 객체 하나를 채운다. 그래서 성능 특성과 null 규칙이 `HashMap`의 key와 같다.

### 2-3. 중복 판단: hashCode → equals

1. `hashCode()`로 들어갈 버킷을 찾는다.
2. 같은 버킷 안에서 `equals()`로 같은 객체인지 비교한다.

```java
// 둘 중 하나만 재정의하면 "같은 값"이 중복으로 걸러지지 않는다
record Point(int x, int y) {}   // record는 equals/hashCode를 자동 생성 (Java 16+)
```

- 규칙: `a.equals(b)`가 true면 `a.hashCode() == b.hashCode()`여야 한다.
- key로 쓰는 객체는 **불변**이어야 한다. 넣은 뒤 필드가 바뀌면 hashCode가 달라져 다시 찾을 수 없다.

### 2-4. 해시 충돌과 Java 8의 트리화

- 서로 다른 key가 같은 버킷에 모이면(충돌) 연결 리스트로 이어 붙인다. 몰리면 최악 O(n)이다.
- Java 8부터는 한 버킷의 노드가 **8개**에 이르고 전체 테이블 크기가 **64 이상**이면 리스트를 **레드블랙 트리**로 바꿔 최악을 O(log n)으로 막는다. 테이블이 64보다 작으면 트리 대신 테이블을 늘린다(리사이즈).
- 노드가 6개 이하로 줄면 다시 리스트로 돌아간다.

## 3. 트레이드오프 / 비교

### 3-1. Set vs HashSet vs HashMap

| | 저장 형태 | 중복 | null | 순서 |
|---|---|---|---|---|
| **Set** (인터페이스) | 값 | 불가 | 구현체마다 다름 | 구현체마다 다름 |
| **HashSet** | 값 | 불가 | 1개 허용 | 보장 안 함 |
| **HashMap** | key → value | key만 불가, value는 허용 | key 1개, value 여러 개 | 보장 안 함 |

### 3-2. 구현체 고르기

| 필요한 것 | Set | Map | 시간 |
|---|---|---|---|
| 순서 상관없음, 가장 빠름 | `HashSet` | `HashMap` | 평균 O(1) |
| 넣은 순서 유지 | `LinkedHashSet` | `LinkedHashMap` | 평균 O(1) |
| key 정렬, 범위 검색 | `TreeSet` | `TreeMap` | O(log n) |
| 바뀌지 않는 값 | `Set.of(...)` | `Map.of(...)` | |
| 멀티스레드 | `ConcurrentHashMap.newKeySet()` | `ConcurrentHashMap` | 평균 O(1) |

- `TreeMap`/`TreeSet`과 `ConcurrentHashMap`, `Set.of`/`Map.of`는 **null을 넣을 수 없다**(NPE).
- `Map.of`는 쌍을 10개까지만 받는다. 더 많으면 `Map.ofEntries(...)`를 쓴다.
- `Set.of`/`Map.of`는 중복 값이나 key를 넣으면 `IllegalArgumentException`이 나고, 순회 순서가 실행할 때마다 달라질 수 있다.
- 수정 가능한 버전이 필요하면 `new HashMap<>(Map.of(...))`처럼 감싼다.
- Java 21부터 `LinkedHashMap`, `TreeMap`, `LinkedHashSet` 등은 `SequencedMap`/`SequencedSet`을 구현해서 `firstEntry()`, `lastEntry()`, `reversed()`를 바로 쓸 수 있다.

## 4. 실무에서는

### 4-1. 넣기

```java
Map<String, Integer> map = new HashMap<>();

map.put("apple", 3);                  // 넣기. 같은 key가 있으면 덮어쓰고 이전 값을 돌려줌
map.putIfAbsent("apple", 5);          // key가 없을 때만 넣기 (여기선 무시됨)
map.merge("apple", 1, Integer::sum);  // 있으면 기존 값 + 1, 없으면 1
map.computeIfAbsent("list", k -> new ArrayList<>());  // 없으면 만들어서 넣기
```

- `put`은 같은 key가 있으면 **조용히 덮어쓴다.** 에러가 없어 데이터 유실을 놓치기 쉽다. 덮어쓰면 안 되면 `putIfAbsent`를 쓴다.
- 크기를 미리 알면 `HashMap.newHashMap(n)`(Java 19+)으로 만들어 리사이즈를 줄인다. `new HashMap<>(n)`은 n개를 넣기 전에 리사이즈가 일어날 수 있다(로드 팩터 0.75).
- `new HashMap<>() {{ put("a", 1); }}`(이중 중괄호 초기화)는 익명 클래스를 만들고 바깥 객체를 붙잡아 메모리 누수 위험이 있어 쓰지 않는다.

### 4-2. 꺼내기: get vs getOrDefault

```java
map.get("w");               // key가 없으면 null → map.get("w") + 1 은 NPE
map.getOrDefault("w", 0);   // key가 없으면 0 (Java 8+)
```

- `getOrDefault`는 **읽기만** 한다. 저장하려면 `put`과 같이 써야 한다.
- key는 있는데 값이 null이면 기본값이 아니라 **null**을 돌려준다. 그래서 맵에는 null 값을 넣지 않는 게 좋다.
- `Integer` 두 개를 `==`로 비교하지 않는다. `map.get(a) == map.get(b)`는 -128~127 밖에서 false가 될 수 있다. `equals`를 쓴다.

### 4-3. 지우기

```java
map.remove("apple");                              // 지운 값을 돌려주고, 없으면 null
map.remove("apple", 3);                           // key와 값이 둘 다 맞을 때만 (true/false)
map.entrySet().removeIf(e -> e.getValue() == 0);  // 조건에 맞는 것 전부
map.clear();                                      // 전부 비우기
```

`Map`에는 `removeIf`가 없어서 `entrySet()`, `keySet()`, `values()`에 붙여 쓴다.

**가장 흔한 실수: 순회 중 remove**

```java
for (String k : map.keySet()) {
    if (map.get(k) == 0) map.remove(k);   // ConcurrentModificationException
}
```

순회 중인 맵을 직접 고치면 예외가 난다. `removeIf`나 `Iterator.remove()`를 쓴다.

### 4-4. 순회와 return

```java
// key와 value 둘 다 필요할 때. 가장 많이 씀
for (Map.Entry<String, Integer> e : map.entrySet()) {
    String k = e.getKey();
    int v = e.getValue();
}

for (String k : map.keySet()) { }      // key만
for (int v : map.values()) { }         // value만
map.forEach((k, v) -> System.out.println(k + "=" + v));
```

- `keySet()`으로 돌면서 `map.get(k)`를 부르면 매번 다시 찾는다. 둘 다 필요하면 `entrySet()`을 쓴다.
- `forEach` 람다 안의 `return`은 람다만 끝내고 메서드를 끝내지 못한다. 찾자마자 return해야 하면 for문을 쓴다.

```java
// 값이 가장 큰 key 찾기
static String maxKey(Map<String, Integer> map) {
    String answer = null;
    int max = Integer.MIN_VALUE;
    for (Map.Entry<String, Integer> e : map.entrySet()) {
        if (e.getValue() > max) {
            max = e.getValue();
            answer = e.getKey();
        }
    }
    return answer;
}

// 스트림 방식
String key = map.entrySet().stream()
        .max(Map.Entry.comparingByValue())
        .map(Map.Entry::getKey)
        .orElse(null);
```

`HashMap`은 순서를 보장하지 않으므로, 최댓값이 여러 개면 어느 key가 나올지 정해져 있지 않다.

### 4-5. 코딩테스트 패턴

```java
// 개수 세기
for (String w : words) map.merge(w, 1, Integer::sum);

// 그룹 묶기
map.computeIfAbsent(key, k -> new ArrayList<>()).add(value);

// 슬라이딩 윈도우: 개수를 줄이다 0이 되면 지우기 (람다가 null을 돌려주면 key가 삭제됨)
map.computeIfPresent(k, (key, v) -> v == 1 ? null : v - 1);
```

### 4-6. 멀티스레드

`HashMap`은 스레드 안전하지 않다. 여러 스레드가 동시에 쓰면 값이 사라질 수 있다. `ConcurrentHashMap`을 쓰고, 개수 세기는 `merge`처럼 한 번에 처리하는 메서드를 쓴다(`get` 후 `put`은 그 사이에 다른 스레드가 끼어든다).

## 5. 스스로 답해보기

- [ ] Q1. `Set`과 `HashSet`의 차이는? `new Set<>()`은 왜 안 되는가?
- [ ] Q2. `HashSet`은 내부적으로 어떻게 구현되어 있는가?
- [ ] Q3. `equals`만 재정의하고 `hashCode`를 재정의하지 않으면 `HashSet`에서 어떤 일이 생기는가?
- [ ] Q4. Java 8에서 `HashMap`의 최악 시간 복잡도를 어떻게 개선했는가? 트리화 조건은?
- [ ] Q5. `getOrDefault`가 기본값이 아니라 null을 돌려주는 경우는?
- [ ] Q6. 순회 중 `remove`를 하면 무슨 일이 생기고, 어떻게 피하는가?
- [ ] Q7. `HashMap`, `LinkedHashMap`, `TreeMap`은 각각 언제 쓰는가?

## 참고

- [Java SE 21 API: Map](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Map.html)
- [Java SE 21 API: HashMap](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashMap.html)
- [Java SE 21 API: Set](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Set.html)
- [JEP 431: Sequenced Collections](https://openjdk.org/jeps/431)

---

**약어/용어 풀이**

- **O(1), O(log n), O(n)** (Big-O 표기법): 데이터가 늘어날 때 연산 시간이 얼마나 늘어나는지 나타내는 표기
- **인터페이스**(interface): 구현체가 만들어야 하는 메서드 목록만 정해 둔 타입
- **정적 팩토리 메서드**(static factory method): `new` 대신 객체를 만들어 돌려주는 static 메서드
- **버킷**(bucket): 해시값으로 나뉜 저장 칸
- **해시 충돌**(hash collision): 서로 다른 key가 같은 버킷에 배정되는 것
- **레드블랙 트리**(Red-Black Tree): 스스로 균형을 맞추는 이진 탐색 트리
- **로드 팩터**(load factor): 테이블이 얼마나 차면 크기를 늘릴지 정하는 비율. HashMap 기본값 0.75
- **Entry**: Map 안의 key-value 한 쌍
- **NPE** (NullPointerException): null인 값을 쓰려고 할 때 나는 예외
- **CME** (ConcurrentModificationException): 순회 중인 컬렉션을 순회 밖의 방법으로 수정했을 때 나는 예외
- **Iterator**: 컬렉션을 하나씩 순회하는 객체. 순회 중 안전하게 지우는 `remove()`가 있음
- **스트림**(Stream, Java 8+): 컬렉션을 filter, map, max 같은 연산을 이어 붙여 처리하는 방식
- **Optional**(`orElse`): 값이 없을 수도 있음을 나타내는 객체
- **메서드 참조**(`Integer::sum`): `(a, b) -> a + b` 같은 람다를 줄여 쓴 문법
- **record** (Java 16+): equals, hashCode, toString을 자동으로 만들어 주는 불변 데이터 클래스
- **JEP** (JDK Enhancement Proposal): Java 새 기능 제안 문서
- **슬라이딩 윈도우**(sliding window): 일정 구간을 한 칸씩 옮기며 계산하는 기법
