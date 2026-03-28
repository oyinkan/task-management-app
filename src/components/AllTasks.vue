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
          <div class="actions">
            <button class="btn-update" @click="openEditModal(task)">Edit</button>
            <button class="btn-delete" @click="deleteTask(task.id)">Delete</button>
          </div>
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
          <div class="actions">
            <button class="btn-update" @click="openEditModal(task)">Edit</button>
            <button class="btn-delete" @click="deleteTask(task.id)">Delete</button>
          </div>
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
          <div class="actions">
            <button class="btn-update" @click="openEditModal(task)">Edit</button>
            <button class="btn-delete" @click="deleteTask(task.id)">Delete</button>
          </div>
        </div>
      </div>
    </div>

    <div v-if="showEditModal" class="modal-overlay" @click.self="closeEditModal">
      <div class="modal">
        <div class="modal-header">
          <h2>Update Task</h2>
          <button class="btn-close" @click="closeEditModal">&times;</button>
        </div>
        <div class="modal-body">
          <div class="form-group">
            <label for="edit-status">Status:</label>
            <select id="edit-status" v-model="editForm.status">
              <option value="To do">To do</option>
              <option value="In progress">In progress</option>
              <option value="Done">Done</option>
            </select>
          </div>
          <div class="form-group">
            <label for="edit-dueDate">Due Date:</label>
            <input id="edit-dueDate" v-model="editForm.dueDate" type="date" />
          </div>
        </div>
        <div class="modal-footer">
          <button class="btn-cancel" @click="closeEditModal">Cancel</button>
          <button class="btn-save" @click="updateTask" :disabled="isUpdating">
            {{ isUpdating ? 'Saving...' : 'Save Changes' }}
          </button>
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
const showEditModal = ref(false)
const isUpdating = ref(false)
const editForm = ref({
  id: null,
  status: "To do",
  dueDate: "",
})

const openEditModal = (task) => {
  editForm.value = {
    id: task.id,
    status: task.status || "To do",
    dueDate: task.dueDate ? task.dueDate.split('T')[0] : "",
  }
  showEditModal.value = true
}

const closeEditModal = () => {
  showEditModal.value = false
  editForm.value = {
    id: null,
    status: "To do",
    dueDate: "",
  }
}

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
    tasks.value = tasks.value.filter((t) => t.id !== id)
  } catch (error) {
    console.error('Failed to delete task:', error)
    alert('Failed to delete task. Please try again.')
  }
}

const updateTask = async () => {
  if (!editForm.value.id) {
    console.warn('Task ID is missing, cannot update task.')
    return
  }
  isUpdating.value = true
  try {
    const response = await fetch(`http://localhost:8080/tasks/${editForm.value.id}`, {
      method: 'PUT',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        status: editForm.value.status,
        dueDate: editForm.value.dueDate,
      }),
    })
    if (!response.ok) {
      throw new Error(`HTTP Error ${response.status}`)
    }
    const updatedTask = await response.json()
    const index = tasks.value.findIndex((t) => t.id === editForm.value.id)
    if (index !== -1) {
      // Use Vue reactivity by reassigning the array element
      const updatedTasks = [...tasks.value]
      updatedTasks[index] = { ...updatedTasks[index], ...updatedTask }
      tasks.value = updatedTasks
    }
    closeEditModal()
  } catch (error) {
    console.error('Failed to update task:', error)
    alert('Failed to update task. Please try again.')
  } finally {
    isUpdating.value = false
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
  margin-bottom: 0.75rem;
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

.actions {
  display: flex;
  gap: 0.5rem;
}

.btn-update,
.btn-delete {
  flex: 1;
  padding: 0.5rem;
  border: none;
  border-radius: 6px;
  font-size: 0.85rem;
  font-weight: 600;
  cursor: pointer;
  transition:
    background 0.2s ease,
    transform 0.15s ease;
}

.btn-update {
  background: #4c7cf3;
  color: #fff;
}

.btn-update:hover {
  background: #355ec1;
  transform: translateY(-2px);
}

.btn-delete {
  background: #e74c3c;
  color: #fff;
}

.btn-delete:hover {
  background: #c0392b;
  transform: translateY(-2px);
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

/* Modal Styles */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  animation: fadeIn 0.3s ease;
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

.modal {
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  width: 90%;
  max-width: 450px;
  animation: slideUp 0.3s ease;
}

@keyframes slideUp {
  from {
    transform: translateY(50px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

.modal-header {
  padding: 1.5rem;
  border-bottom: 1px solid #e3e9f5;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.modal-header h2 {
  margin: 0;
  color: #1c2541;
  font-size: 1.4rem;
}

.btn-close {
  background: none;
  border: none;
  font-size: 1.8rem;
  color: #7a8fa6;
  cursor: pointer;
  padding: 0;
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: color 0.2s ease;
}

.btn-close:hover {
  color: #1c2541;
}

.modal-body {
  padding: 1.5rem;
}

.form-group {
  margin-bottom: 1.2rem;
}

.form-group:last-child {
  margin-bottom: 0;
}

.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  color: #1c2541;
  font-weight: 600;
  font-size: 0.95rem;
}

.form-group select,
.form-group input {
  width: 100%;
  padding: 0.75rem;
  border: 2px solid #e3e9f5;
  border-radius: 8px;
  font-size: 1rem;
  font-family: inherit;
  transition: border-color 0.2s ease;
  box-sizing: border-box;
}

.form-group select:focus,
.form-group input:focus {
  outline: none;
  border-color: #4c7cf3;
  box-shadow: 0 0 0 3px rgba(76, 124, 243, 0.1);
}

.modal-footer {
  padding: 1.5rem;
  border-top: 1px solid #e3e9f5;
  display: flex;
  gap: 0.75rem;
  justify-content: flex-end;
}

.btn-cancel,
.btn-save {
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 6px;
  font-weight: 600;
  cursor: pointer;
  transition:
    background 0.2s ease,
    transform 0.15s ease;
}

.btn-cancel {
  background: #e3e9f5;
  color: #1c2541;
}

.btn-cancel:hover {
  background: #d1d9e6;
}

.btn-save {
  background: #4c7cf3;
  color: #fff;
}

.btn-save:hover:not(:disabled) {
  background: #355ec1;
  transform: translateY(-2px);
}

.btn-save:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}
</style>
