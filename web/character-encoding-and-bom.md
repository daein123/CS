---
title: 인코딩 깨짐과 BOM
category: web
tags: [encoding, charset, utf-8, euc-kr, bom, mojibake]
created: 2026-11-30
updated: 2026-11-30
---

# 인코딩 깨짐과 BOM

> **한 줄 요약:** 파일은 그냥 바이트 덩어리다. 글자가 깨지는 건 대부분 **저장할 때(인코딩)와 읽을 때(디코딩) 쓴 규칙이 달라서**이고, BOM은 그 규칙을 파일 맨 앞에 적어 두는 몇 바이트짜리 표식이다.

## 1. 왜 필요한가

처음 세운 가설은 이랬다.

> 1. 파일은 저장할 때 지정하는 인코딩이 존재한다. HTML의 경우는 meta 태그의 charset인가?
> 2. 해당 인코더에 등록되어 있지 않은 문자의 경우가 깨짐을 발생시키는 원인이다.

**반만 맞다.**

| 가설 | 판정 | 바로잡은 내용 |
|---|---|---|
| 1. meta charset이 저장 인코딩이다 | ✗ | 저장 인코딩은 **에디터가 저장 순간** 정한다. meta는 "이렇게 읽어라"라는 **선언**일 뿐 |
| 2. 미등록 문자가 깨짐의 원인이다 | △ | 그건 **데이터 손실**이라는 별개 현상. 흔한 깨짐의 주원인은 **인코딩/디코딩 불일치** |

컴퓨터는 글자가 아니라 바이트만 저장한다. 같은 바이트 `C7 D1`이 EUC-KR 규칙으로는 `한`이지만 UTF-8 규칙으로는 의미 없는 바이트다. 그래서 **어떤 규칙으로 저장했는지**를 읽는 쪽이 알아야 한다.

## 2. 핵심 동작 원리

### 2-1. 깨짐(mojibake) = 인코딩과 디코딩의 불일치

```mermaid
flowchart LR
  A["'한글'"] -- "UTF-8로 저장" --> B["ED 95 9C EA B8 80"]
  B -- "UTF-8로 읽기" --> C["'한글' ✅"]
  B -- "CP949로 읽기" --> D["'�븳湲�' ❌"]
```

- `한`은 UTF-8에서 `ED 95 9C` 3바이트, EUC-KR(CP949)에서는 `C7 D1` 2바이트다.
- UTF-8 바이트를 CP949로 읽으면 2바이트씩 끊어서 해석하므로 엉뚱한 글자가 나온다.
- 실제로 돌려 본 결과 (Python):

```python
'한글'.encode('utf-8').decode('cp949', errors='replace')   # '�븳湲�'
'인코딩'.encode('utf-8').decode('cp949', errors='replace') # '�씤肄붾뵫'
'한글'.encode('euc-kr').decode('utf-8', errors='replace')  # '�ѱ�'
```

- 핵심: **바이트는 멀쩡하다.** 읽는 쪽 설정만 맞추면 그대로 복구된다.
- 단, 깨진 문자열을 **다시 저장**하면 `�`(U+FFFD) 자체가 저장되어 원본을 잃는다. 이중 인코딩이 그래서 위험하다.

### 2-2. 표현 불가 문자 = 저장 순간의 영구 손실

가설 2가 말한 상황은 이쪽이다.

```python
'😀'.encode('euc-kr', errors='replace')  # b'?'
```

- EUC-KR에는 이모지가 없다. 저장 순간 `?`(0x3F)로 바뀌고 **원래 문자는 사라진다.**
- 읽는 쪽 설정을 어떻게 바꿔도 복구할 수 없다.
- 도구마다 동작이 다르다. Java `getBytes()`는 조용히 `?`로 바꾸고, Python은 기본값이 예외(`UnicodeEncodeError`)다. **조용히 바꾸는 쪽이 더 위험하다.**

| 구분 | 깨짐 (mojibake) | 문자 손실 |
|---|---|---|
| 언제 생기나 | 읽을 때 | 저장할 때 |
| 원인 | 인코딩 ≠ 디코딩 | 대상 인코딩에 문자가 없음 |
| 보이는 모습 | `�븳湲�` 같은 엉뚱한 글자 | `?` |
| 복구 | 설정 맞추면 가능 | 불가능 |

### 2-3. 브라우저는 무엇을 보고 인코딩을 정하나

`<meta charset>`은 여러 단서 중 **세 번째**다. HTML 표준(WHATWG)의 우선순위:

1. **BOM**: 파일 맨 앞 바이트
2. **HTTP 응답 헤더**: `Content-Type: text/html; charset=UTF-8`
3. **`<meta charset="UTF-8">`**: 문서 앞쪽 1024바이트 안에 있어야 인식
4. 다 없으면 브라우저가 추측 (한국어 환경이면 EUC-KR로 추측하기도 함)

- 서버(Spring, Nginx)가 헤더에 다른 charset을 주면 **meta는 무시된다.**
- 그래서 "meta에 UTF-8 써 놨는데 왜 깨지지?"의 답은 보통 파일 저장 인코딩이나 응답 헤더다.

### 2-4. BOM (Byte Order Mark)

파일 맨 앞에 붙는, 화면에 안 보이는 표식이다. 문자 U+FEFF를 각 인코딩으로 저장한 바이트다.

| 인코딩 | BOM 바이트 |
|---|---|
| UTF-8 | `EF BB BF` |
| UTF-16 LE | `FF FE` |
| UTF-16 BE | `FE FF` |

- **원래 목적:** UTF-16은 2바이트 단위라서, 큰 바이트부터 읽을지 작은 바이트부터 읽을지(엔디언)를 알려 줘야 했다.
- **UTF-8에서는:** 바이트 순서가 고정이라 필요 없다. 그냥 "나 UTF-8이야"라는 서명 역할만 한다.
- **현재 표준:** UTF-8은 **BOM 없이** 저장한다. VS Code 기본값도 BOM 없는 UTF-8이다.

## 3. 스스로 답해보기
- [ ] Q1. `<meta charset="UTF-8">`을 썼는데도 한글이 깨진다. 의심할 곳 두 군데는?
- [ ] Q2. 글자가 `�븳湲�`로 보이는 경우와 `?`로 보이는 경우, 각각 복구 가능한가? 이유는?
- [ ] Q3. UTF-8에는 왜 BOM이 원래 필요 없는가?

## 참고
- [WHATWG HTML Standard: Determining the character encoding](https://html.spec.whatwg.org/multipage/parsing.html#determining-the-character-encoding)
- [WHATWG Encoding Standard](https://encoding.spec.whatwg.org/)
- [Unicode FAQ: UTF-8, UTF-16, UTF-32 & BOM](https://www.unicode.org/faq/utf_bom.html)

---

**약어 풀이**

- **BOM**: Byte Order Mark. 파일 맨 앞에서 인코딩과 바이트 순서를 알려 주는 표식
- **UTF-8 / UTF-16**: Unicode Transformation Format 8-bit / 16-bit. 유니코드를 바이트로 바꾸는 규칙
- **EUC-KR**: Extended Unix Code-Korean. 한국어용 2바이트 인코딩
- **CP949**: Code Page 949. EUC-KR을 확장한 MS Windows 한국어 인코딩
- **LE / BE**: Little Endian / Big Endian. 작은 바이트부터 저장하는지, 큰 바이트부터 저장하는지
- **mojibake**: 文字化け(일본어 "모지바케"). 인코딩 불일치로 글자가 깨진 결과
- **HTML**: HyperText Markup Language. 웹 문서 구조를 표현하는 언어
- **HTTP**: HyperText Transfer Protocol. 웹에서 데이터를 주고받는 규약
- **WHATWG**: Web Hypertext Application Technology Working Group. HTML 표준을 만드는 단체
- **MS**: Microsoft
