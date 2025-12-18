<script setup>
import { ref } from 'vue'

const mobileMenuActive = ref(false)

const toggleMobileMenu = () => {
  mobileMenuActive.value = !mobileMenuActive.value
}

const closeMobileMenu = () => {
  mobileMenuActive.value = false
}
</script>

<template>
  <header>
    <div class="container">
      <nav>
        <div class="logo">Nav<span>Dev</span></div>
        <ul class="nav-links" :class="{active: mobileMenuActive}">
          <li><a href="#home" @click="closeMobileMenu">Beranda</a></li>
          <li><a href="#about" @click="closeMobileMenu">Tentang Kami</a></li>
          <li><a href="#services" @click="closeMobileMenu">Layanan</a></li>
          <li><a href="#contact" @click="closeMobileMenu">Kontak</a></li>
        </ul>
        <button class="mobile-menu-btn" @click="toggleMobileMenu">
          <i class="fas" :class="mobileMenuActive ? 'fa-times' : 'fa-bars'"></i>
        </button>
      </nav>
    </div>
  </header>
</template>

<script>
export default {
  name: 'Header',
  props: {
    mobileMenuActive: Boolean
  },
  emits: ['toggle-mobile-menu'],
  methods: {
    toggleMobileMenu() {
      this.$emit('toggle-mobile-menu')
    },
    closeMobileMenu() {
      if (this.mobileMenuActive) {
        this.$emit('toggle-mobile-menu')
      }
    }
  }
}
</script>

<style scoped>
header {
  background-color: white;
  box-shadow: var(--shadow);
  position: fixed;
  width: 100%;
  top: 0;
  z-index: 1000;
}

nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 0;
}

.logo {
  display: flex;
  align-items: center;
  font-weight: 700;
  font-size: 1.8rem;
  color: var(--primary);
}

.logo span {
  color: var(--accent);
}

.nav-links {
  display: flex;
  list-style: none;
}

.nav-links li {
  margin-left: 30px;
}

.nav-links a {
  text-decoration: none;
  color: var(--secondary);
  font-weight: 500;
  transition: var(--transition);
}

.nav-links a:hover {
  color: var(--primary);
}

.mobile-menu-btn {
  display: none;
  background: none;
  border: none;
  font-size: 1.5rem;
  color: var(--primary);
  cursor: pointer;
}

@media (max-width: 768px) {
  .nav-links {
    display: none;
    position: absolute;
    top: 100%;
    left: 0;
    width: 100%;
    background-color: white;
    flex-direction: column;
    padding: 20px;
    box-shadow: var(--shadow);
  }

  .nav-links.active {
    display: flex;
  }

  .nav-links li {
    margin: 10px 0;
  }

  .mobile-menu-btn {
    display: block;
  }
}
</style>