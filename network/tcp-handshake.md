---
title: TCP 연결 맺기와 끊기 (3-way / 4-way handshake)
category: network
tags: [tcp, handshake, time-wait, syn-flood, tls]
created: 2026-12-04
updated: 2026-12-04
---

# TCP 연결 맺기와 끊기 (3-way / 4-way handshake)

> **한 줄 요약:** 연결은 **SYN → SYN+ACK → ACK** 세 번으로 서로의 시작 번호(ISN)를 확인하며 맺고, 끊을 때는 양쪽이 **각자** FIN을 보내고 ACK를 받아 네 번에 걸쳐 닫는다.

먼저 읽을 노트: [TCP와 UDP](./tcp-udp.md)

<Illust name="tcp-phone" caption='전화의 "여보세요? / 들려요? / 잘 들려요"가 3-way handshake' />

## 1. 왜 필요한가

TCP는 바이트마다 번호를 붙여 순서와 유실을 관리한다. 그러려면 데이터를 보내기 전에 **양쪽이 서로의 시작 번호(ISN)를 알고, 상대가 그걸 확인했다는 것까지** 알아야 한다. ISN은 보안과 옛 패킷 혼동 방지를 위해 매번 무작위로 정한다.

끊을 때도 마찬가지로 "내 쪽은 다 보냈다"를 각자 알리고 확인받아야 남은 데이터가 버려지지 않는다.

전체 순서는 **연결 맺기(3-way)**, **데이터 전송(흐름 제어)**, **끊기(4-way)** 순이다.

## 2. 핵심 동작 원리

### 2-1. 3-way handshake

```mermaid
sequenceDiagram
  participant C as 클라이언트
  participant S as 서버
  Note over S: LISTEN
  C->>S: ① SYN (seq = x)
  Note over C: SYN_SENT
  S-->>C: ② SYN + ACK (seq = y, ack = x+1)
  Note over S: SYN_RCVD
  C->>S: ③ ACK (ack = y+1)
  Note over C,S: ESTABLISHED (③에 데이터를 실어 보낼 수도 있음)
```

- `seq`는 "내 번호는 여기부터", `ack`는 "네 번호 여기까지 받았으니 다음은 이 번호"라는 뜻이다.
- 서버는 미리 `listen()` 해서 LISTEN 상태로 대기하고 있어야 한다.

### 2-2. 왜 2번이면 안 되나

1. **서로의 ISN을 둘 다 확인해야 한다.** 2번으로 끝내면 클라이언트 번호(x)는 서버가 확인했지만, 서버 번호(y)를 클라이언트가 받았는지 서버는 알 길이 없다. ③이 그 확인이다.
2. **옛 SYN 방지.** 네트워크에서 늦게 도착한 오래된 SYN에 서버가 바로 연결을 열면 유령 연결이 생긴다. 3번째 단계가 있으면 클라이언트가 "그건 지금 내가 보낸 게 아님"(RST)이라고 거절할 수 있다.

### 2-3. 4-way handshake

먼저 끊는 쪽(active close)을 왼쪽에 그렸다. 클라이언트든 서버든 먼저 `close()`를 부른 쪽이다.

```mermaid
sequenceDiagram
  participant A as 먼저 끊는 쪽
  participant B as 상대
  A->>B: ① FIN (나는 더 보낼 게 없어)
  Note over A: FIN_WAIT_1
  B-->>A: ② ACK (알겠어)
  Note over A: FIN_WAIT_2
  Note over B: CLOSE_WAIT
  B-->>A: (남은 데이터 계속 전송 가능: Half-close)
  B-->>A: ③ FIN (나도 다 보냈어)
  Note over B: LAST_ACK
  A->>B: ④ ACK
  Note over B: CLOSED
  Note over A: TIME_WAIT (2MSL 대기, 리눅스 약 60초) 후 CLOSED
```

### 2-4. 왜 4번인가: Half-close

"내 쪽 송신 종료"와 "상대 송신 종료"가 별개이기 때문이다. ②와 ③ 사이에 상대는 남은 응답을 마저 보낼 수 있다.

상대가 바로 끝낼 수 있으면 ②와 ③을 합쳐 **FIN+ACK 한 번**으로 보내기 때문에, 실제 패킷 캡처에서는 3번만 보이는 경우가 흔하다.

### 2-5. 왜 TIME_WAIT가 필요한가

1. 마지막 ④ ACK가 유실되면 상대가 ③ FIN을 재전송한다. 그걸 받아 다시 ACK해 줄 쪽이 남아 있어야 한다.
2. 같은 포트 조합으로 새 연결을 바로 열면, 망에 떠돌던 옛 연결의 패킷이 새 연결에 섞일 수 있다. 2MSL은 그 패킷들이 사라질 때까지 기다리는 시간이다.

TIME_WAIT는 **먼저 끊은 쪽**에 생긴다.

## 3. 트레이드오프 / 비교

| 항목 | 3-way (맺기) | 4-way (끊기) |
|---|---|---|
| 목적 | 서로의 ISN 교환과 확인 | 양방향 송신을 각자 종료 |
| 패킷 수 | 3 | 4 (②③이 합쳐지면 3) |
| 대기 상태 | SYN_RCVD (서버) | TIME_WAIT (먼저 끊은 쪽), CLOSE_WAIT (상대) |
| 대표 문제 | SYN Flood | TIME_WAIT 폭증, CLOSE_WAIT 누적 |

### 3-1. 연결 비용: TCP + TLS의 RTT

첫 HTTP 요청을 보내기 전까지 쓰는 왕복 횟수다.

| 방식 | 요청 전 RTT | 비고 |
|---|---|---|
| TCP + TLS 1.2 | 3 | TCP 1 + TLS 2 |
| TCP + TLS 1.3 | 2 | TCP 1 + TLS 1 |
| QUIC (HTTP/3) | 1 | 전송과 암호화 handshake를 합침 |
| QUIC 재접속 0-RTT | 0 | 재전송 공격(replay) 위험이 있어 멱등한 요청에만 |

서울과 미국 서부 사이 RTT가 약 130ms라면, TLS 1.2는 요청 전에만 약 390ms를 쓴다. 그래서 **연결 재사용**과 CDN(사용자 가까이서 handshake)이 효과가 크다.

## 4. 실무에서는

### 4-1. TIME_WAIT 폭증

요청마다 연결을 새로 맺고 끊으면 먼저 끊는 쪽에 TIME_WAIT가 수만 개 쌓이고, 나가는 연결이라면 임시 포트(ephemeral port)가 고갈된다.

- **해결:** HTTP Keep-Alive, 커넥션 풀(HikariCP, HTTP 클라이언트 풀)로 연결을 재사용한다.
- **주의:** 옛 글에 나오는 `tcp_tw_recycle`은 NAT 환경에서 연결 실패를 일으켜 리눅스 4.12에서 삭제됐다. `tcp_tw_reuse`도 나가는 연결에만 효과가 있다. 커널 튜닝보다 **재사용이 먼저**다.

### 4-2. CLOSE_WAIT가 쌓이면 내 코드 버그

상대는 FIN을 보냈는데 우리 앱이 `close()`를 안 불러 ③ FIN을 못 보내는 상태다. Java에서 커넥션·스트림을 try-with-resources로 닫지 않으면 이렇게 된다. `ss -tan state close-wait`로 개수를 확인할 수 있다.

### 4-3. SYN Flood와 SYN Cookie

공격자가 ① SYN만 대량으로 보내고 ③ ACK를 안 보내면, 서버는 SYN_RCVD 상태를 큐에 쌓다가 꽉 차서 정상 연결을 못 받는다.

```mermaid
sequenceDiagram
  participant X as 공격자
  participant S as 서버
  X->>S: SYN (가짜 출발지 IP)
  S-->>X: SYN + ACK (응답은 엉뚱한 곳으로)
  Note over S: SYN_RCVD 큐에 쌓임
  X->>S: SYN, SYN, SYN ...
  Note over S: 큐가 꽉 차서 정상 SYN도 거절
```

- **SYN Cookie:** 서버가 상태를 큐에 저장하지 않고, 연결 정보를 ② SYN+ACK의 ISN에 암호화해 넣는다. ③ ACK가 돌아오면 그 값으로 검증해서 그때 연결을 만든다.
- **한계:** 일부 TCP 옵션 정보가 줄어들어서 리눅스는 큐가 찼을 때만 켜는 게 기본이다. 대규모 공격은 결국 앞단(CDN, 로드밸런서)에서 막는다.

## 5. 스스로 답해보기

- [ ] Q1. 3-way handshake를 2번으로 줄이면 어떤 문제가 생기나? 두 가지를 말해 보자.
- [ ] Q2. 4-way인데 캡처에서 3개만 보이는 이유는?
- [ ] Q3. TIME_WAIT는 어느 쪽에 생기고, 왜 바로 닫지 않고 기다리나?
- [ ] Q4. 서버에 CLOSE_WAIT가 수천 개 쌓였다. 무엇을 의심해야 하나?
- [ ] Q5. SYN Cookie는 어떻게 상태 저장 없이 연결을 검증하나?
- [ ] Q6. HTTPS 첫 요청이 느린 이유를 RTT로 설명하고, 줄이는 방법을 두 가지 들어 보자.

## 참고

- [RFC 9293: Transmission Control Protocol (3.5 Establishing a Connection, 3.6 Closing a Connection)](https://www.rfc-editor.org/rfc/rfc9293)
- [RFC 4987: TCP SYN Flooding Attacks and Common Mitigations](https://www.rfc-editor.org/rfc/rfc4987)
- [RFC 8446: TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
- [RFC 9000: QUIC](https://www.rfc-editor.org/rfc/rfc9000)

---

**약어 풀이**

- **TCP**: Transmission Control Protocol. 연결을 맺고 신뢰성 있게 보내는 전송 프로토콜
- **SYN**: Synchronize. 시퀀스 번호를 맞추자는 연결 요청 플래그
- **ACK**: Acknowledgment. "여기까지 받았다"는 확인 응답
- **FIN**: Finish. "더 보낼 데이터 없음" 종료 플래그
- **RST**: Reset. 연결을 즉시 강제로 끊는 플래그
- **ISN**: Initial Sequence Number. 연결마다 무작위로 정하는 시작 번호
- **MSL**: Maximum Segment Lifetime. 패킷이 망에 살아 있을 수 있는 최대 시간
- **RTT**: Round-Trip Time. 패킷이 갔다가 응답이 돌아오는 왕복 시간
- **TLS**: Transport Layer Security. 전송 구간 암호화 프로토콜 (HTTPS의 S)
- **QUIC**: 원래 Quick UDP Internet Connections에서 온 이름. 지금은 고유명사로 표준화된 UDP 기반 전송 프로토콜
- **HTTP / HTTPS**: HyperText Transfer Protocol (Secure). 웹 요청/응답 프로토콜과 그 암호화 버전
- **CDN**: Content Delivery Network. 사용자 가까운 서버에서 콘텐츠를 주는 네트워크
- **NAT**: Network Address Translation. 여러 기기가 공인 IP 하나를 나눠 쓰게 주소를 바꾸는 장치
- **IP**: Internet Protocol. 패킷을 목적지 주소까지 보내는 프로토콜
- **RFC**: Request for Comments. 인터넷 표준 문서
