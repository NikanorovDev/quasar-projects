<script setup>
import { ref, computed } from "vue";

const coursesList = ref([
  {
    id: 1,
    title: "Основы JavaScript",
    category: "Программирование",
    icon: "code",
  },
  {
    id: 2,
    title: "Vue.js для начинающих",
    category: "Программирование",
    icon: "web",
  },
  { id: 3, title: "UI/UX Дизайн", category: "Дизайн", icon: "palette" },
  { id: 4, title: "Figma для дизайнеров", category: "Дизайн", icon: "brush" },
  {
    id: 5,
    title: "Анализ данных с Python",
    category: "Данные",
    icon: "analytics",
  },
  { id: 6, title: "Базы данных SQL", category: "Данные", icon: "storage" },
]);

const coursesCount = computed(() => coursesList.value.length);
</script>

<template>
  <q-page padding>
    <div class="page-container">
      <div class="row items-center q-mb-lg">
        <h1 class="text-h4 q-mr-md">Каталог курсов</h1>
        <q-badge color="primary" :label="coursesCount + ' курсов'" />
      </div>

      <div class="row q-col-gutter-md">
        <div
          v-for="course in coursesList"
          :key="course.id"
          class="col-12 col-sm-6 col-md-4"
        >
          <q-card flat bordered class="full-height">
            <q-card-section class="text-center">
              <q-icon :name="course.icon" size="48px" color="primary" />
              <div class="text-h6 q-mt-md">{{ course.title }}</div>
              <q-badge
                :label="course.category"
                color="secondary"
                class="q-mt-sm"
              />
            </q-card-section>

            <q-separator />

            <q-card-actions align="center">
              <q-btn
                flat
                color="primary"
                label="Подробнее"
                icon="info"
                no-caps
              />
            </q-card-actions>
          </q-card>
        </div>
      </div>
    </div>
  </q-page>
</template>

<style scoped>
.page-container {
  max-width: 1200px;
  margin: 0 auto;
}
</style>
