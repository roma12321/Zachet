<template>
  <v-app theme="dark">
    <v-app-bar elevation="8">
      <template v-slot:prepend>
        <v-app-bar-title class="font-weight-bold">
          Бронирование кабинетов
        </v-app-bar-title>
      </template>

      <div class="ml-auto d-flex gap-2">
        <v-btn to="/" variant="text">Главная</v-btn>
        <v-btn to="/bookings" variant="text">Бронирования</v-btn>
      </div>
    </v-app-bar>

    <v-main>
      <router-view />
    </v-main>

    <v-footer border height="36" class="text-center">
      <span class="text-caption text-medium-emphasis">
        Бронирование кабинетов — учебный проект © 2026
      </span>
    </v-footer>
  </v-app>
</template>

<style scoped>
</style>
