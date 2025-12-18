<template>
  <section class="hero" id="home">
    <div class="container">
      <div class="hero-content">
        <div class="hero-text">
          <h1>Transformasi Digital dengan <span>NavDev</span></h1>
          <p>NavDev adalah mitra terpercaya dalam transformasi digital, spesialis dalam pengembangan website, pemeliharaan sistem, edukasi teknologi, kecerdasan buatan (AI), dan desain kreatif.</p>
          <p>Nama "NavDev" terinspirasi dari "Navigasi Developer", yang mencerminkan komitmen kami sebagai pemandu bagi bisnis, sekolah, organisasi, dan individu dalam menavigasi era digital yang dinamis.</p>
          <a href="#contact" class="cta-button">Hubungi Kami</a>
        </div>
        <div class="hero-image">
          <img src="https://images.unsplash.com/photo-1552664730-d307ca884978?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1170&q=80" alt="Transformasi Digital">
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'Hero'
}
</script>

<style scoped>
.hero {
  padding: 160px 0 100px;
  background: linear-gradient(135deg, #f0f9ff 0%, #e0f2fe 100%);
  overflow: hidden;
}

.hero-content {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.hero-text {
  flex: 1;
  max-width: 600px;
}

.hero-image {
  flex: 1;
  display: flex;
  justify-content: flex-end;
}

.hero-image img {
  max-width: 100%;
  border-radius: 10px;
  box-shadow: var(--shadow);
}

.hero h1 {
  font-size: 3.2rem;
  line-height: 1.2;
  margin-bottom: 20px;
}

.hero h1 span {
  color: var(--primary);
}

.hero p {
  font-size: 1.1rem;
  color: var(--gray);
  margin-bottom: 30px;
  max-width: 90%;
}

@media (max-width: 992px) {
  .hero-content {
    flex-direction: column;
  }

  .hero-text {
    max-width: 100%;
  }

  .hero {
    padding: 140px 0 80px;
  }
}
</style>