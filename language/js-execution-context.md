---
title: JS 실행 컨텍스트와 호이스팅
category: language
tags: [javascript, execution-context, hoisting, tdz, v8, jit]
created: 2026-11-30
updated: 2026-11-30
---

# JS 실행 컨텍스트와 호이스팅

> **한 줄 요약:** 함수가 호출되면 엔진은 실행 컨텍스트를 만들고 **생성 단계(선언 등록) → 실행 단계(값 할당)** 순서로 진행한다. 선언이 먼저 등록되기 때문에 호이스팅과 TDZ가 생긴다.

이어지는 노트: [렉시컬 스코프와 스코프 체인](./js-lexical-scope.md) → [클로저](./js-closure.md)

## 1. 왜 필요한가

```js
console.log(a); // undefined
var a = 1;

console.log(b); // ReferenceError
let b = 1;
```

위에서 아래로 한 줄씩 실행된다고만 생각하면 둘 다 에러여야 한다. 그런데 `var`는 `undefined`가 나오고 `let`은 에러가 난다. 엔진이 코드를 실행하기 **전에** 선언을 먼저 훑는 단계가 있기 때문이다. 이 단계를 알아야 스코프와 클로저도 설명된다.

## 2. 핵심 동작 원리

### 2-1. JS는 인터프리터 언어? → 아니다

요즘 엔진(V8 기준)은 실행 직전에 컴파일하는 **JIT** 방식이다.

1. **파싱:** 소스를 토큰으로 쪼개고 AST를 만든다. 이때 **어떤 변수가 어느 스코프에 속하는지 확정**된다. 이게 "렉시컬(작성 위치 기준)"의 정체다.
2. **바이트코드 생성 (Ignition):** AST를 바이트코드로 바꿔 바로 실행한다.
3. **최적화 (TurboFan):** 자주 도는 함수는 기계어로 다시 컴파일한다. 타입 가정이 깨지면 바이트코드로 되돌아간다(deopt).

렉시컬 환경과 직결되는 건 1번이다. 2, 3번은 성능 이야기라서 "왜 객체 모양을 바꾸면 느려지지?" 같은 질문이 생길 때 보면 된다.

### 2-2. 실행 컨텍스트의 두 단계

함수가 호출되면 실행 컨텍스트가 만들어져 콜 스택에 쌓이고, 두 단계로 진행된다.

1. **생성 단계:** 환경 레코드에 선언을 먼저 등록한다.
   - `var` → 등록하고 `undefined`로 초기화
   - `let`, `const` → 등록만 하고 **초기화하지 않음**
   - 함수 선언 → 함수 전체를 등록
2. **실행 단계:** 코드를 한 줄씩 돌며 값을 할당한다.

```mermaid
flowchart LR
  A["함수 호출"] --> B["생성 단계<br/>var a = undefined<br/>let b = (초기화 전)"]
  B --> C["실행 단계<br/>a = 1, b = 1 할당"]
  C --> D["종료<br/>콜 스택에서 제거"]
```

### 2-3. 호이스팅과 TDZ

```js
function f() {
  console.log(a); // undefined        (var: 이미 undefined로 초기화됨)
  var a = 1;
}
function g() {
  console.log(b); // ReferenceError: Cannot access 'b' before initialization
  let b = 1;      //                  (let: 초기화 전 = TDZ)
}
```

- 선언이 위로 끌어올려진 것처럼 보이는 현상이 **호이스팅**이다. 실제로 코드가 움직이는 게 아니라 생성 단계에서 먼저 등록될 뿐이다.
- `let`·`const`도 호이스팅은 된다. 다만 초기화 전이라 접근하면 에러가 나는데, 이 구간이 **TDZ**다.
- `const q;`처럼 값 없이 선언하면 `SyntaxError: Missing initializer in const declaration`. `const`는 선언과 동시에 초기화해야 한다.

### 2-4. 실행되지 않는 블록의 선언도 등록된다

```js
function h() {
  if (false) { var z = 1; }
  console.log(z); // undefined (ReferenceError 아님)
}
```

생성 단계는 코드를 실행하지 않고 선언만 훑는다. 그래서 `if (false)` 안의 `var`도 함수 환경에 등록된다. 할당(`= 1`)은 실행 단계의 일이라 일어나지 않는다.

### 2-5. 덤: 콘솔에 찍히는 `undefined`는 버그가 아니다

개발자 도구나 Node REPL은 입력한 문장의 **결과값**을 출력한다. 반환값 없는 함수 호출이나 `const k = 1` 같은 선언문은 결과가 없어서 `undefined`가 찍힌다. `console.log`가 출력한 값과는 별개다.

## 3. 스스로 답해보기
- [ ] Q1. 선언 줄 위에서 `var`를 읽으면 `undefined`, `let`을 읽으면 ReferenceError가 나는 이유를 두 단계로 설명하면?
- [ ] Q2. `let`은 호이스팅되지 않는다는 말은 맞는가?
- [ ] Q3. `if (false) { var z = 1; }` 뒤에서 `z`를 읽으면 무엇이 나오고, 왜인가?

## 참고
- [ECMAScript Spec: Execution Contexts](https://tc39.es/ecma262/#sec-execution-contexts)
- [MDN: Hoisting](https://developer.mozilla.org/en-US/docs/Glossary/Hoisting)
- [V8 Blog: Ignition and TurboFan](https://v8.dev/blog/launching-ignition-and-turbofan)

> 본문 코드의 출력은 Node.js v22에서 직접 실행해 확인했다.

---

**약어 풀이**

- **JS**: JavaScript
- **JIT**: Just-In-Time. 실행 시점에 컴파일하는 방식
- **V8**: 크롬과 Node.js가 쓰는 JS 엔진
- **AST**: Abstract Syntax Tree. 소스 코드의 문법 구조를 나타낸 트리
- **deopt**: deoptimization. 최적화한 기계어를 버리고 바이트코드로 되돌아가는 것
- **TDZ**: Temporal Dead Zone. 선언은 됐지만 초기화 전이라 접근하면 에러가 나는 구간
- **REPL**: Read-Eval-Print Loop. 한 줄씩 입력하면 바로 실행하고 결과를 보여주는 대화형 환경
- **MDN**: MDN Web Docs (옛 Mozilla Developer Network). 웹 기술 공식 문서 사이트
