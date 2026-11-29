<script setup lang="ts">
// mermaid는 무거워서(수백 KB) 다이어그램이 있는 페이지에서만, 브라우저에서 불러옵니다.
import { onMounted, ref, watch } from 'vue'
import { useData } from 'vitepress'

const props = defineProps<{ code: string }>()
const { isDark } = useData()
const svg = ref('')
const error = ref('')
let seq = 0

async function render() {
  const { default: mermaid } = await import('mermaid')
  mermaid.initialize({ startOnLoad: false, theme: isDark.value ? 'dark' : 'default' })
  try {
    const id = `mermaid-${Math.random().toString(36).slice(2)}-${seq++}`
    svg.value = (await mermaid.render(id, decodeURIComponent(props.code))).svg
    error.value = ''
  } catch (e) {
    error.value = String(e)
  }
}

onMounted(render)
watch(isDark, render)
</script>

<template>
  <div class="mermaid-wrap">
    <div v-if="svg" v-html="svg" />
    <pre v-else-if="error" class="mermaid-error">{{ error }}</pre>
  </div>
</template>

<style scoped>
.mermaid-wrap { margin: 16px 0; overflow-x: auto; text-align: center; }
.mermaid-error { color: var(--vp-c-danger-1); white-space: pre-wrap; text-align: left; }
</style>
