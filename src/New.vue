<template>
  <div class="creator-widget">
    <h2>Создать задачу</h2>

    <select v-model="formData.priority" class="input-field">
      <option v-for="p in msg.availablePriorities" :key="p" :value="p">{{ p }}</option>
    </select>

    <input
      type="text"
      v-model="formData.title"
      placeholder="Название задачи"
      class="input-field"
    >

    <div class="status-msg" v-if="showSuccess">✅ Задача добавлена</div>
    <div class="status-msg error" v-else="errorMessage">⛔ {{ errorMessage }}</div>

    <form>
      <button @click="submitTask">Создать</button>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue'

let props = defineProps( {

  msg: {

    type: Object,
    required: true

  }

}) 

let formData = { title: '', priority: 'medium', status: 'pending', date: `${Date.now()}` }

const showSuccess = ref(false)
const errorMessage = ref('')

const emit = defineEmits(['task-created'])

const submitTask = () => {
  if (!formData.title.trim() || formData.title.length > msg.titleLimit) {
    errorMessage.value = 'Некорректное название задачи'
    return
  }

  setTimeout(() => {
    emit('task-created', { ...formData })
    showSuccess.value = true
    formData.title = ''
    setTimeout(() => showSuccess.value = false, 2000)
  }, 600)
}
</script>