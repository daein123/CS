---
title: TCP와 UDP
category: network
tags: [tcp, udp, flow-control, sliding-window, quic, http3]
created: 2026-12-04
updated: 2026-12-04
---

# TCP와 UDP

> **한 줄 요약:** TCP는 **연결을 맺고, 번호를 붙이고, 확인(ACK)받아서** 빠짐없이 순서대로 전달한다. UDP는 **확인 없이 보내고 끝**이며, 신뢰성이 필요하면 앱이 직접 만든다.

같이 읽을 노트: [TCP 연결 맺기와 끊기 (3-way / 4-way handshake)](./tcp-handshake.md)

<Illust name="tcp-udp-lanes" caption="TCP는 번호와 ACK로 빠짐없이, UDP는 보내고 끝" />

## 1. 왜 필요한가

IP는 패킷을 "최선을 다해" 목적지까지 보낼 뿐, 유실·중복·순서 뒤바뀜을 책임지지 않는다. 그 위에서 앱이 쓸 수 있게 두 가지 선택지를 준 것이 전송 계층이다.

- **TCP:** "늦더라도 전부, 순서대로" 받아야 하는 경우 (웹 페이지, API 응답, DB 쿼리, 파일)
- **UDP:** "늦게 온 데이터는 쓸모없으니 최신 것만" 받으면 되는 경우 (화상통화, 게임), 또는 왕복 한 번이면 끝나는 짧은 질의 (DNS)

### 1-1. 일상생활 비유

비유는 감을 잡는 도구일 뿐이라 "어디까지 맞는지"를 같이 적었다.

#### TCP ① 전화 통화

<Illust name="tcp-phone" />

- "여보세요?" "네, 들려요?" "네, 잘 들려요" = 3-way handshake
- "방금 뭐라고요?" 하고 다시 말해 달라 함 = 재전송
- 말한 순서대로 들림 = 순서 보장
- "끊을게요" "네, 저도요" = 4-way handshake

**한계:** 전화는 회선을 독점하지만 TCP는 회선을 잡지 않는다. 패킷은 다른 사람 데이터와 섞여 같은 망을 지나간다. TCP의 "연결"은 양 끝 OS가 상태(번호, 버퍼)를 기억하는 약속일 뿐이다.

#### TCP ② 번호 붙인 등기 택배

<Illust name="tcp-parcel" />

- 상자마다 번호 = 시퀀스 번호
- 수령 서명이 돌아옴 = ACK
- 서명이 안 오면 다시 보냄 = 타임아웃 재전송
- "창고가 꽉 찼으니 그만 보내" = 흐름 제어 (rwnd = 0)

**한계:** 등기는 한 통마다 서명을 받지만, TCP는 여러 개를 연달아 보내고(슬라이딩 윈도우) "N번까지 다 받음"처럼 묶어서 확인(누적 ACK)한다. 하나 보내고 기다리면 너무 느리다.

#### UDP ① 라디오 방송

<Illust name="udp-radio" />

- 상대가 듣는지 확인 안 하고 바로 송출 = 비연결
- 잡음으로 놓친 부분은 다시 안 틀어줌 = 재전송 없음
- 놓쳐도 지금 방송이 더 중요 = 실시간 음성·영상

**한계:** 라디오는 "한 명이 여러 명에게"(브로드캐스트)지만 실무 UDP는 대부분 1:1(유니캐스트)이다. "확인 없이 보낸다"는 점만 가져간다.

#### UDP ② 전단지, 쪽지 질문

<Illust name="udp-flyer" />

- 뿌리고 끝, 받았는지 모름 = 신뢰성 없음
- 전단지 한 장 = 데이터그램 하나 (보낸 단위 그대로 도착)
- DNS는 "쪽지 질문"에 더 가깝다. 짧게 묻고, 답이 안 오면 **앱(리졸버)이** 다시 물어본다.

## 2. 핵심 동작 원리

### 2-1. TCP가 신뢰성을 만드는 방법

| 장치 | 하는 일 |
|---|---|
| 시퀀스 번호 | 바이트마다 번호. 순서를 맞추고 중복을 버린다 |
| ACK | "여기까지 받았다"를 알린다 (누적 ACK) |
| 재전송 | 타임아웃이나 중복 ACK로 유실을 감지하면 다시 보낸다 |
| 흐름 제어 | 받는 쪽 버퍼를 넘치지 않게 한다 (2-3) |
| 혼잡 제어 | 네트워크 전체를 막히지 않게 한다 (다음 단계) |

### 2-2. 바이트 스트림 vs 데이터그램

TCP는 **메시지 경계를 모른다.** `send()`를 두 번 해도 받는 쪽 `recv()` 한 번에 붙어서 오거나, 한 번 보낸 게 쪼개져 올 수 있다. 그래서 HTTP는 `Content-Length`나 chunked 인코딩, 다른 프로토콜은 길이 필드나 구분자로 경계를 직접 정한다.

UDP는 보낸 데이터그램 단위 그대로 도착한다 (도착한다면).

### 2-3. 흐름 제어: rwnd와 슬라이딩 윈도우

**rwnd = 수신 버퍼 크기 − 앱이 아직 안 읽은 데이터**

받는 쪽이 ACK마다 "지금 이만큼 더 받을 수 있어"(rwnd)를 알려 주고, 보내는 쪽은 그 범위 안에서만 ACK 없이 연달아 보낸다. **받는 쪽을 보호하는 장치**다.

<Illust name="sliding-window" caption="ACK가 오면 윈도우가 오른쪽으로 밀린다" />

앱이 버퍼를 안 읽으면 rwnd가 0이 되고(ZeroWindow) 보내는 쪽은 멈춘다.

```mermaid
sequenceDiagram
  participant S as 보내는 쪽
  participant R as 받는 쪽
  S->>R: 데이터
  R-->>S: ACK, rwnd = 0 (버퍼 꽉 참)
  Note over S: 전송 중단
  S->>R: 윈도우 프로브 (이제 받을 수 있어?)
  R-->>S: ACK, rwnd = 0
  Note over R: 앱이 버퍼를 읽음
  R-->>S: 윈도우 업데이트, rwnd = 64KB
  S->>R: 전송 재개
```

예시:

- **파일 다운로드:** 디스크 쓰기가 느린 PC로 받으면 버퍼가 차고 rwnd가 줄어 서버가 스스로 속도를 낮춘다. 회선이 빨라도 받는 쪽이 못 따라오면 그 속도가 상한이다.
- **Java 서버가 느려질 때:** GC Stop-The-World나 DB 응답 대기로 스레드가 멈추면 소켓을 못 읽어 수신 버퍼가 찬다. 상대 쪽에서는 "네트워크가 느리다"로 보이기 쉽다.

## 3. 트레이드오프 / 비교

| 항목 | TCP | UDP |
|---|---|---|
| 연결 | 연결형 (3-way handshake) | 비연결형 (바로 전송) |
| 신뢰성 | ACK, 재전송, 순서 보장 | 보장 없음 (유실, 순서 뒤바뀜 가능) |
| 흐름 제어 | 있음 (rwnd) | 없음 |
| 혼잡 제어 | 있음 (다음 단계) | 없음 |
| 데이터 단위 | 바이트 스트림 (경계 없음) | 데이터그램 (경계 유지) |
| 헤더 | 20B (옵션 포함 최대 60B) | 8B |
| 대표 용도 | 웹, API, DB, 파일, 메일, SSH | DNS, 화상통화, 게임, HTTP/3 |

### 3-1. 흔한 오해 두 가지

**오해 1. "UDP는 빠르다" → 반만 맞다.**

패킷이 선로를 달리는 속도는 같다. 진짜 차이는 두 가지다.

1. **handshake 지연:** TCP는 데이터 전에 1 RTT를 쓴다. TLS까지 더하면 2~3 RTT.
2. **HOL 블로킹:** TCP는 순서를 지키느라 패킷 하나가 빠지면, 뒤에 이미 도착한 패킷도 앱에 못 넘기고 재전송을 기다린다.

손실이 거의 없는 망에서 대량 전송이라면 TCP가 오히려 효율적인 경우도 많다.

**오해 2. "UDP는 신뢰성이 없어서 중요한 데 못 쓴다" → 신뢰성을 앱이 만든다.**

UDP는 "신뢰성을 강요하지 않는다"가 정확한 표현이다. HTTP/3의 QUIC은 UDP 위에서 재전송, 순서, 혼잡 제어, 암호화까지 직접 구현하고, 스트림별로 순서를 따로 관리해 TCP의 HOL 블로킹을 피한다. 대신 구현이 복잡하고, 일부 방화벽·기업망이 UDP를 막아 TCP로 되돌아가는(fallback) 비용이 있다.

## 4. 실무에서는

### 4-1. 어디에 쓰이나

**TCP: 빠짐없이, 순서대로**

- 웹, REST API (HTTP/1.1, HTTP/2)
- DB 연결 (MySQL 3306 등)
- 파일 전송, 메일 (SMTP, IMAP), SSH
- WebSocket (HTTP로 시작해 같은 TCP 연결을 계속 씀)

**UDP: 늦은 데이터는 버린다**

- DNS: 짧은 질문 하나. 응답이 크면 TCP로 전환
- 화상통화, 음성 (WebRTC): 0.5초 전 프레임은 이미 쓸모없음
- 온라인 게임: 최신 위치가 중요하고, 중요 이벤트만 앱이 재전송
- StatsD, syslog: 지표 몇 개 유실보다 앱을 느리게 만드는 게 더 나쁨
- HTTP/3 (QUIC): 신뢰성을 앱 계층에서 구현

### 4-2. Spring `@GetMapping` 요청이 도착하기까지

```mermaid
flowchart TB
  A[브라우저] -->|3-way handshake 후 HTTP 요청 바이트| B[OS 커널 TCP 스택]
  B -->|수신 버퍼에 순서대로 쌓음| C[Tomcat 커넥터]
  C -->|HTTP 파싱, 워커 스레드 배정| D[DispatcherServlet]
  D -->|핸들러 매핑| E["@GetMapping 컨트롤러"]
```

handshake, 재전송, 흐름 제어는 전부 **OS 커널**이 처리한다. 스프링은 이미 순서대로 정리된 바이트만 받는다. 그래서 앱이 느리면(GC, DB 대기) 커널 버퍼가 차고, 그게 rwnd로 상대에게 전달된다.

### 4-3. 지연을 볼 때

- 와이어샤크에서 `TCP ZeroWindow`가 보이면 대개 네트워크가 아니라 **받는 앱**이 느린 것이다.
- 먼저 GC 로그와 스레드 덤프로 앱이 멈췄는지 확인하고, 그다음 네트워크를 의심한다.

### 4-4. 다음 단계: 혼잡 제어

흐름 제어가 "받는 쪽"을 보호한다면, 혼잡 제어는 "네트워크 전체"를 보호한다. 실제 전송량은 `min(rwnd, cwnd)`로 정해지는데 이 노트는 rwnd까지만 다뤘다. 다음에 cwnd, Slow Start, 혼잡 회피, CUBIC·BBR을 이어서 정리한다.

## 5. 스스로 답해보기

- [ ] Q1. "UDP가 TCP보다 빠르다"는 말에서 맞는 부분과 틀린 부분은?
- [ ] Q2. TCP에서 `send()`를 두 번 했는데 받는 쪽이 한 번에 읽는 이유는? 앱은 어떻게 대처하나?
- [ ] Q3. rwnd는 어떻게 계산되고, 0이 되면 양쪽에서 무슨 일이 일어나나?
- [ ] Q4. 서버 GC가 길어지면 클라이언트 쪽에서는 어떤 현상으로 보이나?
- [ ] Q5. HTTP/3는 왜 TCP가 아니라 UDP 위에 만들었나? 대가는 무엇인가?

## 참고

- [RFC 9293: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293)
- [RFC 768: User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768)
- [RFC 9000: QUIC](https://www.rfc-editor.org/rfc/rfc9000)
- [RFC 9114: HTTP/3](https://www.rfc-editor.org/rfc/rfc9114)

---

**약어 풀이**

- **TCP**: Transmission Control Protocol. 연결을 맺고 신뢰성 있게 보내는 전송 프로토콜
- **UDP**: User Datagram Protocol. 연결 없이 데이터그램 단위로 보내는 전송 프로토콜
- **IP**: Internet Protocol. 패킷을 목적지 주소까지 보내는 프로토콜
- **ACK**: Acknowledgment. "여기까지 받았다"는 확인 응답
- **rwnd**: receive window. 받는 쪽이 지금 더 받을 수 있는 양
- **cwnd**: congestion window. 네트워크 혼잡을 고려해 보내는 쪽이 정하는 양
- **RTT**: Round-Trip Time. 패킷이 갔다가 응답이 돌아오는 왕복 시간
- **HOL**: Head-of-Line (blocking). 앞의 하나가 막혀 뒤가 전부 기다리는 현상
- **TLS**: Transport Layer Security. 전송 구간 암호화 프로토콜 (HTTPS의 S)
- **QUIC**: 원래 Quick UDP Internet Connections에서 온 이름. 지금은 약어가 아닌 고유명사로 표준화된 UDP 기반 전송 프로토콜
- **HTTP**: HyperText Transfer Protocol. 웹 요청/응답 프로토콜
- **DNS**: Domain Name System. 도메인 이름을 IP 주소로 바꿔 주는 시스템
- **SMTP**: Simple Mail Transfer Protocol. 메일 발송 프로토콜
- **IMAP**: Internet Message Access Protocol. 메일 조회 프로토콜
- **SSH**: Secure Shell. 암호화된 원격 접속
- **API**: Application Programming Interface. 프로그램끼리 기능을 주고받는 약속
- **REST**: Representational State Transfer. HTTP 자원 중심 API 설계 스타일
- **DB**: Database. 데이터베이스
- **OS**: Operating System. 운영체제
- **GC**: Garbage Collection. 안 쓰는 메모리를 정리하는 JVM 기능
- **STW**: Stop-The-World. GC 중 앱 스레드가 전부 멈추는 구간
- **WebRTC**: Web Real-Time Communication. 브라우저 실시간 음성·영상 통신 표준
- **BBR**: Bottleneck Bandwidth and Round-trip propagation time. 구글이 만든 혼잡 제어 알고리즘
- **RFC**: Request for Comments. 인터넷 표준 문서
