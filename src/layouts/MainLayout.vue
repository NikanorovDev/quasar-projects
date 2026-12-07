<script setup>
import { ref } from "vue";

const leftDrawerOpen = ref(false);

function toggleLeftDrawer() {
  leftDrawerOpen.value = !leftDrawerOpen.value;
}

const menuItems = [
  { title: "Главная", icon: "home", to: "/" },
  { title: "Контакты", icon: "contact_mail", to: "/contacts" },
  { title: "Профиль", icon: "person", to: "/profile" },
  { title: "Регистрация", icon: "how_to_reg", to: "/register" },
  { title: "Курсы", icon: "school", to: "/courses" },
];
</script>

<template>
  <q-layout view="hHh lpR fFf">
    <q-header elevated class="bg-primary text-white">
      <q-toolbar>
        <q-btn
          flat
          dense
          round
          icon="menu"
          aria-label="Меню"
          @click="toggleLeftDrawer"
        />
        <q-toolbar-title>Quasar Упражнения</q-toolbar-title>
      </q-toolbar>
    </q-header>

    <q-drawer v-model="leftDrawerOpen" show-if-above bordered>
      <q-list>
        <q-item-label header>Навигация</q-item-label>
        <q-item
          v-for="item in menuItems"
          :key="item.to"
          :to="item.to"
          exact
          clickable
        >
          <q-item-section avatar>
            <q-icon :name="item.icon" />
          </q-item-section>
          <q-item-section>
            <q-item-label>{{ item.title }}</q-item-label>
          </q-item-section>
        </q-item>
      </q-list>
    </q-drawer>

    <q-page-container>
      <router-view />
    </q-page-container>
  </q-layout>
</template>
