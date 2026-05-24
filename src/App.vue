<template>
  <v-app theme="dark">
    <v-app-bar color="primary" flat>
      <v-app-bar-nav-icon></v-app-bar-nav-icon>
      <v-app-bar-title class="font-weight-bold">🍳 RecipeHub</v-app-bar-title>
      <v-spacer></v-spacer>

      <v-btn 
        text 
        to="/" 
        :active="isHome"
        class="mx-2"
      >
        Рецепты
      </v-btn>
      
      <v-btn 
        text 
        to="/about" 
        :active="isAbout"
        class="mx-2"
      >
        О проекте
      </v-btn>

      <v-spacer></v-spacer>
      
      <v-text-field
        v-model="search"
        prepend-inner-icon="mdi-magnify"
        label="Поиск рецептов..."
        variant="solo-filled"
        density="compact"
        hide-details
        class="w-50 mx-4"
      ></v-text-field>
    </v-app-bar>

    <v-main>
      <router-view :search="search"></router-view>
    </v-main>
  </v-app>
</template>

<script setup>
import { ref, computed } from 'vue'
import { useRoute } from 'vue-router'

const search = ref('')
const route = useRoute()

const isHome = computed(() => route.path === '/')
const isAbout = computed(() => route.path === '/about')
</script>