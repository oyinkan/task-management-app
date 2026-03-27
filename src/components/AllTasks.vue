<template>
  <section class="task-dashboard">
    <header class="dashboard-header">
      <h1>My Tasks</h1>
    </header>

    <div v-if="isLoading" class="status-message">Loading tasks...</div>
    <div v-else-if="fetchError" class="status-message error">{{ fetchError }}</div>
    <div v-else class="columns">
      <div class="column">
        <h2>To do</h2>
        <div v-if="toDoTasks.length === 0" class="empty-state">No tasks in this stage.</div>
        <div v-for="task in toDoTasks" :key="task.id || task.title" class="task-card">
          <h3>{{ task.title }}</h3>
          <p class="description">{{ task.description || 'No description provided.' }}</p>
          <div class="meta">
            <span class="badge priority" :class="task.priority">{{
              task.priority || 'medium'
            }}</span>
            <span class="badge due-date">{{ formatDate(task.dueDate) }}</span>
          </div>
          <button class="btn-delete" @click="deleteTask(task.id)">Delete</button>
        </div>
      </div>

      <div class="column">
        <h2>In progress</h2>
        <div v-if="inProgressTasks.length === 0" class="empty-state">No tasks in this stage.</div>
        <div v-for="task in inProgressTasks" :key="task.id || task.title" class="task-card">
          <h3>{{ task.title }}</h3>
          <p class="description">{{ task.description || 'No description provided.' }}</p>
          <div class="meta">
            <span class="badge priority" :class="task.priority">{{
              task.priority || 'medium'
            }}</span>
            <span class="badge due-date">{{ formatDate(task.dueDate) }}</span>
          </div>
          <button class="btn-delete" @click="deleteTask(task.id)">Delete</button>
        </div>
      </div>

      <div class="column">
        <h2>Done</h2>
        <div v-if="doneTasks.length === 0" class="empty-state">No tasks in this stage.</div>
        <div v-for="task in doneTasks" :key="task.id || task.title" class="task-card">
          <h3>{{ task.title }}</h3>
          <p class="description">{{ task.description || 'No description provided.' }}</p>
          <div class="meta">
            <span class="badge priority" :class="task.priority">{{
              task.priority || 'medium'
            }}</span>
            <span class="badge due-date">{{ formatDate(task.dueDate) }}</span>
          </div>
          <button class="btn-delete" @click="deleteTask(task.id)">Delete</button>
        </div>
      </div>
    </div>

    <router-link to="/add-task" class="add-task-link">+ Add New Task</router-link>
  </section>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

const tasks = ref([])
const isLoading = ref(true)
const fetchError = ref('')

const toDoTasks = computed(() =>
  tasks.value.filter((t) => (t.status || 'To do').toLowerCase() === 'to do'),
)
const inProgressTasks = computed(() =>
  tasks.value.filter((t) => (t.status || '').toLowerCase() === 'in progress'),
)
const doneTasks = computed(() =>
  tasks.value.filter((t) => (t.status || '').toLowerCase() === 'done'),
)

const formatDate = (date) => {
  if (!date) return 'No due date'
  const d = new Date(date)
  return Number.isNaN(d.getTime()) ? 'Invalid date' : d.toLocaleDateString()
}

onMounted(async () => {
  try {
    const response = await fetch('http://localhost:8080/tasks')
    if (!response.ok) {
      throw new Error(`HTTP Error ${response.status}`)
    }
    const data = await response.json()
    tasks.value = Array.isArray(data) ? data : []
  } catch (error) {
    console.error('Failed to fetch tasks:', error)
    fetchError.value = 'Failed to load tasks. Please ensure backend is running.'
  } finally {
    isLoading.value = false
  }
})

const deleteTask = async (id) => {
  if (!id) {
    console.warn('Task ID is missing, cannot delete task.')
    return
  }
  try {
    const response = await fetch(`http://localhost:8080/tasks/${id}`, {
      method: 'DELETE',
    })
    if (!response.ok) {
      throw new Error(`HTTP Error ${response.status}`)
    }
    // Remove the deleted task from the local state
    tasks.value = tasks.value.filter((t) => t.id !== id)
  } catch (error) {
    console.error('Failed to delete task:', error)
    alert('Failed to delete task. Please try again.')
  }
}
</script>

<style scoped>
.task-dashboard {
  padding: 2rem;
  max-width: 1200px;
  margin: 0 auto;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.dashboard-header {
  text-align: center;
  margin-bottom: 2rem;
}

.dashboard-header h1 {
  font-size: 2.2rem;
  margin-bottom: 0.4rem;
  color: #1c2541;
}

.dashboard-header p {
  color: #4b506d;
  font-size: 1rem;
}

.status-message {
  text-align: center;
  padding: 1rem;
  border-radius: 8px;
  background: #f0f4ff;
  margin-bottom: 1rem;
  color: #1d2f84;
}

.status-message.error {
  background: #ffe9e9;
  color: #b50303;
}

.columns {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.25rem;
}

.column {
  background: #ffffff;
  padding: 1rem;
  border-radius: 12px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.08);
  border: 1px solid rgba(138, 156, 206, 0.23);
}

.column h2 {
  margin-bottom: 0.8rem;
  color: #23395d;
  border-bottom: 1px solid #e3e9f5;
  padding-bottom: 0.5rem;
}

.empty-state {
  color: #526b8e;
  font-size: 0.95rem;
  margin: 1rem 0;
  text-align: center;
}

.task-card {
  background: linear-gradient(135deg, #f4f8ff 0%, #ffffff 100%);
  border: 1px solid #dae4f4;
  border-radius: 10px;
  padding: 1rem;
  margin-bottom: 0.9rem;
  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease;
}

.task-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 15px 30px rgba(31, 66, 138, 0.18);
}

.task-card h3 {
  margin: 0;
  color: #1f2f56;
  font-size: 1.1rem;
  margin-bottom: 0.5rem;
}

.description {
  font-size: 0.95rem;
  color: #536183;
  margin-bottom: 0.75rem;
}

.meta {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.badge {
  font-size: 0.82rem;
  font-weight: 600;
  padding: 0.25rem 0.6rem;
  border-radius: 999px;
  color: #fff;
}

.badge.priority.low {
  background: #2d8f59;
}

.badge.priority.medium {
  background: #f0ad4e;
}

.badge.priority.high {
  background: #d9534f;
}

.badge.due-date {
  background: #5066a9;
}

.add-task-link {
  display: inline-block;
  margin-top: 1.5rem;
  padding: 0.75rem 1.2rem;
  border-radius: 999px;
  background: #4c7cf3;
  color: #fff;
  text-decoration: none;
  font-weight: 600;
  transition:
    background 0.2s ease,
    transform 0.2s ease;
}

.add-task-link:hover {
  background: #355ec1;
  transform: translateY(-1px);
}
</style>
