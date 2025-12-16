<template>
  <div
    class="task-card card card-body mb-3"
    :class="{ done: task.completed }"
  >
    <div>
      <router-link :to="`/task/${task.id}`" class="task-title">
        {{ task.title }}
      </router-link>
      <p class="task-desc">{{ task.description }}</p>
      <span class="badge" :class="task.completed ? 'bg-success' : 'bg-warning'">
        {{ task.completed ? 'Completed' : 'Active' }}
      </span>
    </div>

    <div class="mt-3">
      <button class="btn btn-sm btn-outline-success me-2" @click="toggle">
        ✓ Done
      </button>
      <button class="btn btn-sm btn-outline-danger" @click="remove">
        ✕ Delete
      </button>
    </div>
  </div>
</template>

<script setup>
import { useTaskStore } from '../stores/taskStore'

const props = defineProps({
  task: Object
})

const store = useTaskStore()

const toggle = () => store.toggleTask(props.task.id)
const remove = () => store.deleteTask(props.task.id)
</script>

<style>
.task-card {
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.9);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.task-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
}

.task-card.done {
  opacity: 0.7;
}

.task-title {
  font-size: 1.1rem;
  font-weight: 600;
  text-decoration: none;
  color: #333;
}

.task-title:hover {
  text-decoration: underline;
}

.task-desc {
  margin: 8px 0;
  color: #555;
}
</style>
