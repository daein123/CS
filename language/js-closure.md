---
title: JS 클로저
category: language
tags: [javascript, closure, lexical-environment, internal-slot, gc]
created: 2026-11-30
updated: 2026-11-30
---

# JS 클로저

> **한 줄 요약:** 클로저는 **함수 + 그 함수가 정의된 곳의 렉시컬 환경**의 조합이다. 함수는 만들어질 때 바깥 환경을 참조로 들고 있어서, 바깥 함수가 끝난 뒤에도 그 변수를 계속 읽고 쓸 수 있다.

먼저 읽을 노트: [실행 컨텍스트와 호이스팅](./js-execution-context.md) → [렉시컬 스코프와 스코프 체인](./js-lexical-scope.md)

## 1. 왜 필요한가

처음 세운 정의는 이랬다.

> 클로저란, 실행 컨텍스트가 끝난 변수들에 대해서 기억을 하고 있어 접근이 가능하도록 하는 기능.
> 콜백 함수가 선언되는 시점의 변수 선언을 기억하고 있어서, 콜백 함수 내에서 해당 변수 접근이 가능해짐.

**방향은 맞지만 두 군데가 틀렸다.**

| 처음 생각 | 판정 | 바로잡은 내용 |
|---|---|---|
| 실행 컨텍스트가 끝난 변수를 기억한다 | ○ | 맞다. 원리는 함수가 바깥 환경을 **참조로** 들고 있어서 GC가 못 치우는 것 (2-1) |
| 콜백 함수가 기억한다 | ✗ | 콜백 전용이 아니다. **JS의 모든 함수가 클로저**다. 콜백은 잘 드러나는 사례일 뿐 |
| 선언 시점을 기억한다 | ✗ | 값의 스냅샷이 아니라 **변수 자체(바인딩)** 를 참조한다. 나중에 값이 바뀌면 바뀐 값이 보인다 |

"선언 시점의 값을 기억한다"로 외우면 아래 문제를 틀린다.

```js
for (var i = 0; i < 3; i++) setTimeout(() => console.log(i)); // 3 3 3
for (let i = 0; i < 3; i++) setTimeout(() => console.log(i)); // 0 1 2

let msg = 'hi';
const say = () => msg;
msg = 'bye';
say(); // 'bye'  ← 만들 때 값('hi')이 아니라 지금 값
```

- `var`는 변수 `i` **하나**를 콜백 3개가 공유한다. 콜백이 실행될 때 `i`는 이미 3이다.
- `let`은 반복마다 **새 바인딩**이 생겨서 콜백마다 다른 `i`를 본다.

## 2. 핵심 동작 원리

### 2-1. Outer 포인터가 끊기지 않은 상태

```js
const g = 'G';
function outer() {
  const o = 'O';
  return function inner() { return o + g; };
}
const fn = outer(); // outer 실행은 여기서 끝
fn();               // 'OG'
```

1. `outer()`가 끝나면 실행 컨텍스트는 콜 스택에서 빠진다. 원래라면 outer 환경(`o`)도 사라져야 한다.
2. 그런데 반환된 `inner`의 `[[Environment]]`가 outer 환경을 계속 가리킨다.
3. 참조가 남아 있으니 **GC가 그 환경을 회수하지 못하고**, `fn()`을 나중에 불러도 `o`를 찾을 수 있다. `g`는 원래 전역이라 늘 살아 있다.

```mermaid
flowchart LR
  S["콜 스택<br/>(outer 컨텍스트는 이미 제거)"]
  F["fn = inner 함수"] -- "Environment 슬롯" --> O["outer 환경<br/>레코드: { o }"]
  O -- Outer --> G["전역 환경<br/>레코드: { g, outer, fn }"]
```

반대로 `inner`를 반환하지 않고 안에서 호출만 하면, 아무도 outer 환경을 가리키지 않으므로 outer가 끝날 때 함께 정리된다.

### 2-2. 대표 용도: private 상태

```js
function makeCounter() {
  let count = 0;
  return { inc() { return ++count; }, get() { return count; } };
}
const c1 = makeCounter(), c2 = makeCounter();
c1.inc(); c1.inc(); c2.inc();
c1.get();  // 2
c2.get();  // 1   ← 호출마다 환경이 따로 생긴다
c1.count;  // undefined  ← 밖에서 직접 접근 불가
```

React `useState`·`useEffect`, 디바운스도 같은 원리다. 반대로 React의 **stale closure**(예전 렌더의 state를 계속 보는 문제)와 큰 객체를 붙잡아서 생기는 메모리 누수는 이 원리의 부작용이다.

### 2-3. 덤: 다른 내부 슬롯들

`[[Environment]]` 같은 `[[ ]]` 표기는 명세가 엔진 내부 상태를 설명하는 **내부 슬롯**이다. JS 코드로는 직접 접근할 수 없다. 자주 만나는 것만 꼽으면:

| 슬롯 | 의미 |
|---|---|
| `[[Environment]]` | 함수가 정의된 렉시컬 환경. **클로저의 핵심** |
| `[[Prototype]]` | 상속받는 프로토타입. `Object.getPrototypeOf()`로 접근 |
| `[[ThisMode]]` | 화살표 함수는 lexical이라 자기 `this`가 없다 |
| `[[HomeObject]]` | 메서드 안의 `super`가 어디를 가리킬지 정한다 |
| `[[Call]]` / `[[Construct]]` | 호출 가능 / `new` 가능. 화살표 함수엔 `[[Construct]]`가 없어 `new` 하면 `TypeError: ... is not a constructor` |
| `[[PromiseState]]` / `[[PromiseResult]]` | Promise의 상태와 결과값. 콘솔에 Promise를 찍으면 보인다 |

다 외울 필요는 없다. **렉시컬 환경 → 스코프 체인 → 클로저**, 그리고 **`[[Prototype]]` → 프로토타입 체인**, 이 두 줄기만 확실하면 된다.

## 3. 스스로 답해보기
- [ ] Q1. `for (var i...)` 안의 `setTimeout`이 `3 3 3`을 찍는 이유를 "바인딩"이라는 단어로 설명하면? `let`으로 바꾸면 왜 `0 1 2`인가?
- [ ] Q2. `outer`가 끝났는데 반환된 `inner`가 `o`를 읽을 수 있는 이유는? `inner`를 반환하지 않으면 어떻게 되는가?
- [ ] Q3. "클로저는 콜백 함수의 기능이다"라는 말의 틀린 점은?
- [ ] Q4. `makeCounter()`를 두 번 호출하면 `count`가 공유되는가?

## 참고
- [ECMAScript Spec: Ordinary Function Objects (`[[Environment]]`)](https://tc39.es/ecma262/#sec-ecmascript-function-objects)
- [MDN: Closures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures)

> 본문 코드의 출력은 Node.js v22에서 직접 실행해 확인했다.

---

**약어 풀이**

- **JS**: JavaScript
- **GC**: Garbage Collector. 안 쓰는 메모리를 찾아 회수하는 장치
- **MDN**: MDN Web Docs (옛 Mozilla Developer Network). 웹 기술 공식 문서 사이트
