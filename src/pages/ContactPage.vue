<template>
  <q-page padding>
    <div class="page-container">
      <h1 class="text-h4 q-mb-lg">Контакты</h1>

      <q-list bordered separator class="rounded-borders">
        <q-item>
          <q-item-section avatar>
            <q-icon name="email" color="primary" size="md" />
          </q-item-section>
          <q-item-section>
            <q-item-label>Электронная почта</q-item-label>
            <q-item-label caption>student@misis.ru</q-item-label>
          </q-item-section>
        </q-item>

        <q-item>
          <q-item-section avatar>
            <q-icon name="phone" color="primary" size="md" />
          </q-item-section>
          <q-item-section>
            <q-item-label>Телефон деканата</q-item-label>
            <q-item-label caption>+7 (495) 123-45-67</q-item-label>
          </q-item-section>
        </q-item>
      </q-list>
    </div>
  </q-page>
</template>

<style scoped>
.page-container {
  max-width: 600px;
  margin: 0 auto;
}
</style>
