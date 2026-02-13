<template>
  <div class="min-h-screen bg-gray-100 flex justify-center p-4">
    <div class="bg-white w-full max-w-4xl rounded-2xl shadow-xl p-8 flex flex-col min-h-[80vh]">

      <!-- LOGO -->
      <div class="flex justify-center items-center mb-8">
        <h1 class="text-4xl font-bold italic text-blue-400">NEURAMind</h1>
        <div class="ml-3 w-10 h-10 relative">
          <div class="w-3 h-3 bg-yellow-300 rounded-full absolute top-0 left-2"></div>
          <div class="w-3 h-3 bg-pink-300 rounded-full absolute top-2 right-0"></div>
          <div class="w-3 h-3 bg-green-300 rounded-full absolute bottom-0 right-2"></div>
          <div class="w-3 h-3 bg-purple-300 rounded-full absolute top-5 left-0"></div>
        </div>
      </div>

      <!-- NAVIGACIJA -->
      <div class="flex justify-center gap-3 mb-10 flex-wrap">
        <button
          @click="goToLessons"
          :class="activeTab==='LEKCIJE' ? activeBtn : inactiveBtn"
        >LEKCIJE</button>

        <button
          @click="goToKvizovi"
          :class="activeTab==='KVIZOVI' ? activeBtn : inactiveBtn"
        >KVIZOVI</button>

        <button
          @click="goToStatistika"
          :class="activeTab==='STATISTIKA' ? activeBtn : inactiveBtn"
        >STATISTIKA</button>

        <button
          @click="goToZajednica"
          :class="activeTab==='ZAJEDNICA' ? activeBtn : inactiveBtn"
        >ZAJEDNICA</button>

        <button
          @click="goToAIChat"
          :class="activeTab==='AI CHAT' ? activeBtn : inactiveBtn"
        >AI CHAT</button>
      </div>

      <!-- SADRŽAJ LEKCIJA -->
      <div class="flex-1">
        <div
          v-for="lesson in lessons"
          :key="lesson._id"
          class="bg-blue-50 rounded-xl p-6 shadow-md relative mb-6"
        >
          <h2 class="text-xl font-bold text-gray-800 mb-4">
            {{ lesson.title }}
          </h2>

          <div v-if="openedLesson === lesson._id" class="text-gray-700 leading-relaxed mb-6">
            <p v-html="lesson.content"></p>
          </div>

          <!-- START / ZATVORI -->
          <button
            @click="toggleLesson(lesson._id)"
            class="absolute bottom-4 right-4 bg-pink-400 text-white px-5 py-2
                   rounded-full font-bold shadow-md hover:bg-blue-500 transition"
          >
            {{ openedLesson === lesson._id ? 'ZATVORI' : 'OTVORI' }}
          </button>
        </div>
      </div>

      <!-- ODJAVA NA DNU -->
      <div class="mt-auto flex justify-center pt-6">
        <button
          @click="logout"
          class="flex items-center text-blue-900 font-bold hover:opacity-80 transition"
        >
          <span class="bg-blue-400 text-white rounded p-1 mr-2">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none"
                 viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="3"
                    d="M10 19l-7-7m0 0l7-7m-7 7h18" />
            </svg>
          </span>
          ODJAVA
        </button>
      </div>

    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()

const lessons = ref([])
const openedLesson = ref(null)
const activeTab = ref('LEKCIJE')
const completedLessons = ref([])

// CSS klase
const activeBtn =
  'bg-blue-500 text-white px-5 py-2 rounded-full shadow-md font-bold hover:bg-blue-600 transition'
const inactiveBtn =
  'bg-pink-400 text-white px-5 py-2 rounded-full shadow-md font-bold hover:bg-blue-500 transition'

// 📚 Dvije fake lekcije
const loadFakeLessons = () => {
  lessons.value = [
    {
      _id: '1',
      order: 1,
      title: 'Uvod u Um i Fokus',
      content: `
        <h3 class="font-bold mb-2">Što je fokus?</h3>
        <p>Fokus je sposobnost usmjeravanja pažnje na jednu aktivnost bez ometanja.</p>
        <ul class="list-disc ml-6 mt-2">
          <li>Isključi notifikacije</li>
          <li>Radi u blokovima od 25 minuta</li>
          <li>Pravi kratke pauze</li>
        </ul>
        <p class="mt-3 font-semibold text-blue-600">
          Vježba: Danas odradi 1 blok dubokog rada bez prekida.
        </p>
      `
    },
    {
      _id: '2',
      order: 2,
      title: 'Kako mozak uči',
      content: `
        <h3 class="font-bold mb-2">Neuroplastičnost</h3>
        <p>Mozak se prilagođava i mijenja kroz iskustvo.</p>
        <p class="mt-2">
          Što više ponavljaš neku aktivnost, neuronske veze postaju jače.
        </p>
        <p class="mt-3 font-semibold text-pink-500">
          Savjet: Uči malo svaki dan umjesto puno odjednom.
        </p>
      `
    }
  ].sort((a, b) => a.order - b.order)

  // Učitaj spremljeni napredak
  const saved = JSON.parse(localStorage.getItem('completedLessons')) || []
  completedLessons.value = saved
}

// 🔒 Provjera je li lekcija otključana
const isUnlocked = (lesson) => {
  if (lesson.order === 1) return true
  return completedLessons.value.includes(String(lesson.order - 1))
}

// Otvori / zatvori lekciju
const toggleLesson = (id) => {
  const lesson = lessons.value.find(l => l._id === id)
  if (!isUnlocked(lesson)) return
  openedLesson.value = openedLesson.value === id ? null : id
}

// ✅ Označi kao završeno
const completeLesson = (lesson) => {
  if (!completedLessons.value.includes(String(lesson.order))) {
    completedLessons.value.push(String(lesson.order))
    localStorage.setItem(
      'completedLessons',
      JSON.stringify(completedLessons.value)
    )
  }
}

// 📊 Postotak napretka
const progress = computed(() => {
  if (lessons.value.length === 0) return 0
  return Math.round(
    (completedLessons.value.length / lessons.value.length) * 100
  )
})

// Navigacija
const goToLessons = () => router.push({ name: 'PrikazLekcija' })
const goToKvizovi = () => router.push({ name: 'KvizoviKorisnik' })
const goToStatistika = () => router.push({ name: 'StatistikaKorisnik' })
const goToZajednica = () => router.push({ name: 'ZajednicaKorisnik' })
const goToAIChat = () => router.push({ name: 'AIChat' })

// Logout
const logout = () => {
  localStorage.clear()
  router.push('/')
}

onMounted(loadFakeLessons)
</script>

<style scoped></style>
