<template>
  <div class="min-h-screen bg-gray-100 flex justify-center p-6">
    <div class="bg-white w-full max-w-5xl rounded-2xl shadow-xl p-8">

      <!-- NASLOV -->
      <h1 class="text-3xl font-bold text-blue-600 mb-8 text-center">
        Admin Panel – Upravljanje lekcijama
      </h1>

      <!-- DODAVANJE NOVE LEKCIJE -->
      <div class="bg-blue-50 p-6 rounded-xl mb-8 shadow">
        <h2 class="font-bold text-lg mb-4">Dodaj novu lekciju</h2>

        <input
          v-model="newLesson.title"
          placeholder="Naslov lekcije"
          class="w-full mb-3 px-4 py-2 rounded-lg border"
        />

        <textarea
          v-model="newLesson.content"
          placeholder="Sadržaj lekcije"
          rows="4"
          class="w-full mb-3 px-4 py-2 rounded-lg border"
        ></textarea>

        <button
          @click="addLesson"
          class="bg-blue-500 text-white px-6 py-2 rounded-full font-bold hover:bg-blue-600"
        >
          ➕ Dodaj lekciju
        </button>
      </div>

      <!-- LISTA LEKCIJA -->
      <div
        v-for="lesson in lessons"
        :key="lesson.id"
        class="bg-gray-50 p-6 rounded-xl mb-6 shadow relative"
      >
        <h2 class="text-xl font-bold mb-2">
          {{ lesson.title }}
        </h2>

        <p class="text-gray-700 mb-4">
          {{ lesson.content }}
        </p>

        <div class="flex gap-3">
          <button
            @click="editLesson(lesson)"
            class="bg-yellow-400 text-white px-4 py-2 rounded-full font-bold"
          >
            ✏ Uredi
          </button>

          <button
            @click="deleteLesson(lesson.id)"
            class="bg-red-500 text-white px-4 py-2 rounded-full font-bold"
          >
            🗑 Obriši
          </button>
        </div>
      </div>

      <!-- ODJAVA -->
      <div class="text-center mt-10">
        <button
          @click="logout"
          class="bg-gray-800 text-white px-6 py-2 rounded-full"
        >
          ODJAVA
        </button>
      </div>

    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()

// 📚 Mock lekcije
const lessons = ref([
  {
    id: 1,
    title: "Uvod u AI",
    content: "Umjetna inteligencija (AI) omogućuje računalima da uče iz podataka i donose odluke."
  },
  {
    id: 2,
    title: "Što je neuronska mreža?",
    content: "Neuronske mreže su modeli inspirirani ljudskim mozgom koji prepoznaju obrasce."
  },
  {
    id: 3,
    title: "Machine Learning",
    content: "Machine Learning je grana AI-a koja omogućuje sustavima da uče bez eksplicitnog programiranja."
  }
])

// Nova lekcija
const newLesson = ref({
  title: '',
  content: ''
})

// Dodavanje
const addLesson = () => {
  if (!newLesson.value.title || !newLesson.value.content) return

  lessons.value.push({
    id: Date.now(),
    title: newLesson.value.title,
    content: newLesson.value.content
  })

  newLesson.value.title = ''
  newLesson.value.content = ''
}

// Brisanje
const deleteLesson = (id) => {
  lessons.value = lessons.value.filter(l => l.id !== id)
}

// Uređivanje
const editLesson = (lesson) => {
  newLesson.value = { ...lesson }
  deleteLesson(lesson.id)
}

// Logout
const logout = () => {
  localStorage.removeItem('token')
  router.push('/')
}
</script>
<style scoped></style>