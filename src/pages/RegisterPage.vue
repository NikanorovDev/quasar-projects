<script setup>
import { ref, nextTick } from "vue";

const formRef = ref(null);
const userName = ref("");
const userEmail = ref("");
const userAge = ref(null);
const agreedToTerms = ref(false);
const showSuccessBanner = ref(false);

const nameRules = [
  (val) => (val && val.trim().length >= 2) || "Минимум 2 символа",
];
const emailRules = [
  (val) =>
    (val && val.includes("@") && val.includes(".")) || "Некорректный email",
];
const ageRules = [
  (val) => (val !== null && val >= 18 && val <= 100) || "Возраст от 18 до 100",
];

function onReset() {
  userName.value = "";
  userEmail.value = "";
  userAge.value = null;
  agreedToTerms.value = false;
  showSuccessBanner.value = false;

  nextTick(() => formRef.value?.resetValidation());
}

function onSubmit() {
  showSuccessBanner.value = true;
}
</script>

<template>
  <q-page padding>
    <div class="page-container">
      <h1 class="text-h4 q-mb-lg">Регистрация</h1>

      <q-banner
        v-if="showSuccessBanner"
        rounded
        class="bg-positive text-white q-mb-md"
      >
        <template v-slot:avatar>
          <q-icon name="check_circle" />
        </template>
        <div class="text-subtitle1">Регистрация успешна!</div>
        <div class="q-mt-sm">
          <div><strong>Имя:</strong> {{ userName }}</div>
          <div><strong>Email:</strong> {{ userEmail }}</div>
          <div><strong>Возраст:</strong> {{ userAge }}</div>
        </div>
      </q-banner>

      <q-card flat bordered>
        <q-card-section>
          <q-form
            ref="formRef"
            @submit="onSubmit"
            @reset="onReset"
            class="q-gutter-md"
          >
            <q-input
              v-model="userName"
              label="Имя"
              outlined
              lazy-rules
              :rules="nameRules"
            />
            <q-input
              v-model="userEmail"
              label="Email"
              type="email"
              outlined
              lazy-rules
              :rules="emailRules"
            />
            <q-input
              v-model.number="userAge"
              label="Возраст"
              type="number"
              outlined
              lazy-rules
              :rules="ageRules"
            />

            <q-toggle
              v-model="agreedToTerms"
              label="Согласен с условиями использования"
              color="primary"
            />

            <div class="row q-gutter-sm">
              <q-btn
                type="submit"
                color="primary"
                label="Отправить"
                :disable="!agreedToTerms"
                no-caps
              />
              <q-btn
                type="reset"
                flat
                label="Очистить"
                color="grey-7"
                no-caps
              />
            </div>
          </q-form>
        </q-card-section>
      </q-card>
    </div>
  </q-page>
</template>

<style scoped>
.page-container {
  max-width: 600px;
  margin: 0 auto;
}
</style>
