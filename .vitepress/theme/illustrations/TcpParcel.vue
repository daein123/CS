<template>
  <svg viewBox="0 0 360 170" role="img" aria-label="번호 붙은 택배 상자 1/3, 2/3, 3/3과 수령 확인 서명">
    <g v-for="(n, i) in 3" :key="n">
      <rect :x="6 + i * 84" y="52" width="74" height="62" rx="6" fill="var(--il-tcp-soft)" stroke="var(--il-tcp)" stroke-width="2" />
      <rect :x="6 + i * 84" y="52" width="74" height="14" rx="3" fill="var(--il-tcp)" />
      <text :x="43 + i * 84" y="98" text-anchor="middle" fill="var(--il-fg)" font-size="17" font-weight="800">{{ n }}/3</text>
    </g>
    <rect x="262" y="36" width="92" height="94" rx="6" fill="var(--il-bg)" stroke="var(--il-tcp)" stroke-width="2" />
    <text x="308" y="60" text-anchor="middle" fill="var(--il-fg)" font-size="13" font-weight="700">수령 확인</text>
    <text x="308" y="80" text-anchor="middle" fill="var(--il-fg2)" font-size="12">2번까지 받음</text>
    <path d="M276 108q9-16 16-2t16-7t18 4" fill="none" stroke="var(--il-tcp)" stroke-width="2.5" stroke-linecap="round" />
    <text x="180" y="156" text-anchor="middle" fill="var(--il-fg2)" font-size="12.5">상자 번호 = 시퀀스 번호, 서명 = ACK</text>
  </svg>
</template>
