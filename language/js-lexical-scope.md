---
title: JS 렉시컬 스코프와 스코프 체인
category: language
tags: [javascript, lexical-environment, lexical-scope, scope-chain, shadowing]
created: 2026-11-30
updated: 2026-11-30
---

# JS 렉시컬 스코프와 스코프 체인

> **한 줄 요약:** 변수의 유효 범위는 **코드를 작성한 위치**로 정해진다. 각 범위는 렉시컬 환경(변수 저장소 + 바깥 포인터)으로 만들어지고, 바깥 포인터를 따라 변수를 찾는 연결이 스코프 체인이다.

앞 노트: [실행 컨텍스트와 호이스팅](./js-execution-context.md) · 이어지는 노트: [클로저](./js-closure.md)

## 1. 왜 필요한가

```js
const x = 'global';
function show() { console.log(x); }
function run() { const x = 'local'; show(); }
run(); // 'global'
```

`show`를 `run` 안에서 호출했는데 `run`의 `x`가 아니라 전역 `x`가 나온다. 변수를 **어디서 호출했는지가 아니라 어디서 정의했는지**로 찾기 때문이다. 이 규칙이 렉시컬 스코프이고, 클로저가 가능한 근거다.

호출 위치로 정하는 방식은 동적 스코프라고 하는데, JS는 이 방식이 아니다.

## 2. 핵심 동작 원리

### 2-1. 렉시컬 환경 = 환경 레코드 + Outer

렉시컬 환경은 "이 범위에 어떤 변수가 있고, 바깥 범위는 누구인가"를 담은 객체다.

1. **환경 레코드(Environment Record):** 이 스코프의 변수, 함수 이름과 값을 담는 저장소
2. **외부 참조(Outer):** 바깥 렉시컬 환경을 가리키는 포인터

함수, 블록(`{}` 안의 `let`/`const`), 모듈, 전역마다 하나씩 생긴다.

### 2-2. 스코프 체인

```js
const g = 'G';
function outer() {
  const o = 'O';
  function inner() {
    const i = 'I';
    console.log(i, o, g); // I O G
  }
  inner();
}
outer();
```

`inner()`가 실행되는 순간의 사슬:

```mermaid
flowchart LR
  I["inner 환경<br/>레코드: { i }"] -- Outer --> O["outer 환경<br/>레코드: { o, inner }"]
  O -- Outer --> G["전역 환경<br/>레코드: { g, outer }"]
  G -- Outer --> N["null"]
```

- 변수를 찾을 때는 현재 레코드부터 보고, 없으면 Outer를 따라 올라간다. `null`까지 가도 없으면 ReferenceError.
- Outer는 **한 단계 위만** 가리킨다. 그래도 끝까지 찾을 수 있는 건 각 환경이 또 자기 Outer를 갖기 때문이다. **연결 리스트**를 따라가는 구조와 같다.
- 안쪽일수록 사슬이 길어서 더 많이 본다. `inner`는 `i, o, g`를 모두 보지만 `outer`는 `o, g`만 보고 `i`는 못 본다. `g`를 찾는 것만 보면 둘 다 결국 전역까지 올라가니 같다.

### 2-3. Outer는 언제 정해지나 (핵심)

1. `inner` 함수가 **만들어질 때** 현재 환경(outer 환경)이 `inner.[[Environment]]`에 저장된다.
2. `inner`가 **호출될 때** 새 환경이 생기고, 그 Outer에 1번에서 저장한 값이 들어간다.

그래서 Outer는 호출 위치가 아니라 **정의 위치**로 정해진다. 이게 렉시컬 스코프의 실체다.

`[[ ]]`는 명세가 엔진 내부 상태를 설명할 때 쓰는 **내부 슬롯** 표기다. JS 코드로 직접 접근할 수는 없고, 크롬 개발자 도구에서 함수를 펼치면 `[[Scopes]]`로 살짝 보인다. 다른 슬롯은 [클로저 노트](./js-closure.md)에 정리했다.

### 2-4. 스코프가 생기는 단위 (안쪽 → 바깥)

| 단위 | 범위 | 비고 |
|---|---|---|
| 블록 | `{}`, `if`, `for`, `try` 안의 `let`·`const`·`class` | `var`는 블록을 무시한다 |
| 함수 | 함수 본문 | `var`가 퍼지는 한계 |
| 모듈 | ES 모듈 파일 하나 | `export`하지 않으면 밖에서 안 보인다 |
| 전역 | 프로그램 전체 | 브라우저 일반 스크립트는 `var`·함수 선언이 `window`에 붙고, `let`·`const`는 스크립트 공유 영역에 들어간다 |

안쪽에서 바깥은 볼 수 있지만, 바깥에서 안쪽은 볼 수 없다.

**헷갈리는 예외: `this`는 렉시컬이 아니다.** 일반 함수의 `this`는 호출 방식으로 정해진다. 화살표 함수의 `this`만 렉시컬이다.

### 2-5. var vs const: 블록 밖으로 새느냐

```js
if (true) { var v = 1; const c = 2; }
v; // 1
c; // ReferenceError: c is not defined
```

- 블록 안의 `var`는 **가장 가까운 함수**, 함수가 없으면 **전역**에 속한다.
- ES 모듈 최상단의 `var`는 **전역 객체에 붙지 않는다.** 모듈 스코프에 속하기 때문이다. (`.mjs`에서 `var mv = 1; globalThis.mv` → `undefined`)
- 그래서 요즘은 `var`를 쓰지 않고 `const`를 기본으로, 재할당이 필요할 때만 `let`을 쓴다.

### 2-6. 섀도잉과 호이스팅 함정

직접 단 주석 세 개가 모두 조금씩 틀렸던 코드다.

```js
var a = 1;            // ① 전역 스코프 (함수 스코프 아님)
const outerConst = 2; // ② 전역 스코프. aa 안에서도 보인다
function aa() {
  console.log(a);     // undefined  ← 바깥 1이 아님!
  var a = 3;          // ③ aa의 함수 스코프
  const b = 4;        //    aa 본문 블록 (사실상 a와 같은 범위)
  console.log(outerConst); // 2
}
aa();
console.log(a); // 1  (바깥 a는 그대로)
```

| 처음 생각 | 바로잡은 내용 |
|---|---|
| ① 맨 위 `var a`는 함수 스코프 | 함수 밖이니 **전역 스코프**. 브라우저 일반 스크립트라면 `window.a`로도 붙는다 |
| ② `const`는 함수 안까지 안 퍼진다 | **퍼진다.** 블록 스코프는 "블록 **밖으로** 못 나간다"는 뜻이지, 안쪽 함수가 못 본다는 뜻이 아니다 |
| ③ 함수 안 `var a`와 `const b`는 범위가 다르다 | 함수 본문 자체가 블록이라 **둘 다 `aa` 안에서만** 보인다. 차이는 안에 `if`/`for` 블록을 하나 더 만들 때 드러난다 |

- **섀도잉(shadowing):** 안쪽에 같은 이름이 있으면 바깥 변수를 **가린다.** 이름만 같은 별개 변수라 안쪽에서 바꿔도 바깥은 그대로다.
- **함정:** 안쪽 `var a`가 생성 단계에서 `undefined`로 등록되므로([호이스팅](./js-execution-context.md)), 선언 줄 위에서 읽어도 바깥 `1`이 아니라 `undefined`가 나온다. 안쪽이 `let`이었다면 ReferenceError(TDZ).
- 섀도잉은 버그 원인이 되기 쉬워서 ESLint `no-shadow` 규칙으로 막는 팀이 많다.

## 3. 스스로 답해보기
- [ ] Q1. 1장의 `run()`이 `'global'`을 찍는 이유를 Outer가 정해지는 시점으로 설명하면?
- [ ] Q2. Outer는 한 단계 위만 가리키는데 어떻게 전역 변수까지 찾을 수 있는가?
- [ ] Q3. 블록 스코프인 `const`를 안쪽 함수가 읽을 수 있는 이유는?
- [ ] Q4. `aa()` 첫 줄의 `console.log(a)`가 `1`이 아니라 `undefined`인 이유는?

## 참고
- [ECMAScript Spec: Environment Records](https://tc39.es/ecma262/#sec-environment-records)
- [MDN: Scope](https://developer.mozilla.org/en-US/docs/Glossary/Scope)
- [ESLint: no-shadow](https://eslint.org/docs/latest/rules/no-shadow)

> 본문 코드의 출력은 Node.js v22에서 직접 실행해 확인했다.

---

**약어 풀이**

- **JS**: JavaScript
- **ES**: ECMAScript. JavaScript의 표준 명세
- **TDZ**: Temporal Dead Zone. 선언은 됐지만 초기화 전이라 접근하면 에러가 나는 구간
- **ESLint**: ECMAScript Lint. JS 코드의 문제를 검사하는 도구
- **MDN**: MDN Web Docs (옛 Mozilla Developer Network). 웹 기술 공식 문서 사이트
