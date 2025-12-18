<template>
  <section id="contact">
    <div class="container">
      <div class="section-title">
        <h2>Hubungi Kami</h2>
        <p>Siap memulai transformasi digital Anda? Hubungi tim NavDev untuk konsultasi gratis.</p>
      </div>
      <div class="contact-content">
        <div class="contact-info">
          <div class="contact-item">
            <div class="contact-icon">
              <i class="fas fa-map-marker-alt"></i>
            </div>
            <div>
              <h3>Lokasi</h3>
              <p>Jl. Digital Transformation No. 123<br>Jakarta, Indonesia</p>
            </div>
          </div>
          <div class="contact-item">
            <div class="contact-icon">
              <i class="fas fa-phone"></i>
            </div>
            <div>
              <h3>Telepon</h3>
              <p>+62 21 1234 5678</p>
            </div>
          </div>
          <div class="contact-item">
            <div class="contact-icon">
              <i class="fas fa-envelope"></i>
            </div>
            <div>
              <h3>Email</h3>
              <p>info@navdev.id</p>
            </div>
          </div>
          <div class="social-icons">
            <a href="#"><i class="fab fa-facebook-f"></i></a>
            <a href="#"><i class="fab fa-twitter"></i></a>
            <a href="#"><i class="fab fa-instagram"></i></a>
            <a href="#"><i class="fab fa-linkedin-in"></i></a>
          </div>
        </div>
        <div class="contact-form">
          <form @submit.prevent="submitFormHandler">
            <div class="form-group">
              <label for="name">Nama Lengkap</label>
              <input type="text" id="name" class="form-control" v-model="localFormData.name" required @input="updateFormData({ name: $event.target.value })">
            </div>
            <div class="form-group">
              <label for="email">Email</label>
              <input type="email" id="email" class="form-control" v-model="localFormData.email" required @input="updateFormData({ email: $event.target.value })">
            </div>
            <div class="form-group">
              <!-- <label for="service">Layanan yang Diminati</label>
              <select id="service" class="form-control" v-model="localFormData.service" required @change="updateFormData({ service: $event.target.value })">
                <option value="" disabled>Pilih Layanan</option>
                <option v-for="service in services" :value="service.title">{{ service.title }}</option>
              </select> -->
            </div>
            <div class="form-group">
              <label for="message">Pesan</label>
              <textarea id="message" class="form-control" v-model="localFormData.message" required @input="updateFormData({ message: $event.target.value })"></textarea>
            </div>
            <button type="submit" class="cta-button" :disabled="formSubmitting">
              {{ formSubmitting ? 'Mengirim...' : 'Kirim Pesan' }}
            </button>
          </form>
          <p v-if="formSubmitted" class="success-message">Terima kasih! Pesan Anda telah dikirim. Tim kami akan segera menghubungi Anda.</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'Contact',
  props: {
    services: Array,
    formData: Object,
    formSubmitting: Boolean,
    formSubmitted: Boolean
  },
  emits: ['update-form-data', 'submit-form'],
  data() {
    return {
      localFormData: { ...this.formData }
    }
  },
  watch: {
    formData: {
      deep: true,
      handler(newVal) {
        this.localFormData = { ...newVal }
      }
    }
  },
  methods: {
    updateFormData(data) {
      this.$emit('update-form-data', data)
    },
    submitFormHandler() {
      this.$emit('submit-form')
    }
  }
}
</script>

<style scoped>
#contact {
  padding: 100px 0;
}

.contact-content {
  display: flex;
  gap: 50px;
}

.contact-info {
  flex: 1;
}

.contact-form {
  flex: 1;
}

.contact-item {
  display: flex;
  align-items: flex-start;
  margin-bottom: 30px;
}

.contact-icon {
  width: 50px;
  height: 50px;
  background-color: #dbeafe;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-right: 15px;
  color: var(--primary);
  font-size: 1.2rem;
}

.contact-item h3 {
  font-size: 1.3rem;
  margin-bottom: 5px;
  color: var(--secondary);
}

.contact-item p {
  color: var(--gray);
}

.social-icons {
  display: flex;
  margin-top: 20px;
}

.social-icons a {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  background-color: rgba(0, 0, 0, 0.1);
  border-radius: 50%;
  margin-right: 15px;
  color: var(--primary);
  text-decoration: none;
  transition: var(--transition);
}

.social-icons a:hover {
  background-color: var(--primary);
  color: white;
}

.form-group {
  margin-bottom: 20px;
}

.form-group label {
  display: block;
  margin-bottom: 8px;
  font-weight: 500;
  color: var(--secondary);
}

.form-control {
  width: 100%;
  padding: 15px;
  border: 1px solid var(--light-gray);
  border-radius: 8px;
  font-family: 'Poppins', sans-serif;
  font-size: 1rem;
  transition: var(--transition);
  background-color: white;
}

.form-control:focus {
  outline: none;
  border-color: var(--primary);
}

textarea.form-control {
  min-height: 150px;
  resize: vertical;
}

.success-message {
  color: #10b981;
  margin-top: 15px;
  font-weight: 500;
  text-align: center;
}

@media (max-width: 992px) {
  .contact-content {
    flex-direction: column;
  }
  
  .contact-info, .contact-form {
    max-width: 100%;
  }
}
</style>