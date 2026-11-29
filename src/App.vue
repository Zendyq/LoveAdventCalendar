<template>
  <div id="mainContainer">
    <!-- Nieve -->
    <div class="snow" aria-hidden="true">
      <span
        v-for="flake in flakes"
        :key="flake.id"
        class="flake"
        :style="flake.style"
      >❄</span>
    </div>

    <div id="titleContainer">
      <div class="lights" aria-hidden="true">
        <i v-for="n in 14" :key="n" :style="{ animationDelay: n * 0.2 + 's' }"></i>
      </div>

      <h1 id="title">Calendario de Adviento para</h1>
      <h3 id="name">💗 Eca 💗</h3>
    </div>

    <main class="calendar">
      <button
        v-for="day in days"
        :key="day.n"
        class="day"
        :class="[
          day.size,
          day.color,
          {
            open: opened.has(day.n),
            locked: !isUnlocked(day.n),
            shake: shaking === day.n,
          },
        ]"
        :aria-disabled="!isUnlocked(day.n)"
        @click="openDay(day.n)"
      >
        <span class="number">{{ day.n }}</span>
        <span class="surprise">{{ day.emoji }}</span>
        <span v-if="!isUnlocked(day.n)" class="lock" aria-hidden="true">🔒</span>
      </button>
    </main>

    <!-- Popup -->
    <Teleport to="body">
      <Transition name="modal">
        <div v-if="current" class="overlay" @click.self="close">
          <div class="modal" role="dialog" aria-modal="true">
            <button class="close" aria-label="Cerrar" @click="close">✕</button>

            <div class="modal-day">Día {{ current.n }}</div>
            <h2 v-if="current.title" class="modal-title">{{ current.title }}</h2>

            <img
              v-if="current.type === 'image'"
              :src="current.src"
              :alt="current.title || `Día ${current.n}`"
            />
            <video
              v-else-if="current.type === 'video'"
              :src="current.src"
              controls
              playsinline
            ></video>
            <audio
              v-else-if="current.type === 'audio'"
              :src="current.src"
              controls
            ></audio>

            <p v-if="current.text" class="modal-text">{{ current.text }}</p>
          </div>
        </div>
      </Transition>
    </Teleport>
  </div>
</template>

<script setup>
import { ref, reactive, computed, watch, onMounted, onUnmounted } from 'vue'

const flakes = Array.from({ length: 40 }, (_, i) => ({
  id: i,
  style: {
    left: Math.random() * 100 + '%',
    fontSize: 10 + Math.random() * 18 + 'px',
    opacity: 0.4 + Math.random() * 0.6,
    animationDuration: 6 + Math.random() * 8 + 's',
    animationDelay: -Math.random() * 10 + 's',
  },
}))

const sizes = [
  '', 'w2', '', 'big', '', '', 'h2', '',
  'w3', '', '', 'big', '', 'w2', '', 'h2',
  '', '', 'big', '', 'w2', '', '', '',
]

const colors = ['gold', 'green', 'pink', 'cream']

const emojis = [
  '🎁', '🍪', '⭐', '🎅', '🧦', '🔔', '🦌', '🍫',
  '⛄', '🕯️', '🎄', '💌', '🧸', '🍬', '❄️', '🎶',
  '🧣', '🥛', '🌟', '🛷', '🍊', '☕', '👼', '💗',
]

const days = sizes.map((size, i) => ({
  n: i + 1,
  size,
  color: colors[i % colors.length],
  emoji: emojis[i],
}))

/* ---------- Contenido de cada día ----------
  type: 'text' | 'image' | 'video' | 'audio'
  title: título (opcional)
  text:  texto (opcional, también sirve de pie de foto/vídeo/audio)
  src:   ruta del archivo (para image, video y audio)

  Pon tus archivos en la carpeta  public/adviento/
  y refiérete a ellos como '/adviento/nombre.ext'
*/
const contents = {
  1: {
    type: 'text',
    title: '¡Empieza la magia!',
    text: 'Hoy empieza nuestra cuenta atrás.\nCada día tendrá una sorpresa para ti 💗',
  },
  2: {
    type: 'image',
    title: 'Un recuerdo',
    src: 'premios/2.jpg',
    text: 'Nuestra primera cita.',
  },
  3: {
    type: 'video',
    title: 'Navidad felinaa MIAU 🐈',
    src: 'premios/3.mp4',
  },
  4: {
    type: 'audio',
    title: 'Para escuchar',
    src: 'premios/4.mp3',
    text: 'Ponte los cascos 🎧',
  },
  5: {
    type: 'image',
    title: '¡¡PREMIO!!',
    src: 'premios/5.webp',
    text: 'Te lo has ganado 💗',
  },
  6: {
    type: 'image',
    title: 'Vale por un abrazo',
    src: 'premios/6.png',
    text: 'Un abrazo enorme, de esos que te dejan sin respiración 🤗',
  },
  7: {
    type: 'image',
    title: 'Mi foto favorita',
    src: 'premios/7.jpeg',
    text: 'Cada vez que la veo sonrío.',
  },
  8: {
    type: 'audio',
    title: 'Cancion que me recuerda a ti',
    src: 'premios/8.mp3',
    text: 'Dale al play y cierra los ojos 🎶',
  },
  9: {
    type: 'text',
    title: 'Algo que me encanta de ti',
    text: 'Me encanta la forma en la que te ries y me miras, cada vez que te veo sonreír soy feliz.',
  },
  10: {
    type: 'text',
    title: '¡¡DESEO...!!',
    text: '¿Que desearias para el año que viene?',
  },
  11: {
    type: 'image',
    title: '¿Tienes hambre? 😋',
    src: 'premios/11.png',
    text: 'Cena a tu elección, yo cocino o yo invito 🍝\n(tú decides)',

  },
  12: {
    type: 'text',
    title: 'Aquel día',
    text: 'Jamas olvidare el dia que nos dimos nuestro primer beso, fue perfecto 💑.',
  },
  13: {
    type: 'text',
    title: 'Tres cosas',
    text: 'Gracias por cuidarme.\nGracias por tu cariño.\nGracias por aceptarme tal y como soy.',
  },
  14: {
    type: 'audio',
    title: 'Un audio para ti',
    src: 'premios/14.mp3',
    text: 'Escúchalo cuando tengas un mal dia 💌',
  },
  15: {
    type: 'text',
    title: '¡¡ELIGES PLAN!!',
    text: 'Hacemos lo que tú quieras, sin excusas ni condiciones. Tú eliges 💗',
  },
  16: {
    type: 'image',
    title: '¡¡NOCHE DE PELI!!',
    src: 'premios/16.png',
    text: 'La peli que quieras 🍿',
  },
  17: {
    type: 'image',
    title: '¡¡Nuestro futuro michi!!',
    src: 'premios/17.png',
  },
  18: {
    type: 'text',
    title: 'Lo que más espero',
    text: 'Lo que más espero de estas Navidades es pasarlas contigo y que el año que viene te haga mas feliz que este ⛄',
  },
  19: {
    type: 'image',
    title: 'Mira qué monos',
    src: 'premios/19.jpeg',
    text: 'Lo que nos costo hacerla jsjsj 😂',
  },
  20: {
    type: 'audio',
    title: 'Para despertar bien',
    src: 'premios/20.mp3',
    text: 'Un mensajito para levantarte con energía 🌞',
  },
  21: {
    type: 'image',
    title: '¿Te sientes estresada?',
    src: 'premios/21.png',
    text: '¡¡Vamos a romper cosas!! 💆',
  },
  22: {
    type: 'text',
    title: 'Casi casi...',
    text: 'Quedan solo dos días para Nochebuena\n ¿¿Estas nerviosa?? 🎄',
  },
  23: {
    type: 'image',
    title: '¿Como esta mi bombon?',
    src: 'premios/23.png',
    text: '¡Lo mas dulce para mi niña! 🍫',
  },
  24: {
    type: 'text',
    title: '¡Feliz Navidad, Eca! 💗',
    text: 'Gracias por este año y por todo lo que viene.\nTe quiero muchísimo 🎅✨\n Tienes un regalo esperandote tendras que verme...💗',
  },
}

// Si a un día aún no le has puesto contenido, sale esto
const fallback = { type: 'text', title: 'Sorpresa', text: 'Próximamente... 🎁' }

/* ---------- Bloqueo por fecha ---------- */
const now = ref(new Date())
let timer
onMounted(() => {
  timer = setInterval(() => (now.value = new Date()), 60 * 1000)
  window.addEventListener('keydown', onKey)
})
onUnmounted(() => {
  clearInterval(timer)
  window.removeEventListener('keydown', onKey)
  document.body.style.overflow = ''
})

function isUnlocked(n) {
  // 🧪 TESTING: descomenta para desbloquear TODOS los días
  // return true

  // 🧪 TESTING: simular que hoy es otro día (ej. 10 de diciembre)
  // return new Date(2026, 11, 10) >= new Date(2026, 11, n)

  // ✅ REAL
  return now.value >= new Date(2026, 11, n)
}

/* ---------- Guardado de días abiertos ---------- */
const STORAGE_KEY = 'adviento-eca-2026'

// 🧪 TESTING: descomenta UNA vez para borrar lo guardado, y vuelve a comentarla
// localStorage.removeItem(STORAGE_KEY)

function loadOpened() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY)
    const arr = raw ? JSON.parse(raw) : []
    return new Set(Array.isArray(arr) ? arr.filter(Number.isInteger) : [])
  } catch {
    return new Set()
  }
}

function saveOpened() {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify([...opened]))
  } catch {
    // modo privado o almacenamiento lleno: no se guarda
  }
}

const opened = reactive(loadOpened())
const shaking = ref(null)

/* ---------- Popup ---------- */
const selected = ref(null)

const current = computed(() =>
  selected.value ? { n: selected.value, ...(contents[selected.value] ?? fallback) } : null
)

function openDay(n) {
  if (!isUnlocked(n)) {
    shaking.value = n
    setTimeout(() => (shaking.value = null), 450)
    return
  }
  opened.add(n)
  saveOpened()
  selected.value = n
}

function close() {
  selected.value = null
}

function onKey(e) {
  if (e.key === 'Escape') close()
}

// Bloquea el scroll de la página mientras el popup está abierto
watch(selected, (v) => {
  document.body.style.overflow = v ? 'hidden' : ''
})
</script>

<!-- ESTILOS GLOBALES: fondo de toda la página -->
<style>
@import url('https://fonts.googleapis.com/css2?family=Mountains+of+Christmas:wght@700&family=Poppins:wght@600&display=swap');

*,
*::before,
*::after {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html,
body {
  min-height: 100%;
  background: radial-gradient(circle at top, #e61c24 0%, #9e0b0f 55%, #3b0306 100%);
  background-attachment: fixed;
}
</style>

<style scoped>
#mainContainer {
  position: relative;
  min-height: 100vh;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding-bottom: 3rem;
}

/* ---------- Título ---------- */
#titleContainer {
  position: relative;
  z-index: 2;
  text-align: center;
  padding: 3.5rem 1rem 1rem;
}

#title {
  font-family: 'Mountains of Christmas', cursive;
  font-size: clamp(2.2rem, 7vw, 4.5rem);
  line-height: 1.15;
  background: linear-gradient(180deg, #fff6c9 0%, #ffd34d 45%, #c98a00 100%);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  filter: drop-shadow(0 0 12px rgba(255, 211, 77, 0.55))
          drop-shadow(0 3px 2px rgba(0, 0, 0, 0.5));
}

#name {
  margin-top: 0.6rem;
  font-family: 'Poppins', sans-serif;
  font-size: clamp(1.6rem, 5vw, 2.6rem);
  color: #fff;
  letter-spacing: 0.08em;
  text-shadow: 0 0 10px #ff8fb8, 0 0 25px #ff4d94, 0 2px 4px rgba(0, 0, 0, 0.5);
  animation: beat 1.8s ease-in-out infinite;
}

@keyframes beat {
  0%, 100% { transform: scale(1); }
  50%      { transform: scale(1.08); }
}

/* ---------- Luces de navidad ---------- */
.lights {
  display: flex;
  justify-content: center;
  gap: 1.1rem;
  margin-bottom: 1.2rem;
}

.lights i {
  width: 12px;
  height: 18px;
  border-radius: 50% 50% 50% 50% / 60% 60% 40% 40%;
  background: #ffd34d;
  box-shadow: 0 0 12px 3px #ffd34d;
  animation: twinkle 1.6s ease-in-out infinite;
}

.lights i:nth-child(3n + 1) { background: #5dff8a; box-shadow: 0 0 12px 3px #5dff8a; }
.lights i:nth-child(3n + 2) { background: #ff8fb8; box-shadow: 0 0 12px 3px #ff8fb8; }

@keyframes twinkle {
  0%, 100% { opacity: 1; }
  50%      { opacity: 0.3; }
}

/* ---------- Nieve ---------- */
.snow {
  position: absolute;
  inset: 0;
  pointer-events: none;
  z-index: 1;
}

.flake {
  position: absolute;
  top: -30px;
  color: #fff;
  animation: fall linear infinite;
}

@keyframes fall {
  to { transform: translateY(110vh) rotate(360deg); }
}

/* ---------- Calendario ---------- */
.calendar {
  position: relative;
  z-index: 2;
  width: min(900px, 92%);
  margin-top: 2rem;
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-auto-rows: 120px;
  grid-auto-flow: dense;
  gap: 14px;
}

.day {
  position: relative;
  border: 3px solid rgba(255, 255, 255, 0.85);
  border-radius: 16px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  font-family: 'Mountains of Christmas', cursive;
  box-shadow: 0 6px 14px rgba(0, 0, 0, 0.35);
  transition: transform 0.2s ease, box-shadow 0.2s ease, filter 0.3s ease;
}

.day:hover {
  transform: translateY(-4px) scale(1.03);
  box-shadow: 0 10px 22px rgba(0, 0, 0, 0.5), 0 0 16px rgba(255, 211, 77, 0.5);
}

/* Tamaños */
.day.w2  { grid-column: span 2; }
.day.w3  { grid-column: span 3; }
.day.h2  { grid-row: span 2; }
.day.big { grid-column: span 2; grid-row: span 2; }

/* Colores */
.day.gold  { background: linear-gradient(145deg, #ffe58a, #e0a100); color: #7a1013; }
.day.green { background: linear-gradient(145deg, #2fa35a, #0f5a2c); color: #fff6c9; }
.day.pink  { background: linear-gradient(145deg, #ff9fc4, #e0407f); color: #fff; }
.day.cream { background: linear-gradient(145deg, #fffaf0, #e8d9bd); color: #9e0b0f; }

/* Número y sorpresa */
.number {
  font-size: 2.6rem;
  transition: opacity 0.3s ease, transform 0.3s ease;
}

.day.big .number { font-size: 4.5rem; }

.surprise {
  position: absolute;
  font-size: 2.4rem;
  opacity: 0;
  transform: scale(0.3) rotate(-30deg);
  transition: opacity 0.3s ease, transform 0.4s cubic-bezier(0.3, 1.6, 0.5, 1);
}

.day.big .surprise { font-size: 4.5rem; }

.day.open .number   { opacity: 0; transform: scale(0.5); }
.day.open .surprise { opacity: 1; transform: scale(1) rotate(0); }

/* ---------- Días bloqueados ---------- */
.day.locked {
  cursor: not-allowed;
  filter: grayscale(0.55) brightness(0.65);
}

.day.locked:hover {
  transform: none;
  box-shadow: 0 6px 14px rgba(0, 0, 0, 0.35);
}

.lock {
  position: absolute;
  top: 6px;
  right: 8px;
  font-size: 1.1rem;
  filter: drop-shadow(0 1px 2px rgba(0, 0, 0, 0.6));
}

.day.big .lock { font-size: 1.6rem; top: 10px; right: 12px; }

.day.shake { animation: shake 0.45s ease; }

@keyframes shake {
  0%, 100% { transform: translateX(0); }
  20%      { transform: translateX(-7px) rotate(-1.5deg); }
  40%      { transform: translateX(7px) rotate(1.5deg); }
  60%      { transform: translateX(-5px); }
  80%      { transform: translateX(5px); }
}

/* ---------- Móvil ---------- */
@media (max-width: 600px) {
  .calendar {
    grid-template-columns: repeat(2, 1fr);
    grid-auto-rows: 100px;
    gap: 10px;
  }
  .day.w3 { grid-column: span 2; }
}

/* ---------- Popup ---------- */
.overlay {
  position: fixed;
  inset: 0;
  z-index: 100;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1rem;
  background: rgba(30, 0, 2, 0.75);
  backdrop-filter: blur(4px);
}

.modal {
  position: relative;
  width: min(560px, 100%);
  max-height: 90vh;
  overflow-y: auto;
  padding: 2rem 1.5rem 1.6rem;
  text-align: center;
  border-radius: 20px;
  border: 3px solid #ffd34d;
  background: linear-gradient(160deg, #fffaf0, #f6e6c8);
  color: #7a1013;
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.6), 0 0 30px rgba(255, 211, 77, 0.4);
  font-family: 'Poppins', sans-serif;
}

.modal-day {
  font-family: 'Mountains of Christmas', cursive;
  font-size: 1.4rem;
  color: #2fa35a;
}

.modal-title {
  margin: 0.2rem 0 1rem;
  font-family: 'Mountains of Christmas', cursive;
  font-size: clamp(1.8rem, 6vw, 2.6rem);
  line-height: 1.15;
}

.modal img,
.modal video {
  display: block;
  width: 100%;
  max-height: 55vh;
  object-fit: contain;
  border-radius: 12px;
  background: #000;
}

.modal img { background: transparent; }

.modal audio {
  width: 100%;
  margin: 0.5rem 0;
}

.modal-text {
  margin-top: 1rem;
  font-family: 'Poppins', sans-serif;
  font-weight: 600;
  font-size: 1.05rem;
  line-height: 1.5;
  white-space: pre-line; /* respeta los saltos de línea \n */
}

.close {
  position: absolute;
  top: 10px;
  right: 12px;
  width: 34px;
  height: 34px;
  border: none;
  border-radius: 50%;
  background: #9e0b0f;
  color: #fff;
  font-size: 1rem;
  cursor: pointer;
  transition: transform 0.2s ease;
}

.close:hover { transform: scale(1.12) rotate(90deg); }

/* Animación de entrada/salida */
.modal-enter-active,
.modal-leave-active { transition: opacity 0.25s ease; }
.modal-enter-active .modal,
.modal-leave-active .modal { transition: transform 0.3s cubic-bezier(0.3, 1.4, 0.5, 1); }

.modal-enter-from,
.modal-leave-to { opacity: 0; }
.modal-enter-from .modal,
.modal-leave-to .modal { transform: scale(0.8) translateY(20px); }

</style>