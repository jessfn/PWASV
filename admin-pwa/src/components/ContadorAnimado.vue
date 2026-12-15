<template>
  <component :is="tag" class="cn" :class="dir" :data-valor="objetivo">
    <span :key="pulso" class="cn-valor">{{ texto }}</span>
    <transition name="cn-delta">
      <span v-if="mostrarDelta && delta !== 0" :key="'d' + pulso" class="cn-delta" :class="[delta > 0 ? 'sube' : 'baja', 'pos-' + posDelta]">
        {{ delta > 0 ? '+' : '−' }}{{ Math.abs(delta).toLocaleString('es') }}
      </span>
    </transition>
  </component>
</template>

<script setup>
// Contador animado y reactivo:
//  - al aparecer y cada vez que cambia, el número "corre" hasta su nuevo valor (con desaceleración);
//  - un destello verde si sube y ámbar si baja;
//  - opcionalmente muestra un +N / −N que se desvanece (solo cuando el cambio viene de una actualización de datos).
import { ref, computed, watch, onMounted, onBeforeUnmount } from 'vue'

const props = defineProps({
  valor: { type: [Number, String], default: 0 },
  tag: { type: String, default: 'span' },
  duracion: { type: Number, default: 700 },
  mostrarDelta: { type: Boolean, default: false },
  posDelta: { type: String, default: 'arriba' } // 'arriba' | 'izq'
})

const aNumero = (v) => {
  if (typeof v === 'number') return Number.isFinite(v) ? v : 0
  const n = Number(String(v ?? '').replace(/[^\d-]/g, ''))
  return Number.isFinite(n) ? n : 0
}

const objetivo = ref(aNumero(props.valor))
const mostrado = ref(0)
const delta = ref(0)
const dir = ref('')
const pulso = ref(0)
let raf = 0
let temporizador = 0

const reducirMovimiento = () => {
  try { return window.matchMedia('(prefers-reduced-motion: reduce)').matches } catch (e) { return false }
}

const animarHasta = (hasta) => {
  cancelAnimationFrame(raf)
  const desde = mostrado.value
  if (reducirMovimiento() || desde === hasta) { mostrado.value = hasta; return }
  const inicio = performance.now()
  const dur = Math.min(props.duracion + Math.min(Math.abs(hasta - desde), 400) * 0.6, 1100)
  const paso = (t) => {
    const k = Math.min(1, (t - inicio) / dur)
    const e = k === 1 ? 1 : 1 - Math.pow(2, -10 * k) // desaceleración exponencial
    mostrado.value = desde + (hasta - desde) * e
    if (k < 1) raf = requestAnimationFrame(paso)
    else mostrado.value = hasta
  }
  raf = requestAnimationFrame(paso)
}

watch(() => props.valor, (nuevoRaw, viejoRaw) => {
  const nuevo = aNumero(nuevoRaw)
  const viejo = aNumero(viejoRaw)
  if (nuevo === viejo) return
  objetivo.value = nuevo
  animarHasta(nuevo)
  delta.value += nuevo - viejo
  dir.value = nuevo > viejo ? 'cn-sube' : 'cn-baja'
  pulso.value++
  clearTimeout(temporizador)
  temporizador = setTimeout(() => { delta.value = 0; dir.value = '' }, 2200)
})

onMounted(() => animarHasta(objetivo.value))
onBeforeUnmount(() => { cancelAnimationFrame(raf); clearTimeout(temporizador) })

const texto = computed(() => Math.round(mostrado.value).toLocaleString('es'))
</script>

<style scoped>
.cn { position: relative; display: inline-block; font-variant-numeric: tabular-nums; font-style: normal; }
.cn-valor { display: inline-block; transform-origin: 50% 80%; }
.cn-sube .cn-valor { animation: cnSube 0.9s cubic-bezier(0.22, 1, 0.36, 1); }
.cn-baja .cn-valor { animation: cnBaja 0.9s cubic-bezier(0.22, 1, 0.36, 1); }
@keyframes cnSube {
  0% { color: #16a34a; transform: translateY(-3px) scale(1.12); text-shadow: 0 0 14px rgba(34, 197, 94, 0.55); }
  100% { color: inherit; transform: none; text-shadow: none; }
}
@keyframes cnBaja {
  0% { color: #d97706; transform: translateY(3px) scale(0.94); text-shadow: 0 0 12px rgba(245, 158, 11, 0.45); }
  100% { color: inherit; transform: none; text-shadow: none; }
}
.cn-delta {
  position: absolute;
  padding: 1px 6px;
  border-radius: 999px;
  font-size: 10px;
  font-weight: 800;
  line-height: 1.4;
  letter-spacing: 0;
  white-space: nowrap;
  pointer-events: none;
}
.cn-delta.sube { color: #166534; background: rgba(34, 197, 94, 0.2); }
.cn-delta.baja { color: #92400e; background: rgba(245, 158, 11, 0.22); }
.cn-delta.pos-arriba { top: -9px; right: -14px; }
.cn-delta.pos-izq { top: 50%; right: 100%; margin: -9px 6px 0 0; }
.cn-delta-enter-active { transition: opacity 0.25s ease, transform 0.35s cubic-bezier(0.34, 1.56, 0.64, 1); }
.cn-delta-leave-active { transition: opacity 0.6s ease, transform 0.6s ease; }
.cn-delta-enter-from { opacity: 0; transform: translateY(6px) scale(0.8); }
.cn-delta-leave-to { opacity: 0; transform: translateY(-6px); }
@media (prefers-reduced-motion: reduce) {
  .cn-sube .cn-valor, .cn-baja .cn-valor { animation: none; }
}
</style>
