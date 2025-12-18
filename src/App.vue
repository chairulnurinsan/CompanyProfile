<script setup>
import { ref, onMounted } from 'vue'
import Nav from './components/Nav.vue'
import Hero from './components/Hero.vue'
import About from './components/About.vue'
import Services from './components/Services.vue'
import Contact from './components/Contact.vue'
import Footer from './components/Footer.vue'

// Reactive state
const mobileMenuActive = ref(false)
const currentYear = new Date().getFullYear()
const formSubmitting = ref(false)
const formSubmitted = ref(false)

// Services data
const services = ref([
  {
    id: 1,
    title: "Pengembangan Website",
    description: "Kami mengembangkan website responsif dan modern dengan teknologi terbaru untuk bisnis dan organisasi Anda.",
    icon: "fas fa-code"
  },
  {
    id: 2,
    title: "Pemeliharaan Sistem",
    description: "Layanan pemeliharaan sistem berkelanjutan untuk memastikan aplikasi dan website Anda selalu berjalan optimal.",
    icon: "fas fa-cogs"
  },
  {
    id: 3,
    title: "Edukasi Teknologi",
    description: "Pelatihan dan workshop teknologi untuk meningkatkan kemampuan digital tim Anda, dari dasar hingga tingkat lanjut.",
    icon: "fas fa-graduation-cap"
  },
  {
    id: 4,
    title: "Kecerdasan Buatan AI",
    description: "Implementasi solusi AI untuk otomatisasi, analitik data, dan peningkatan efisiensi bisnis Anda.",
    icon: "fas fa-robot"
  },
  {
    id: 5,
    title: "Design Grafis",
    description: "Desain UI/UX yang menarik dan fungsional untuk meningkatkan pengalaman pengguna aplikasi dan website Anda.",
    icon: "fas fa-paint-brush"
  }
])

// Form data
const formData = ref({
  name: "",
  email: "",
  service: "",
  message: ""
})

// Methods
const toggleMobileMenu = () => {
  mobileMenuActive.value = !mobileMenuActive.value
}

const updateFormData = (data) => {
  formData.value = { ...formData.value, ...data }
}

const submitForm = () => {
  formSubmitting.value = true
  
  // Simulasi pengiriman form
  setTimeout(() => {
    console.log("Form Data:", formData.value)
    formSubmitting.value = false
    formSubmitted.value = true
    
    // Reset form
    formData.value = {
      name: "",
      email: "",
      service: "",
      message: ""
    }
    
    // Reset pesan sukses setelah 5 detik
    setTimeout(() => {
      formSubmitted.value = false
    }, 5000)
  }, 1500)
}

// Lifecycle hook
onMounted(() => {
  // Smooth scroll untuk navigasi
  document.querySelectorAll('a[href^="#"]').forEach(anchor => {
    anchor.addEventListener('click', function(e) {
      e.preventDefault()
      
      const targetId = this.getAttribute('href')
      if (targetId === '#') return
      
      const targetElement = document.querySelector(targetId)
      if (targetElement) {
        window.scrollTo({
          top: targetElement.offsetTop - 80,
          behavior: 'smooth'
        })
      }
    })
  })
})
</script>

<template>
  <div id="app">
    <Nav :mobileMenuActive="mobileMenuActive" @toggle-mobile-menu="toggleMobileMenu" />
    <Hero />
    <About />
    <Services :services="services" />
    <Contact 
      :services="services"
      :formData="formData"
      :formSubmitting="formSubmitting"
      :formSubmitted="formSubmitted"
      @update-form-data="updateFormData"
      @submit-form="submitForm"
    />
    <Footer :currentYear="currentYear" />
  </div>
</template>

<style scoped>
#app {
  overflow-x: hidden;
}
</style>