<template>
  <main class="dashboard">
    <header class="dashboard__header">
      <h1>Панель управления задачами</h1>
      <span class="badge">{{ tasks.length }} активных</span>
    </header>


    <section class="moduleAdd" v-if="userRole != 'user'">
      <New :msg="properties" @task-created="(task => tasks.push(task))"/>
    </section>

    <section class="task-list">
      <div v-for="task in tasks" :key="task.id" class="task-card">
        <h3>{{ task.title }}</h3>
        <span class="priority" :class="task.priority">{{ task.priority }}</span>
        <p>Статус: {{ task.status }}</p>
        <p>Дата: {{ task.date }}</p>
      </div>
    </section>


  </main>
</template>

<script setup>
import { ref } from 'vue'
import New from './New.vue'

const userRole = ref("admin")

const id = ref(0)

const properties = ref({

  "availablePriorities": ['low', 'medium', 'high'],
  "titleLimit": 50

})

const tasks = ref([
  { id: id.value++, title: 'Обновить документацию API', date: 'Mon May 03 2026 13:15:35 GMT+0500 (Yekaterinburg Standard Time)', priority: 'medium', status: 'pending' },
  { id: id.value++, title: 'Настроить CI/CD пайплайн', date: 'Mon April 14 2026 12:10:55 GMT+0500 (Yekaterinburg Standard Time)', priority: 'high', status: 'done' },
  { id: id.value++, title: 'Написать обработчик панели задач', date: 'Mon May 01 2026 15:32:15 GMT+0500 (Yekaterinburg Standard Time)', priority: 'high', status: 'pending'},
  { id: id.value++, title: 'Написать обработчик панели задач', date: 'Mon April 29 2026 11:04:03 GMT+0500 (Yekaterinburg Standard Time)', priority: 'high', status: 'pending'},
])

</script>