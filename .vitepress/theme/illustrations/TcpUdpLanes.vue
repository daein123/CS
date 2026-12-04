<template>
  <svg viewBox="0 0 360 252" role="img" aria-label="TCP는 번호 붙은 패킷과 ACK가 오가고, UDP는 패킷이 순서 없이 가며 하나는 사라진다">
    <defs>
      <marker id="il-lanes-ah" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
        <path d="M0 0L10 5L0 10z" fill="var(--il-tcp)" />
      </marker>
    </defs>
    <!-- TCP 레인 -->
    <text x="4" y="18" fill="var(--il-tcp)" font-size="17" font-weight="800">TCP</text>
    <text x="46" y="18" fill="var(--il-fg2)" font-size="12.5">번호 · 확인(ACK) · 재전송</text>
    <rect x="66" y="34" width="228" height="44" rx="22" fill="var(--il-tcp-soft)" />
    <rect x="2" y="32" width="56" height="48" rx="8" fill="var(--il-tcp)" />
    <rect x="302" y="32" width="56" height="48" rx="8" fill="var(--il-tcp)" />
    <g fill="var(--il-bg)" font-size="13" font-weight="700" text-anchor="middle">
      <text x="30" y="61">송신</text><text x="330" y="61">수신</text>
    </g>
    <g fill="var(--il-tcp)">
      <rect x="80" y="42" width="56" height="28" rx="6" /><rect x="148" y="42" width="56" height="28" rx="6" /><rect x="216" y="42" width="56" height="28" rx="6" />
    </g>
    <g fill="var(--il-bg)" font-size="14" font-weight="800" text-anchor="middle">
      <text x="108" y="61">#3</text><text x="176" y="61">#2</text><text x="244" y="61">#1</text>
    </g>
    <path d="M296 92 Q180 110 66 92" fill="none" stroke="var(--il-tcp)" stroke-width="2" stroke-dasharray="5 5" marker-end="url(#il-lanes-ah)" />
    <text x="180" y="124" text-anchor="middle" fill="var(--il-fg)" font-size="12.5" font-weight="600">ACK: "1번까지 받음, 다음은 2번"</text>

    <!-- UDP 레인 -->
    <text x="4" y="160" fill="var(--il-udp)" font-size="17" font-weight="800">UDP</text>
    <text x="48" y="160" fill="var(--il-fg2)" font-size="12.5">번호도 확인도 없음</text>
    <rect x="2" y="174" width="56" height="48" rx="8" fill="var(--il-udp)" />
    <rect x="302" y="174" width="56" height="48" rx="8" fill="var(--il-udp)" />
    <g fill="var(--il-bg)" font-size="13" font-weight="700" text-anchor="middle">
      <text x="30" y="203">송신</text><text x="330" y="203">수신</text>
    </g>
    <g fill="var(--il-udp)">
      <rect x="70" y="186" width="46" height="26" rx="5" transform="rotate(-7 93 199)" />
      <rect x="128" y="180" width="46" height="26" rx="5" transform="rotate(6 151 193)" />
      <rect x="244" y="188" width="46" height="26" rx="5" transform="rotate(-4 267 201)" />
    </g>
    <g fill="var(--il-bg)" font-size="13" font-weight="800" text-anchor="middle">
      <text x="93" y="204">D</text><text x="151" y="198">B</text><text x="267" y="206">A</text>
    </g>
    <rect x="186" y="184" width="46" height="26" rx="5" fill="none" stroke="var(--il-lost)" stroke-width="1.8" stroke-dasharray="4 3" />
    <path d="M200 190l18 14M218 190l-18 14" stroke="var(--il-lost)" stroke-width="2.5" />
    <text x="209" y="230" text-anchor="middle" fill="var(--il-lost)" font-size="12.5" font-weight="700">C 유실</text>
    <text x="180" y="248" text-anchor="middle" fill="var(--il-fg2)" font-size="12">순서도 뒤섞여 도착 (필요하면 앱이 처리)</text>
  </svg>
</template>
