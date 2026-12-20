<script setup lang="ts">
import { ref } from 'vue'
import { useRoute } from 'vue-router'
import { useBookingStore } from '@/stores/bookingStore'

const bookingStore = useBookingStore()
const route = useRoute()

const name = ref('')
const room = ref(Number(route.query.room) || 1)
const time = ref('')
const purpose = ref('')

const rooms = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

function addBooking() {
  if (!name.value || !time.value || !purpose.value) {
    return
  }

  bookingStore.addBooking(
    name.value,
    room.value,
    time.value,
    purpose.value
  )

  name.value = ''
  room.value = Number(route.query.room) || 1
  time.value = ''
  purpose.value = ''
}
</script>

<template>
  <v-main>
    <div class="d-flex justify-center align-center fill-height">
      <v-card class="pa-4" max-width="600" width="100%">
        <v-card-title class="text-center">Добавить бронирование</v-card-title>

        <v-card-text>
          <v-text-field
            v-model="name"
            label="Имя пользователя"
          />

          <v-select
            v-model="room"
            :items="rooms"
            label="Номер кабинета"
          />

          <v-text-field
            v-model="time"
            label="Дата и время"
            type="datetime-local"
          />

          <v-text-field
            v-model="purpose"
            label="Цель бронирования"
          />
        </v-card-text>

        <v-card-actions class="justify-center">
          <v-btn color="primary" @click="addBooking">
            Добавить
          </v-btn>
        </v-card-actions>
      </v-card>
    </div>
  </v-main>
</template>
