<template>
  <div class="glass-box">
    <TaskForm />
    <TaskFilter />

    <transition-group name="list" tag="div">
      <TaskList />
    </transition-group>
  </div>
</template>

<script setup>
import TaskForm from '../components/TaskForm.vue'
import TaskList from '../components/TaskList.vue'
import TaskFilter from '../components/TaskFilter.vue'
</script>

<style>
.glass-box {
  background: rgba(255, 255, 255, 0.15);
  backdrop-filter: blur(10px);
  border-radius: 20px;
  padding: 20px;
}

.list-enter-active,
.list-leave-active {
  transition: all 0.3s ease;
}

.list-enter-from {
  opacity: 0;
  transform: translateY(15px);
}

.list-leave-to {
  opacity: 0;
  transform: scale(0.95);
}
</style>




