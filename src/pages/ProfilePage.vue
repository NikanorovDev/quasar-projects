<script setup>
import { ref } from "vue";

const isSubscribed = ref(false);

function toggleSubscription() {
  isSubscribed.value = !isSubscribed.value;
}
</script>

<template>
  <q-page padding>
    <div class="page-container">
      <h1 class="text-h4 q-mb-lg">Профиль пользователя</h1>

      <q-card flat bordered>
        <q-card-section class="text-center">
          <q-avatar
            size="100px"
            color="primary"
            text-color="white"
            class="q-mb-md"
          >
            <span class="text-h4">АИ</span>
          </q-avatar>
          <div class="text-h5 q-mt-md">Александр Иванов</div>
          <div class="text-subtitle1 text-grey-7">Frontend-разработчик</div>
        </q-card-section>

        <q-separator />

        <q-card-section>
          <div class="text-subtitle2 q-mb-sm">Навыки:</div>
          <div class="row q-gutter-sm">
            <q-icon name="code" size="32px" color="primary" />
            <q-icon name="palette" size="32px" color="secondary" />
            <q-icon name="bug_report" size="32px" color="accent" />
          </div>
        </q-card-section>

        <q-separator />

        <q-card-actions align="right" class="q-pa-md">
          <q-btn
            :color="isSubscribed ? 'positive' : 'primary'"
            :icon="isSubscribed ? 'check' : 'person_add'"
            :label="isSubscribed ? 'Вы подписаны' : 'Подписаться'"
            no-caps
            @click="toggleSubscription"
          />
          <q-btn flat color="primary" icon="chat" label="Написать" no-caps />
        </q-card-actions>
      </q-card>
    </div>
  </q-page>
</template>

<style scoped>
.page-container {
  max-width: 500px;
  margin: 0 auto;
}
</style>
