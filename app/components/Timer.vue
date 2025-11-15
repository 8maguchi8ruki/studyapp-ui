<template>
  <div>
    <h2>学習タイマー</h2>
    <div>{{ formattedTime }}</div>
    <button @click="startTimer" :disabled="running">スタート</button>
    <button @click="stopTimer" :disabled="!running">ストップ</button>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'

const running = ref(false)
const time = ref(0)
let timerId: number | null = null

const startTimer = () => {
  if (running.value) return
  running.value = true
  timerId = setInterval(() => {
    time.value++
  }, 1000)
}

const stopTimer = async () => {
  if (!running.value) return
  running.value = false
  if (timerId) clearInterval(timerId)
  
  // 学習時間をAPIに送信
  await fetch('http://localhost:3001/api/learning/record', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ duration: time.value })
  })
}

const formattedTime = computed(() => {
  const minutes = Math.floor(time.value / 60)
  const seconds = time.value % 60
  return `${minutes}分 ${seconds}秒`
})
</script>
