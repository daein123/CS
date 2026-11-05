---
title: XML 파싱 원리와 DOM·SAX·StAX
category: language
tags: [parsing, xml, dom, sax, stax, java, jackson]
created: 2026-11-05
updated: 2026-11-05
---

# XML 파싱 원리와 DOM·SAX·StAX

> **한 줄 요약:** 파싱은 글자를 토큰으로 자르고(렉싱) 문법에 맞춰 구조로 묶는(파싱) 일이다. **DOM**은 그 결과를 트리로 메모리에 쌓아 두고, **SAX**는 이벤트로 흘려보낸다.

발음: SAX는 영어권에서 보통 "색스", 국내에서는 "삭스"라고도 많이 부른다.

## 1. 왜 필요한가

- `<book id="1">자바</book>`은 프로그램 입장에서 그냥 문자열이다. "book 요소의 id 속성 값"을 꺼내려면 문자열을 **구조**로 바꿔야 한다.
- 정규식으로 태그를 뽑으면 중첩, 주석, CDATA, 이스케이프(`&lt;`)에서 금방 깨진다. 중첩 구조는 정규 언어가 아니라서 정규식으로는 원리상 다 못 다룬다.
- 그래서 문법을 아는 **파서**가 필요하다. 파서가 결과를 어떻게 넘겨주느냐에 따라 DOM과 SAX로 나뉜다.

## 2. 핵심 동작 원리

### 2-1. 파싱은 두 단계

```mermaid
flowchart LR
  A["문자열<br/>&lt;book id=&quot;1&quot;&gt;자바&lt;/book&gt;"] --> B["1. 렉서<br/>(토큰화)"]
  B --> C["토큰 열"]
  C --> D["2. 파서<br/>(스택으로 구조 검사)"]
  D --> E["DOM: 트리 반환"]
  D --> F["SAX: 이벤트 콜백"]
```

**1단계: 렉싱(토큰화).** 문자를 하나씩 읽으며 의미 있는 조각으로 자른다.

```
<  book  id  =  "1"  >  자바  </  book  >
```

보통 **상태 기계**로 구현한다. "태그 밖", "태그 이름 읽는 중", "속성값 읽는 중" 같은 상태를 두고, 글자 하나마다 다음 상태로 넘어간다. 예를 들어 "태그 밖"에서 `<`를 만나면 "태그 이름 읽는 중"으로 바뀐다.

**2단계: 파싱(구조화).** 토큰을 문법 규칙에 맞춘다. XML은 태그가 중첩되므로 **스택**을 쓴다.

1. 여는 태그 `<book>`이 나오면 push
2. 닫는 태그 `</book>`이 나오면 pop해서 이름이 같은지 확인. 다르면 **not well-formed** 에러
3. 문서가 끝났는데 스택이 비어 있지 않으면 역시 에러

괄호 짝 맞추기 문제가 사실상 파싱의 축소판이다.

```java
// 태그 짝만 검사하는 최소 예시 (속성, 주석, self-closing 등은 생략)
static boolean isWellFormed(List<String> tags) {   // 예: ["<a>", "<b>", "</b>", "</a>"]
    Deque<String> stack = new ArrayDeque<>();
    for (String t : tags) {
        if (t.startsWith("</")) {
            String name = t.substring(2, t.length() - 1);
            if (stack.isEmpty() || !stack.pop().equals(name)) return false;
        } else {
            stack.push(t.substring(1, t.length() - 1));
        }
    }
    return stack.isEmpty();
}
```

### 2-2. 결과를 넘기는 방식이 DOM과 SAX의 차이

**앞단(렉싱과 스택 검사)은 같고, 결과를 쌓아 두느냐 흘려보내느냐만 다르다.**

```mermaid
sequenceDiagram
  participant P as 파서
  participant D as DOM 빌더
  participant H as SAX 핸들러(내 코드)
  Note over P: <book> 읽음 (push)
  P->>D: 노드 생성 후 부모에 붙임
  P->>H: startElement("book")
  Note over P: "자바" 읽음
  P->>D: 텍스트 노드 붙임
  P->>H: characters("자바")
  Note over P: </book> 읽음 (pop)
  P->>H: endElement("book")
  Note over D: 문서 끝나면 트리 전체 반환
```

- **DOM:** push할 때 노드를 만들어 부모에 붙인다. 끝나면 트리 전체를 돌려준다. 실제로 많은 DOM 빌더가 내부에서 SAX 같은 이벤트를 받아 트리를 만든다.
- **SAX:** 노드를 만들지 않는다. 이벤트를 불러 주고 바로 잊는다. 그래서 메모리를 거의 안 쓴다.

### 2-3. 직접 짜 본다면: 재귀 하향 파싱

문법 규칙 하나를 함수 하나로 만든다. `element := '<' name '>' content '</' name '>'`이면 `parseElement()`가 `content` 안에서 다시 `parseElement()`를 부른다. 이때 **스택은 호출 스택이 대신**한다. JSON 파서, 컴파일러, 브라우저 HTML 파서도 "렉서 → 파서 → 트리(AST)" 구조는 같다.

## 3. 트레이드오프 / 비교

| 항목 | DOM | SAX (push) | StAX (pull) |
|---|---|---|---|
| 메모리 | 큼. 파일 크기의 몇 배 | 작음 (스트리밍) | 작음 (스트리밍) |
| 접근 | 아무 데나, 몇 번이든 | 앞으로만, 한 번 | 앞으로만, 한 번 |
| 수정/쓰기 | 가능 | 불가 (읽기 전용) | 읽기, 쓰기(`XMLStreamWriter`) 가능 |
| 흐름 제어 | 해당 없음 | 파서가 콜백을 밀어 줌 | 내가 `next()`로 당겨 옴 |
| 코드 난이도 | 쉬움 | 상태를 직접 관리해야 해서 번거로움 | SAX보다 읽기 쉬움 |
| 언제 쓰나 | 작은 설정 파일, 수정이 필요할 때 | 대용량을 한 번 훑을 때 | 대용량 + 필요한 부분만 골라 읽을 때 |

**판단 기준:** 파일이 작고(수 MB 이하) 이리저리 찾아보거나 고쳐야 하면 DOM. 수백 MB 로그나 피드처럼 한 번 훑으면 되면 스트리밍. 새로 짠다면 Java에서는 SAX보다 **StAX**가 흐름 제어가 쉬워서 낫다.

## 4. 실무에서는

### 4-1. Java 코드 비교

```java
// DOM: 전체를 트리로
DocumentBuilderFactory f = DocumentBuilderFactory.newInstance();
f.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true); // XXE 방어
Document doc = f.newDocumentBuilder().parse(file);
String title = doc.getElementsByTagName("title").item(0).getTextContent();
```

```java
// SAX: 콜백. 지금 어느 태그 안인지 내가 기억해야 함
SAXParserFactory f = SAXParserFactory.newInstance();
f.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true);
f.newSAXParser().parse(file, new DefaultHandler() {
    private final StringBuilder text = new StringBuilder();
    @Override public void startElement(String uri, String local, String qName, Attributes attrs) {
        text.setLength(0);
    }
    @Override public void characters(char[] ch, int start, int length) {
        text.append(ch, start, length);   // 한 텍스트가 여러 번 나눠 올 수 있음
    }
    @Override public void endElement(String uri, String local, String qName) {
        if (qName.equals("title")) System.out.println(text);
    }
});
```

```java
// StAX: 내가 당겨 옴
XMLInputFactory f = XMLInputFactory.newInstance();
f.setProperty(XMLInputFactory.SUPPORT_DTD, false);   // XXE 방어
XMLStreamReader r = f.createXMLStreamReader(in);
while (r.hasNext()) {
    if (r.next() == XMLStreamConstants.START_ELEMENT && r.getLocalName().equals("title")) {
        System.out.println(r.getElementText());
    }
}
```

### 4-2. 자주 하는 실수

1. **SAX `characters()`가 한 번만 불린다고 가정.** 텍스트 하나가 버퍼 경계에서 여러 번 나눠 올 수 있다. 위처럼 `StringBuilder`에 모았다가 `endElement`에서 쓴다.
2. **XXE를 막지 않음.** Java 기본 XML 파서는 오래도록 외부 엔티티(DTD)를 처리했다. 외부에서 받은 XML이면 `<!ENTITY x SYSTEM "file:///etc/passwd">` 같은 걸로 서버 파일이 새어 나갈 수 있다. 신뢰할 수 없는 입력이면 DTD를 끄는 설정을 반드시 넣는다. OWASP 상위 취약점 목록에도 들어간 적 있는 문제다.
3. **큰 파일을 DOM으로 읽어 OOM.** 노드마다 객체, 문자열, 부모·자식 참조가 붙어서 파일 크기보다 메모리를 훨씬 많이 쓴다. 배치나 업로드 처리에서 터지기 쉽다.

### 4-3. 요즘 관점

- 새 API는 대부분 JSON이라 XML 파서를 직접 고를 일은 줄었다. 그래도 SOAP 연동, 공공데이터 API, RSS, 설정 파일(Maven `pom.xml`, Android 레이아웃) 등에서 XML은 여전히 나온다.
- **개념은 JSON에도 그대로 간다.** Jackson의 `ObjectMapper.readTree()`는 DOM 방식(전체를 `JsonNode` 트리로), `JsonParser`의 `nextToken()`은 StAX 같은 pull 스트리밍이다. 대용량 JSON 배열은 스트리밍으로 한 건씩 읽는다.
- 실무에서 XML을 객체로 바꿀 때는 파서를 직접 쓰기보다 Jackson XML(`XmlMapper`)이나 JAXB(현재 Jakarta XML Binding) 같은 바인딩 라이브러리를 많이 쓴다. 이것들도 내부는 StAX 같은 스트리밍 파서 위에서 돈다.
- **브라우저의 DOM도 같은 개념이다.** HTML을 트리로 올려 둔 것이라 JS로 노드를 찾고 고칠 수 있다. 다만 HTML 파서는 짝이 안 맞아도 에러 대신 고쳐서 트리를 만든다(관대한 파싱). XML은 하나만 틀려도 실패한다.

## 5. 스스로 답해보기

- [ ] Q1. 파싱의 두 단계(렉싱, 파싱)는 각각 무엇을 하나?
- [ ] Q2. XML 태그 중첩 검사에 스택을 쓰는 이유는? 재귀 하향 파서에서는 무엇이 스택 역할을 하나?
- [ ] Q3. DOM과 SAX는 앞단이 같은데 메모리 사용량은 왜 크게 다른가?
- [ ] Q4. 1GB XML에서 특정 태그만 뽑아야 한다. DOM, SAX, StAX 중 무엇을 고르고 왜?
- [ ] Q5. SAX에서 `characters()`를 바로 출력하면 생길 수 있는 버그는?
- [ ] Q6. XXE 공격이 무엇이고 Java에서 어떻게 막나?
- [ ] Q7. Jackson의 `readTree`와 `JsonParser`는 각각 DOM, SAX/StAX 중 어디에 대응하나?

## 참고

- [Java Tutorials: JAXP (DOM, SAX, StAX)](https://docs.oracle.com/javase/tutorial/jaxp/index.html)
- [OWASP XML External Entity Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html)
- [W3C XML 1.0 명세: Well-Formed XML Documents](https://www.w3.org/TR/xml/#sec-well-formed)
- [Jackson Streaming API (jackson-core)](https://github.com/FasterXML/jackson-core)

---

**약어/용어 풀이**

- **XML** (eXtensible Markup Language): 태그로 데이터 구조를 표현하는 마크업 언어
- **DOM** (Document Object Model): 문서를 객체 트리로 나타내는 모델
- **SAX** (Simple API for XML): 파서가 이벤트를 밀어 주는(push) XML 파싱 API
- **StAX** (Streaming API for XML): 내가 이벤트를 당겨 오는(pull) 스트리밍 XML API
- **렉싱**(lexing, lexical analysis): 문자열을 토큰으로 자르는 단계. 하는 쪽을 렉서(lexer)라고 함
- **토큰**(token): 의미를 가진 최소 조각. 태그 이름, `=`, 속성값 등
- **상태 기계**(state machine): 정해진 상태들 사이를 입력에 따라 옮겨 다니는 모델
- **well-formed**: 태그 짝과 중첩이 XML 문법에 맞는 상태
- **재귀 하향 파싱**(recursive descent parsing): 문법 규칙 하나를 함수 하나로 만들어 재귀로 파싱하는 방식
- **AST** (Abstract Syntax Tree): 코드나 문서의 구조를 나타낸 추상 구문 트리
- **CDATA** (Character Data): XML 안에서 `<`, `&`를 이스케이프 없이 쓰게 해 주는 구역
- **DTD** (Document Type Definition): XML 문서 구조와 엔티티를 정의하는 옛 방식의 스키마
- **XXE** (XML eXternal Entity): 외부 엔티티를 이용해 서버 파일을 읽거나 내부망에 요청을 보내게 하는 공격
- **OWASP** (Open Worldwide Application Security Project): 웹 보안 취약점 목록과 가이드를 내는 비영리 단체
- **OOM** (Out Of Memory): 메모리가 모자라서 나는 오류
- **SOAP** (Simple Object Access Protocol): XML 기반의 옛 웹 서비스 프로토콜
- **RSS** (Really Simple Syndication): 블로그, 뉴스 새 글을 XML로 배포하는 형식
- **JAXB** (Jakarta XML Binding, 옛 Java Architecture for XML Binding): XML과 Java 객체를 서로 바꿔 주는 표준 API
- **JAXP** (Java API for XML Processing): DOM, SAX, StAX 파서를 묶은 Java 표준 API
