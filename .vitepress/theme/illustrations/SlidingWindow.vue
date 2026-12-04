<template>
  <svg viewBox="0 0 360 170" role="img" aria-label="슬라이딩 윈도우: 1, 2번은 ACK 받음, 3부터 6번은 윈도우 안이라 바로 보낼 수 있음, 7, 8번은 대기">
    <path d="M94 34v-8h170v8" fill="none" stroke="var(--il-tcp)" stroke-width="2" />
    <text x="179" y="18" text-anchor="middle" fill="var(--il-tcp)" font-size="13" font-weight="800">윈도우 (rwnd 만큼)</text>
    <g v-for="(c, i) in cells" :key="i">
      <rect :x="6 + i * 44" y="42" width="38" height="40" rx="6" :fill="c.fill" :stroke="c.stroke" stroke-width="2" />
      <text :x="25 + i * 44" y="68" text-anchor="middle" :fill="c.text" font-size="15" font-weight="800">{{ i + 1 }}</text>
    </g>
    <path d="M140 100h80" stroke="var(--il-tcp)" stroke-width="2.5" />
    <path d="M220 94l10 6l-10 6z" fill="var(--il-tcp)" />
    <text x="180" y="122" text-anchor="middle" fill="var(--il-fg)" font-size="12.5">3번 ACK가 오면 창이 밀려 7번을 보낼 수 있음</text>
    <g font-size="12">
      <rect x="6" y="140" width="14" height="14" rx="3" fill="var(--il-tcp)" /><text x="24" y="152" fill="var(--il-fg2)">ACK 받음</text>
      <rect x="96" y="140" width="14" height="14" rx="3" fill="var(--il-tcp-soft)" stroke="var(--il-tcp)" /><text x="114" y="152" fill="var(--il-fg2)">윈도우 안: 전송 가능</text>
      <rect x="254" y="140" width="14" height="14" rx="3" fill="var(--il-bg)" stroke="var(--il-line)" /><text x="272" y="152" fill="var(--il-fg2)">아직 못 보냄</text>
    </g>
  </svg>
</template>

<script setup lang="ts">
const done = { fill: 'var(--il-tcp)', stroke: 'var(--il-tcp)', text: 'var(--il-bg)' }
const inflight = { fill: 'var(--il-tcp-soft)', stroke: 'var(--il-tcp)', text: 'var(--il-fg)' }
const wait = { fill: 'var(--il-bg)', stroke: 'var(--il-line)', text: 'var(--il-fg2)' }
const cells = [done, done, inflight, inflight, inflight, inflight, wait, wait]
</script>
