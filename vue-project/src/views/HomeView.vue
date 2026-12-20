<script setup lang="ts">
import { useBookingStore } from '@/stores/bookingStore'

const bookingStore = useBookingStore()
</script>

<template>
  <v-container>
    <h1 class="text-h4 mb-4">Бронирования кабинетов</h1>
    <v-row>
      <v-col
        v-for="booking in bookingStore.bookings"
        :key="booking.id"
        cols="12"
        md="6"
      >
        <v-card class="pa-3">
          <v-card-title>{{ booking.name }}</v-card-title>

          <v-card-text>
            <p>Кабинет: {{ booking.room }}</p>
            <p>Время: {{ booking.time }}</p>
            <p>Цель: {{ booking.purpose }}</p>
          </v-card-text>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>
