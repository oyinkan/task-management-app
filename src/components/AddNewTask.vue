<template>
  <div class="form-container">
    <h2>Add New Task</h2>
    <form @submit.prevent="addTask">
      <div class="form-group">
        <label for="taskTitle">Task Title:</label>
        <input
          id="taskTitle"
          v-model="taskTitle"
          type="text"
          placeholder="Enter the task title"
          :disabled="isLoading"
          required
        />
      </div>
      <div class="form-group">
        <label for="taskDescription">Task Description:</label>
        <textarea
          id="taskDescription"
          v-model="taskDescription"
          placeholder="Enter the task description"
          :disabled="isLoading"
          rows="4"
        ></textarea>
      </div>
      <div class="form-group">
        <label for="status">Status:</label>
        <select id="status" v-model="status" :disabled="isLoading">
          <option value="To do">To do</option>
          <option value="In progress">In progress</option>
          <option value="Done">Done</option>
        </select>
      </div>
      <div class="form-group">
        <label for="priority">Priority:</label>
        <select id="priority" v-model="priority" :disabled="isLoading">
          <option value="low">Low</option>
          <option value="medium">Medium</option>
          <option value="high">High</option>
        </select>
      </div>
      <div class="form-group">
        <label for="dueDate">Due Date:</label>
        <input id="dueDate" v-model="dueDate" type="date" :disabled="isLoading" />
      </div>
      <button type="submit" :disabled="isLoading" class="submit-btn">Add Task</button>
      <p v-if="error" class="error">{{ error }}</p>
      <p v-if="successMessage" class="success">{{ successMessage }}</p>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const taskTitle = ref('')
const taskDescription = ref('')
const status = ref('To do')
const priority = ref('medium')
const dueDate = ref('')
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
    const response = await fetch('http://localhost:8080/add-task', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        taskTitle: taskTitle.value,
        taskDescription: taskDescription.value,
        status: status.value,
        priority: priority.value,
        dueDate: dueDate.value,
      }),
    })

    if (!response.ok) {
      throw new Error(`HTTP Error! status: ${response.status}`)
    }

    const data = await response.json()
    console.log("adding new task:", data);
    successMessage.value = data.message || 'Task added successfully!'
    // Clear the form after successful addition
    taskTitle.value = ''
    taskDescription.value = ''
    status.value = 'To do'
    priority.value = 'medium'
    dueDate.value = ''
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
  max-width: 500px;
  margin: 2rem auto;
  padding: 2rem;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  border-radius: 12px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  text-align: center;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.form-container h2 {
  margin-bottom: 1.5rem;
  color: #333;
  font-size: 2rem;
  font-weight: 600;
}

.form-group {
  margin-bottom: 1.5rem;
  text-align: left;
}

.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  color: #555;
  font-weight: 500;
  font-size: 1rem;
}

.form-group input,
.form-group textarea,
.form-group select {
  width: 100%;
  padding: 0.75rem;
  border: 2px solid #e1e5e9;
  border-radius: 8px;
  font-size: 1rem;
  transition:
    border-color 0.3s ease,
    box-shadow 0.3s ease;
  box-sizing: border-box;
}

.form-group input:focus,
.form-group textarea:focus,
.form-group select:focus {
  border-color: #007bff;
  outline: none;
  box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.1);
}

.form-group textarea {
  resize: vertical;
  min-height: 80px;
}

.form-group select {
  background-color: white;
  cursor: pointer;
}

.submit-btn {
  width: 100%;
  padding: 0.75rem 1rem;
  background: linear-gradient(135deg, #007bff 0%, #0056b3 100%);
  color: #fff;
  border: none;
  border-radius: 8px;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  transition:
    background 0.3s ease,
    transform 0.2s ease;
  margin-top: 1rem;
}

.submit-btn:hover:not(:disabled) {
  background: linear-gradient(135deg, #0056b3 0%, #004085 100%);
  transform: translateY(-2px);
}

.submit-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
  transform: none;
}

.error {
  color: #dc3545;
  margin-top: 1rem;
  font-weight: 500;
  background: #f8d7da;
  padding: 0.5rem;
  border-radius: 4px;
  border: 1px solid #f5c6cb;
}

.success {
  color: #28a745;
  margin-top: 1rem;
  font-weight: 500;
  background: #d4edda;
  padding: 0.5rem;
  border-radius: 4px;
  border: 1px solid #c3e6cb;
}

input:disabled,
textarea:disabled,
select:disabled {
  background-color: #f8f9fa;
  opacity: 0.6;
  cursor: not-allowed;
}
</style>
