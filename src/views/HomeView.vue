<template>
  <v-container class="py-8">
    <v-row class="mb-10">
      <v-col cols="12" class="text-center">
        <h1 class="text-h2 font-weight-bold mb-3">Вкусные рецепты для каждого</h1>

      </v-col>
    </v-row>

    <v-row>
      <v-col
        v-for="recipe in filteredRecipes"
        :key="recipe.id"
        cols="12"
        sm="6"
        md="4"
        lg="3"
      >
        <v-card 
          hover 
          class="h-100 d-flex flex-column"
          @click="showRecipe(recipe)"
        >
          <v-img
            :src="recipe.image"
            height="220"
            cover
            class="rounded-t-lg"
          ></v-img>
          
          <v-card-title class="text-h6 line-clamp-2">{{ recipe.title }}</v-card-title>
          
          <v-card-subtitle class="d-flex align-center">
            <span class="mr-3">⏱ {{ recipe.time }} мин</span>
            <v-rating 
              :model-value="recipe.rating" 
              readonly 
              size="small"
              density="compact"
            ></v-rating>
          </v-card-subtitle>

          <v-card-text class="flex-grow-1">
            {{ recipe.description }}
          </v-card-text>

          <v-card-actions class="pt-0">
            <div class="d-flex flex-wrap gap-1">
              <v-chip 
                v-for="tag in recipe.tags" 
                :key="tag" 
                size="small"
                color="primary"
                variant="flat"
              >
                {{ tag }}
              </v-chip>
            </div>
            <v-spacer></v-spacer>
            <v-btn color="primary" variant="flat" size="small">
              Подробнее
            </v-btn>
          </v-card-actions>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup>
import { ref, computed } from 'vue'

const search = defineProps(['search'])

const recipes = ref([
  {
    id: 1,
    title: "Паста Карбонара",
    image: "/images/carbonara.jpg",
    time: 25,
    rating: 4.8,
    description: "Классическая итальянская паста с беконом, яйцом и сыром пармезан.",
    tags: ["Итальянская", "Паста"]
  },
  {
    id: 2,
    title: "Шашлык из свинины",
    image: "/images/shashlik.jpg",
    time: 45,
    rating: 4.9,
    description: "Сочный шашлык с луком и специями. Идеально для выходных.",
    tags: ["Мясо", "Гриль"]
  },
  {
    id: 3,
    title: "Салат Цезарь",
    image: "/images/caesar.jpg",
    time: 15,
    rating: 4.7,
    description: "Свежий салат с курицей, сухариками и соусом цезарь.",
    tags: ["Салат", "Курица"]
  },
  {
    id: 4,
    title: "Суши роллы Филадельфия",
    image: "/images/sushi.jpg",
    time: 40,
    rating: 4.6,
    description: "Классические японские роллы с лососем и сливочным сыром.",
    tags: ["Японская", "Рыба"]
  },
  {
    id: 5,
    title: "Пицца Маргарита",
    image: "/images/pizza.jpg",
    time: 30,
    rating: 4.8,
    description: "Классическая итальянская пицца с томатным соусом, моцареллой и базиликом.",
    tags: ["Итальянская", "Пицца"]
  },
  {
    id: 6,
    title: "Борщ",
    image: "/images/borsh.jpg",
    time: 60,
    rating: 4.9,
    description: "Классический наваристый борщ со сметаной и чесночными пампушками.",
    tags: ["Суп", "Украинская"]
  }
])

const filteredRecipes = computed(() => {
  if (!search.value) return recipes.value
  const term = search.value.toLowerCase()
  return recipes.value.filter(recipe => 
    recipe.title.toLowerCase().includes(term) ||
    recipe.description.toLowerCase().includes(term) ||
    recipe.tags.some(tag => tag.toLowerCase().includes(term))
  )
})

const showRecipe = (recipe) => {
  alert(`📋 Рецепт: ${recipe.title}\n\nВремя: ${recipe.time} минут\nРейтинг: ${recipe.rating} ⭐`)
}
</script>