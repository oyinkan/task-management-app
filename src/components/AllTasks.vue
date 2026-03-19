<template>
  <div>
    <h1>My Tasks</h1>
    <p>This contains list of tasks</p>
    <p v-if="tasks.length === 0">Loading...</p>
    <ul>
      <li v-for="task in tasks" :key="task">
        {{ task }}
      </li>
    </ul>
    <a href="/add-task">Add New Task</a>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const tasks = ref([]);

onMounted(async () => {
  try {
    const response = await fetch('http://localhost:8080/tasks')
    const data = await response.json()
    tasks.value = data
  } catch (error) {
    console.error('Failed to fetch tasks:', error)
    tasks.value = ['No tasks available']
  }
})
</script>
