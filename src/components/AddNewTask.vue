<template>
  <div class="form-container">
    <h2>Add New Task</h2>
    <form>
      <div class="form-container">
        <input
          v-model="taskTitle"
          type="text"
          placeholder="Enter the task title"
          :disabled="isLoading"
        />
        <button @click.prevent="addTask" :disabled="isLoading">Add Task</button>
      </div>
      <p v-if="error" class="error">{{ error }}</p>
      <p v-if="successMessage" class="success">{{ successMessage }}</p>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const taskTitle = ref('')
const isLoading = ref(false)
const error = ref('')
const successMessage = ref('')

const addTask = async () => {
  if (!taskTitle.value.trim()) {
    error.value = 'Task title cannot be empty.'
    return
  }
  isLoading.value = true
  error.value = ''

  try {
    const response = await fetch('http://localhost:3000/add-task', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({ taskTitle: taskTitle.value }),
    })

    if (!response.ok) {
      throw new Error(`HTTP Error! status: ${response.status}`)
    }

    const data = await response.json()
    successMessage.value = data.message || 'Task added successfully!'
    // Clear the input field after successful addition
    taskTitle.value = ''
    setTimeout(() => {
      successMessage.value = ''
    }, 3000)
  } catch (err) {
    error.value = err.message || 'An error occurred while adding the task.'
  } finally {
    isLoading.value = false
  }
}
</script>
<style scoped>
.form-container {
  max-width: 400px;
  margin: 2rem auto;
  padding: 2rem;
  background: #f9f9f9;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  text-align: center;
}

.form-container h2 {
  margin-bottom: 1rem;
  color: #333;
  font-size: 1.5rem;
}

.input-group {
  display: flex;
  gap: 0.5rem;
  justify-content: center;
  margin-bottom: 1rem;
}

.input-group input {
  flex: 1;
  padding: 0.5rem 0.75rem;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1rem;
}

.input-group input:focus {
  border-color: #007bff;
  outline: none;
  box-shadow: 0 0 0 2px rgba(0, 123, 255, 0.25);
}

.input-group button {
  padding: 0.5rem 1rem;
  background-color: #007bff;
  color: #fff;
  border: none;
  border-radius: 4px;
  font-size: 1rem;
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.input-group button:hover:not(:disabled) {
  background-color: #0056b3;
}

.error {
  color: #d9534f;
  margin-top: 0.5rem;
  font-weight: 500;
}

input:disabled,
button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}
</style>
