<script setup>
import { ref } from 'vue'

const menuOpen = ref(false)
</script>

<template>
  

  <!-- CONTENT -->
  <main class="content">
    <h1>Hello World</h1>
    <p>Ini contoh halaman dengan navigasi Vue.js</p>
  </main>
</template>

<style>
/* NAVBAR */
.navbar {
  background-color: #1e293b;
  padding: 12px 20px;
}

.nav-container {
  max-width: 1200px;
  margin: auto;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

/* LOGO */
.logo {
  color: #fff;
  font-size: 20px;
  font-weight: bold;
}

/* MENU */
.nav-menu {
  list-style: none;
  display: flex;
  gap: 20px;
}

.nav-menu li a {
  color: #fff;
  text-decoration: none;
  font-weight: 500;
}

.nav-menu li a:hover {
  text-decoration: underline;
}

/* TOGGLE */
.menu-toggle {
  display: none;
  background: none;
  border: none;
  color: #fff;
  font-size: 22px;
  cursor: pointer;
}

/* RESPONSIVE */
@media (max-width: 768px) {
  .menu-toggle {
    display: block;
  }

  .nav-menu {
    position: absolute;
    top: 60px;
    right: 20px;
    background: #1e293b;
    flex-direction: column;
    padding: 15px;
    display: none;
  }

  .nav-menu.open {
    display: flex;
  }
}

/* CONTENT */
.content {
  padding: 40px;
}
</style>

