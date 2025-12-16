<template>
  <div class="app-wrapper">
    <div class="container py-5">
      <h1 class="app-title text-center mb-4">Task Management</h1>

      <router-view v-slot="{ Component }">
        <transition name="page" mode="out-in">
          <component :is="Component" />
        </transition>
      </router-view>
    </div>
  </div>
</template>

<
