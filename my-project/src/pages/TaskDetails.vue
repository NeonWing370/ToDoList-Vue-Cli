<template>
  <transition name="details">
    <div v-if="task" class="details-card card card-body">
      <h3 class="mb-3">Edit Task</h3>

      <input v-model="task.title" class="form-control mb-3" />
      <textarea v-model="task.description" class="form-control mb-3"></textarea>

      <label class="form-check mb-3">
        <input type="checkbox" v-model="task.completed" /> Completed
      </label>

      <button class="btn btn-success me-2" @click="save">Save</button>
      <router-link to="/" class="btn btn-outline-secondary">Back</router-link>
    </div>
  </transition>
</template>

<script setup>
import { useRoute } from 'vue-router'
import { useTaskStore } from '../stores/taskStore'
import { computed } from 'vue'

const route = useRoute()
const store = useTaskStore()

const task = computed(() =>
  store.tasks.find(t => t.id === Number(route.params.id))
)

const save = () => {
  store.updateTask(task.value)
}
</script>



