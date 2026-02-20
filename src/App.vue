<script setup>
import { ref, onMounted } from 'vue'
import { quotes } from './quotes.js'

const currentQuote = ref(null)

function getRandomQuote() {
  const index = Math.floor(Math.random() * quotes.length)
  return quotes[index]
}

function changeQuote() {
  let next
  do {
    next = getRandomQuote()
  } while (quotes.length > 1 && next === currentQuote.value)
  currentQuote.value = next
}

onMounted(() => {
  currentQuote.value = getRandomQuote()
})
</script>

<template>
  <div class="app">
    <main class="quote-card">
      <h1 class="title">每日一句</h1>
      <blockquote class="quote" v-if="currentQuote">
        <p class="text">「{{ currentQuote.text }}」</p>
        <cite class="author">—— {{ currentQuote.author }}</cite>
      </blockquote>
      <button class="btn" @click="changeQuote">换一句</button>
    </main>
  </div>
</template>

<style scoped>
.app {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem;
}

.quote-card {
  max-width: 520px;
  width: 100%;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 1.25rem;
  padding: 2.5rem;
  border: 1px solid rgba(255, 255, 255, 0.1);
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.4);
}

.title {
  font-size: 1.25rem;
  font-weight: 500;
  color: #94a3b8;
  margin-bottom: 1.5rem;
  letter-spacing: 0.1em;
}

.quote {
  margin-bottom: 2rem;
}

.text {
  font-size: 1.5rem;
  line-height: 1.8;
  font-weight: 400;
  margin-bottom: 1rem;
}

.author {
  display: block;
  font-size: 0.95rem;
  color: #94a3b8;
  font-style: normal;
}

.btn {
  width: 100%;
  padding: 0.875rem 1.5rem;
  font-size: 1rem;
  font-weight: 500;
  color: #0f3460;
  background: linear-gradient(135deg, #e0f2fe 0%, #bae6fd 100%);
  border: none;
  border-radius: 0.75rem;
  cursor: pointer;
  transition: transform 0.15s, box-shadow 0.15s;
}

.btn:hover {
  transform: translateY(-1px);
  box-shadow: 0 10px 25px -5px rgba(56, 189, 248, 0.3);
}

.btn:active {
  transform: translateY(0);
}
</style>
