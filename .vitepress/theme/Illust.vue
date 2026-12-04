<script setup lang="ts">
// 노트에 넣는 일러스트. 마크다운에서 <Illust name="tcp-phone" caption="..." /> 로 씁니다.
// SVG를 img가 아니라 인라인 컴포넌트로 넣어야 테마 색(--vp-c-*)과 다크모드를 그대로 따라갑니다.
// 새 그림은 illustrations/ 에 파일을 만들고 아래 목록에 한 줄 추가합니다.
import { computed } from 'vue'
import TcpUdpLanes from './illustrations/TcpUdpLanes.vue'
import TcpPhone from './illustrations/TcpPhone.vue'
import TcpParcel from './illustrations/TcpParcel.vue'
import UdpRadio from './illustrations/UdpRadio.vue'
import UdpFlyer from './illustrations/UdpFlyer.vue'
import SlidingWindow from './illustrations/SlidingWindow.vue'

const ILLUSTRATIONS = {
  'tcp-udp-lanes': TcpUdpLanes,
  'tcp-phone': TcpPhone,
  'tcp-parcel': TcpParcel,
  'udp-radio': UdpRadio,
  'udp-flyer': UdpFlyer,
  'sliding-window': SlidingWindow,
} as const

const props = defineProps<{ name: keyof typeof ILLUSTRATIONS; caption?: string }>()
const comp = computed(() => ILLUSTRATIONS[props.name])
</script>

<template>
  <figure class="illust">
    <component :is="comp" v-if="comp" />
    <p v-else class="illust-missing">일러스트 "{{ name }}"를 찾을 수 없습니다.</p>
    <figcaption v-if="caption">{{ caption }}</figcaption>
  </figure>
</template>

<style>
/* 그림 전용 색 토큰. 전부 VitePress 테마 변수라서 라이트/다크 전환을 자동으로 따라갑니다.
   TCP = 브랜드색, UDP = 노랑(주황) 계열, 유실 = 위험색 */
.illust {
  --il-tcp: var(--vp-c-brand-1);
  --il-tcp-soft: var(--vp-c-brand-soft);
  --il-udp: var(--vp-c-yellow-1);
  --il-udp-soft: var(--vp-c-yellow-soft);
  --il-lost: var(--vp-c-danger-1);
  --il-fg: var(--vp-c-text-1);
  --il-fg2: var(--vp-c-text-2);
  --il-bg: var(--vp-c-bg);
  --il-line: var(--vp-c-divider);
  margin: 20px auto;
  max-width: 520px;
  padding: 12px;
  border: 1px solid var(--vp-c-divider);
  border-radius: 12px;
  background: var(--vp-c-bg-soft);
}
.illust svg { display: block; width: 100%; height: auto; }
.illust svg text { font-family: var(--vp-font-family-base); }
.illust figcaption { margin-top: 8px; text-align: center; font-size: 14px; color: var(--vp-c-text-2); }
.illust-missing { color: var(--vp-c-danger-1); }
</style>
