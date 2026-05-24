<template>
  <v-container class="py-12">
    <v-row justify="center">
      <v-col cols="12" md="8">
        <v-card class="pa-10">
          <v-card-title class="text-h3 font-weight-bold mb-6 text-center">
            RecipeHub
          </v-card-title>
          
          <v-card-text class="text-body-1 text-grey-lighten-1">
            <p class="text-h6 mb-6 text-center">
              Ваш надёжный помощник в мире кулинарии
            </p>
            
            <p>
              RecipeHub — современный веб-сервис, где собраны лучшие рецепты со всего мира. 
              Мы помогаем тысячам людей ежедневно готовить вкусную и разнообразную еду.
            </p>
            
            <p>
              Платформа предлагает удобный поиск, детальные инструкции, красивые фотографии блюд 
              и возможность сохранять любимые рецепты.
            </p>

            <v-divider class="my-8"></v-divider>

            <h3 class="text-h6 mb-4">Что мы предлагаем:</h3>
            <v-row>
              <v-col cols="12" sm="6">
                <ul class="feature-list">
                  <li> Более 50 проверенных рецептов</li>
                  <li> Поиск по ингредиентам и кухням мира</li>
                  <li> Подробные пошаговые инструкции</li>
                  <li> Учёт времени приготовления</li>
                </ul>
              </v-col>
              <v-col cols="12" sm="6">
                <ul class="feature-list">
                  <li> Красивые фотографии блюд</li>
                  <li> Фильтры по сложности и времени</li>
                  <li> Адаптивный дизайн для любого устройства</li>
                  <li> Регулярное обновление коллекции</li>
                </ul>
              </v-col>
            </v-row>
          </v-card-text>

          <v-card-actions class="justify-center mt-8">
            <v-btn 
              color="primary" 
              to="/"
              size="large"
              prepend-icon="mdi-arrow-left"
            >
              Посмотреть все рецепты
            </v-btn>
          </v-card-actions>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup>
</script>

<style scoped>
.feature-list {
  list-style: none;
  padding: 0;
}

.feature-list li {
  margin-bottom: 8px;
  font-size: 1.05rem;
}
</style>