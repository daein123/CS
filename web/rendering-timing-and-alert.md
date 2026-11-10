---
title: 브라우저 렌더링 타이밍과 alert
category: web
tags: [browser, rendering, event-loop, alert, requestAnimationFrame, dialog]
created: 2026-11-10
updated: 2026-11-10
---

# 브라우저 렌더링 타이밍과 alert

> **한 줄 요약:** 브라우저는 **실행 중인 JS 태스크가 끝난 뒤에야** 화면을 그릴 기회를 얻는다. `alert`는 그 태스크 한가운데서 메인 스레드를 멈추기 때문에, 그 전에 렌더링 기회가 한 번이라도 지나갔느냐에 따라 화면이 보이기도 하고 안 보이기도 한다.

## 1. 왜 필요한가

처음 정리한 내용은 이랬다.

> 화면 그리기는 모니터 주사율에 따라 주기가 대략 정해지고, 페이지 부하나 렌더링 양에 영향을 받는다. 페이지 생성 후 `alert`를 띄우면, 렌더링이 아직 안 끝나서 페이지가 안 보일 수도 있고 이미 끝나서 보일 수도 있다.

방향은 맞다. 다만 "될 수도 있고 안 될 수도 있다"를 **운**으로 남겨 두면 버그를 재현하지도, 고치지도 못한다. 이건 **이벤트 루프의 실행 순서**와 **브라우저 구현 차이**로 설명된다.

## 2. 핵심 동작 원리

### 2-1. 이벤트 루프 한 바퀴: 렌더링은 맨 뒤에 온다

```mermaid
flowchart TD
  A["1. 태스크 하나 실행<br/>(스크립트, 이벤트 핸들러, setTimeout 콜백)"] --> B["2. 마이크로태스크 전부 비우기<br/>(Promise.then, queueMicrotask)"]
  B --> C{"3. 지금 렌더링 기회인가?<br/>(vsync 시점 + 바뀐 게 있음)"}
  C -- 아니오 --> A
  C -- 예 --> D["4. requestAnimationFrame 콜백"]
  D --> E["5. 스타일 계산 → 레이아웃 → 페인트"]
  E --> F["6. 합성(Composite) 후 화면에 표시"]
  F --> A
```

- JS는 메인 스레드에서 돈다. 렌더링(스타일, 레이아웃, 페인트)도 같은 메인 스레드에서 한다.
- 그래서 **태스크 하나가 끝날 때까지는 절대 그리지 않는다.** DOM을 100번 바꿔도 태스크가 안 끝났으면 화면은 그대로다.
- 렌더링 기회는 "매 바퀴"가 아니라 **vsync 시점에, 바뀐 게 있을 때만** 온다.

### 2-2. 주사율은 "주기"가 아니라 "상한"이다

| 처음 생각 | 더 정확한 표현 |
|---|---|
| 주사율에 따라 그리는 주기가 정해진다 | 주사율이 **최대 빈도**를 정한다 (60Hz면 약 16.7ms에 한 번까지) |
| 부하가 크면 영향을 받는다 | 태스크가 16.7ms를 넘기면 그 사이의 렌더링 기회를 **건너뛴다** (프레임 드랍) |
| (없음) | 바뀐 게 없으면 렌더링 단계 자체를 생략한다 |
| (없음) | 백그라운드 탭에서는 렌더링과 rAF가 멈추거나 크게 늦춰진다 |

### 2-3. alert는 태스크 한가운데서 멈춘다

`alert`는 **동기 호출**이다. 사용자가 확인을 누를 때까지 그 줄에서 JS가 멈추고, 태스크도 끝나지 않는다.

```mermaid
sequenceDiagram
  participant JS as 메인 스레드 (JS)
  participant R as 렌더링
  participant U as 사용자
  JS->>JS: document.body.innerHTML = "안녕"
  JS->>U: alert("완료")  ← 여기서 멈춤
  Note over JS,R: 태스크가 안 끝났으니<br/>렌더링 기회가 오지 않음
  U->>JS: 확인 클릭
  JS->>JS: 태스크 종료
  JS->>R: 이제서야 "안녕"이 그려짐
```

그런데 스펙(HTML Living Standard)의 `alert`는 멈추기 직전에 **"필요하면 렌더링을 갱신해도 된다(If necessary, update the rendering)"** 고 허용만 해 둔다. 의무가 아니다. 그래서:

- 어떤 브라우저는 `alert` 직전에 바뀐 DOM을 그려 주고,
- 어떤 브라우저는 안 그린 채로 대화상자를 띄운다.
- 같은 브라우저라도 버전이나 상황(첫 페인트 전인지 등)에 따라 다를 수 있다.

**"될 수도 안 될 수도"의 정체는 이 두 가지다.** ① `alert` 전에 렌더링 기회가 지나갔는지(호출 시점), ② 브라우저가 스펙의 선택 사항을 쓰는지(구현 차이).

### 2-4. 호출 시점별로 보면

| alert 호출 위치 | 화면 상태 | 이유 |
|---|---|---|
| `<head>` 안의 동기 `<script>` | 빈 화면 | `<body>`를 아직 파싱도 안 했다. 그릴 DOM이 없다 |
| `<body>` 끝의 동기 `<script>` | 보장 안 됨 | DOM은 있지만 첫 페인트 전일 수 있다 |
| `DOMContentLoaded` 핸들러 | 보장 안 됨 | DOM 완성 시점일 뿐, 페인트 완료 신호가 아니다 |
| `load` 핸들러 | 보일 가능성 높음 | 보통 그 전에 페인트가 있었지만 역시 보장은 아니다 |
| 클릭 핸들러 안에서 DOM 변경 직후 | 변경 전 화면일 수 있음 | 같은 태스크 안이라 아직 렌더링 기회가 없었다 |
| 한 프레임 뒤로 미룬 뒤 (아래 3절) | 보임 | 렌더링 기회를 한 번 확실히 지나보냈다 |

핵심: **`DOMContentLoaded`도 `load`도 "그려졌다"는 이벤트가 아니다.** 브라우저에는 "페인트가 끝났다"를 알려 주는 표준 이벤트가 없다.

## 3. 트레이드오프 / 비교

"그려진 뒤에 띄우기" 방법들:

| 방법 | 동작 | 평가 |
|---|---|---|
| `setTimeout(fn, 0)` | 다음 태스크로 미룸 | **불충분.** 다음 태스크가 렌더링 기회보다 먼저 올 수 있다 |
| `requestAnimationFrame(fn)` | 다음 렌더링 직전에 실행 | **불충분.** rAF는 페인트 *전*에 돈다. 여기서 alert하면 페인트 직전에 멈춘다 |
| `requestAnimationFrame(() => setTimeout(fn))` | rAF로 이번 프레임에 들어간 뒤, 페인트 다음 태스크로 미룸 | 흔히 쓰는 방법. 대부분 페인트 뒤에 실행된다 |
| `requestAnimationFrame(() => requestAnimationFrame(fn))` (double rAF) | 다음 프레임의 rAF에서 실행 | 한 프레임은 확실히 지나간다. 단 백그라운드 탭에서는 rAF가 멈춰 영영 안 돌 수 있다 |
| `alert` 대신 `<dialog>`/토스트 | 메인 스레드를 막지 않음 | **실무 정답.** 타이밍 문제 자체가 사라진다 |

```js
// 렌더링 뒤로 미루는 헬퍼
function afterPaint(fn) {
  requestAnimationFrame(() => setTimeout(fn, 0));
}

document.body.textContent = "저장 완료";
afterPaint(() => alert("저장되었습니다"));
```

## 4. 실무에서는

### 4-1. 직접 확인해 보기

브라우저마다 다르니 외우지 말고 돌려 본다. 크롬과 파이어폭스에서 각각 열어 비교한다.

```html
<!doctype html>
<body>
  <p id="msg">처음 상태</p>
  <button id="a">바로 alert</button>
  <button id="b">한 프레임 뒤 alert</button>
  <script>
    a.onclick = () => {
      msg.textContent = "바뀐 상태";
      alert("바로");            // 뒤에 '처음 상태'가 보이면 안 그린 것
    };
    b.onclick = () => {
      msg.textContent = "바뀐 상태";
      requestAnimationFrame(() => setTimeout(() => alert("한 프레임 뒤")));
    };
  </script>
</body>
```

DevTools Performance 패널로 녹화하면 태스크 블록 뒤에 Recalculate Style, Layout, Paint가 붙는 걸 눈으로 볼 수 있다.

### 4-2. 요즘 관점에서 alert를 피하는 이유

- **메인 스레드를 통째로 막는다.** 그동안 렌더링, 애니메이션, 입력 처리가 다 멈춘다. 2-3절 문제의 근원이다.
- **꾸밀 수 없다.** 문구, 버튼, 디자인을 바꿀 수 없고 브라우저마다 생김새가 다르다.
- **브라우저가 제한한다.** 크로스 오리진 iframe에서의 `alert`는 크롬에서 막혔고, 반복되면 "이 페이지의 대화상자 차단" 옵션이 뜬다.
- **대안:** 확인이 필요하면 `<dialog>` + `showModal()`(모달, 포커스 가두기, Esc 닫기가 기본 제공), 단순 알림이면 토스트 UI.

```js
const dlg = document.querySelector("dialog");
dlg.showModal();              // JS는 멈추지 않고 다음 줄로 진행
dlg.addEventListener("close", () => console.log(dlg.returnValue));
```

### 4-3. 같은 원리가 나오는 다른 장면

- 로딩 스피너를 켜고 바로 무거운 동기 작업을 하면 스피너가 안 보인다. 이유가 똑같다. 작업을 쪼개거나(`setTimeout`, `scheduler.yield()`) Web Worker로 보낸다.
- `getBoundingClientRect()`나 `offsetHeight`를 읽으면 브라우저가 레이아웃을 **강제로 즉시** 계산한다(강제 동기 레이아웃). 레이아웃은 당겨지지만 페인트까지 당겨지지는 않는다.

## 5. 스스로 답해보기

- [ ] Q1. 클릭 핸들러에서 DOM을 바꾸고 바로 `alert`를 부르면 왜 바뀐 화면이 안 보일 수 있나?
- [ ] Q2. `requestAnimationFrame` 안에서 `alert`를 부르면 페인트 뒤인가 앞인가?
- [ ] Q3. `setTimeout(fn, 0)`만으로 "그린 뒤 실행"이 보장되지 않는 이유는?
- [ ] Q4. 120Hz 모니터에서는 렌더링이 무조건 8.3ms마다 일어나나?
- [ ] Q5. `load` 이벤트가 "화면이 다 그려졌다"는 뜻인가?

## 참고

- [HTML Living Standard: Event loop processing model](https://html.spec.whatwg.org/multipage/webappapis.html#event-loop-processing-model)
- [HTML Living Standard: Simple dialogs (alert)](https://html.spec.whatwg.org/multipage/timers-and-user-prompts.html#simple-dialogs)
- [MDN: The dialog element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dialog)
- [MDN: requestAnimationFrame](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame)
- 관련 노트: JS 이벤트 루프 자체는 `language/`에 따로 정리 예정

---

**약어 풀이**

- **JS**: JavaScript. 브라우저에서 도는 프로그래밍 언어
- **DOM**: Document Object Model. HTML을 JS가 다룰 수 있게 만든 트리 구조
- **rAF**: requestAnimationFrame. 다음 렌더링 직전에 콜백을 실행하는 API
- **vsync**: vertical synchronization(수직 동기화). 모니터가 화면을 새로 그리는 신호 주기
- **Hz**: Hertz. 1초에 몇 번 반복하는지 (60Hz = 초당 60번)
- **UI**: User Interface. 사용자 인터페이스
- **HTML**: HyperText Markup Language. 웹 문서 구조를 표현하는 언어
- **MDN**: MDN Web Docs (옛 Mozilla Developer Network). 웹 기술 공식급 문서
- **DevTools**: Developer Tools. 브라우저 개발자 도구
