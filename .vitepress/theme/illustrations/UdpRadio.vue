<template>
  <svg viewBox="0 0 360 170" role="img" aria-label="송신탑에서 전파가 퍼지고 라디오 두 대가 받는데 한 대는 잡음">
    <path d="M40 158L64 40L88 158z" fill="none" stroke="var(--il-udp)" stroke-width="4" stroke-linejoin="round" />
    <path d="M50 116h28M56 88h16" stroke="var(--il-udp)" stroke-width="3" />
    <circle cx="64" cy="36" r="7" fill="var(--il-udp)" />
    <g fill="none" stroke="var(--il-udp)" stroke-width="3" stroke-linecap="round">
      <path d="M86 22a26 26 0 0 1 0 28" /><path d="M100 12a42 42 0 0 1 0 48" /><path d="M114 2a58 58 0 0 1 0 68" />
    </g>
    <rect x="186" y="26" width="110" height="52" rx="10" fill="var(--il-udp)" />
    <circle cx="272" cy="52" r="14" fill="var(--il-bg)" />
    <rect x="198" y="40" width="44" height="8" rx="3" fill="var(--il-bg)" /><rect x="198" y="56" width="32" height="8" rx="3" fill="var(--il-bg)" />
    <text x="306" y="57" fill="var(--il-udp)" font-size="13" font-weight="800">잘 들림</text>
    <rect x="186" y="98" width="110" height="52" rx="10" fill="var(--il-udp-soft)" stroke="var(--il-udp)" stroke-width="2" stroke-dasharray="5 4" />
    <circle cx="272" cy="124" r="14" fill="var(--il-bg)" stroke="var(--il-udp)" />
    <text x="220" y="130" text-anchor="middle" fill="var(--il-lost)" font-size="15" font-weight="800">지직</text>
    <text x="306" y="129" fill="var(--il-lost)" font-size="13" font-weight="800">놓침</text>
  </svg>
</template>
