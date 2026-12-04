<template>
  <svg viewBox="0 0 360 170" role="img" aria-label="전단지 여러 장이 뿌려지고 한 장은 바람에 날아감">
    <g v-for="f in flyers" :key="f.x" :transform="`rotate(${f.r} ${f.x + 30} ${f.y + 40})`">
      <rect :x="f.x" :y="f.y" width="60" height="80" rx="4" fill="var(--il-bg)" stroke="var(--il-udp)" stroke-width="2" />
      <rect :x="f.x + 10" :y="f.y + 12" width="40" height="10" rx="2" fill="var(--il-udp)" />
      <rect :x="f.x + 10" :y="f.y + 30" width="40" height="5" rx="2" fill="var(--il-udp-soft)" />
      <rect :x="f.x + 10" :y="f.y + 40" width="30" height="5" rx="2" fill="var(--il-udp-soft)" />
    </g>
    <rect x="290" y="12" width="44" height="58" rx="4" fill="none" stroke="var(--il-lost)" stroke-width="2" stroke-dasharray="5 4" transform="rotate(24 312 41)" />
    <path d="M262 96q20-10 36 0t36-4M268 116q18-8 32 0" fill="none" stroke="var(--il-fg2)" stroke-width="2.5" stroke-linecap="round" />
    <text x="180" y="160" text-anchor="middle" fill="var(--il-fg2)" font-size="12.5">한 장 날아가도 보낸 쪽은 모름</text>
  </svg>
</template>

<script setup lang="ts">
const flyers = [
  { x: 12, y: 36, r: -8 },
  { x: 96, y: 26, r: 6 },
  { x: 180, y: 42, r: -3 },
]
</script>
