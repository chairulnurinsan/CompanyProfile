<template>
  <section class="about" id="about">
    <div class="container">
      <div class="section-title">
        <h2 >Tentang NavDev</h2>
        <p>Kami hadir sebagai pemandu di era digital yang terus berkembang, membantu Anda mencapai tujuan digital dengan solusi yang tepat.</p>
      </div>
      
      <div class="about-content">
        <div class="about-text" ref="aboutText">
          <div class="about-heading">
            <h3>Navigasi Developer untuk Transformasi Digital Anda</h3>
            <div class="heading-line" ref="headingLine"></div>
          </div>
          
          <div class="about-paragraphs">
            <p class="paragraph-animate" ref="para1">
              NavDev didirikan dengan visi untuk menjadi mitra transformasi digital terpercaya bagi berbagai sektor, mulai dari bisnis, pendidikan, organisasi, hingga individu.
            </p>
            
            <p class="paragraph-animate" ref="para2">
              Kami percaya bahwa teknologi harus dapat diakses dan dimanfaatkan oleh semua pihak untuk meningkatkan efisiensi, produktivitas, dan inovasi.
            </p>
            
            <p class="paragraph-animate" ref="para3">
              Tim kami terdiri dari para ahli di bidang pengembangan perangkat lunak, sistem, kecerdasan buatan, dan desain yang siap membantu Anda menavigasi setiap tantangan digital.
            </p>
          </div>
          
          <div class="about-stats">
            <div class="stat-item" v-for="(stat, index) in stats" :key="index" ref="statItems">
              <div class="stat-number" :data-target="stat.value">{{ stat.value }}</div>
              <div class="stat-label">{{ stat.label }}</div>
            </div>
          </div>
          
          <div class="about-cta">
            <a href="#contact" class="cta-button">
              <span>Mulai Perjalanan Digital Anda</span>
              <i class="fas fa-arrow-right"></i>
            </a>
          </div>
        </div>
        
        <div class="about-image" ref="aboutImage">
          <div class="image-container">
            <img src="https://images.unsplash.com/photo-1522071820081-009f0129c71c?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1170&q=80" alt="Tim NavDev">
            <div class="image-overlay"></div>
            <div class="floating-elements">
              <div class="floating-element element-1">
                <i class="fas fa-code"></i>
              </div>
              <div class="floating-element element-2">
                <i class="fas fa-robot"></i>
              </div>
              <div class="floating-element element-3">
                <i class="fas fa-paint-brush"></i>
              </div>
            </div>
          </div>
        </div>
      </div>
      
      <div class="about-values">
        <div class="value-card" v-for="(value, index) in values" :key="index" ref="valueCards">
          <div class="value-icon">
            <i :class="value.icon"></i>
          </div>
          <h4>{{ value.title }}</h4>
          <p>{{ value.description }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'About',
  data() {
    return {
      stats: [
        { value: 5, label: 'Proyek Berhasil' },
        { value: 5, label: 'Klien Puas' },
        { value: 0, label: 'Tahun Pengalaman' },
        { value: 100, label: 'Komitmen (%)' }
      ],
      values: [
        {
          icon: 'fas fa-compass',
          title: 'Navigasi Digital',
          description: 'Kami memandu Anda melalui setiap langkah transformasi digital dengan solusi yang tepat.'
        },
        {
          icon: 'fas fa-lightbulb',
          title: 'Inovasi Berkelanjutan',
          description: 'Terus berinovasi dengan teknologi terbaru untuk memberikan solusi terbaik.'
        },
        {
          icon: 'fas fa-handshake',
          title: 'Kemitraan Jangka Panjang',
          description: 'Membangun hubungan kerjasama yang berkelanjutan dengan setiap klien.'
        }
      ],
      animatedStats: false
    }
  },
  mounted() {
    this.initAnimations();
    window.addEventListener('scroll', this.handleScroll);
  },
  beforeUnmount() {
    window.removeEventListener('scroll', this.handleScroll);
  },
  methods: {
    initAnimations() {
      // Trigger animations when element enters viewport
      const observer = new IntersectionObserver((entries) => {
        entries.forEach(entry => {
          if (entry.isIntersecting) {
            // Animate text content
            if (entry.target === this.$refs.aboutText) {
              this.animateTextContent();
            }
            
            // Animate image
            if (entry.target === this.$refs.aboutImage) {
              this.animateImage();
            }
            
            // Animate value cards
            if (this.$refs.valueCards) {
              this.animateValueCards();
            }
            
            // Animate stats
            if (this.$refs.statItems && !this.animatedStats) {
              this.animateStats();
              this.animatedStats = true;
            }
          }
        });
      }, {
        threshold: 0.2,
        rootMargin: '0px 0px -50px 0px'
      });

      // Observe elements
      if (this.$refs.aboutText) observer.observe(this.$refs.aboutText);
      if (this.$refs.aboutImage) observer.observe(this.$refs.aboutImage);
      if (this.$refs.valueCards && this.$refs.valueCards[0]) {
        observer.observe(this.$refs.valueCards[0]);
      }
    },
    
    animateTextContent() {
      const paragraphs = [
        this.$refs.para1,
        this.$refs.para2,
        this.$refs.para3
      ];
      
      paragraphs.forEach((para, index) => {
        if (para) {
          setTimeout(() => {
            para.classList.add('animate');
          }, index * 300);
        }
      });
      
      if (this.$refs.headingLine) {
        setTimeout(() => {
          this.$refs.headingLine.classList.add('animate');
        }, 100);
      }
    },
    
    animateImage() {
      const imageContainer = this.$refs.aboutImage?.querySelector('.image-container');
      if (imageContainer) {
        imageContainer.classList.add('animate');
      }
      
      // Animate floating elements
      const floatingElements = this.$refs.aboutImage?.querySelectorAll('.floating-element');
      if (floatingElements) {
        floatingElements.forEach((element, index) => {
          setTimeout(() => {
            element.classList.add('animate');
          }, index * 200);
        });
      }
    },
    
    animateValueCards() {
      this.$refs.valueCards.forEach((card, index) => {
        setTimeout(() => {
          card.classList.add('animate');
        }, index * 200);
      });
    },
    
    animateStats() {
      this.$refs.statItems.forEach((statItem, index) => {
        const numberElement = statItem.querySelector('.stat-number');
        const target = parseInt(numberElement.getAttribute('data-target'));
        
        setTimeout(() => {
          this.animateCounter(numberElement, target);
          statItem.classList.add('animate');
        }, index * 300);
      });
    },
    
    animateCounter(element, target) {
      let current = 0;
      const increment = target / 50;
      const timer = setInterval(() => {
        current += increment;
        if (current >= target) {
          element.textContent = target + (target === 100 ? '%' : '+');
          clearInterval(timer);
        } else {
          element.textContent = Math.floor(current) + (target === 100 ? '%' : '+');
        }
      }, 30);
    },
    
    handleScroll() {
      // Parallax effect for about image
      const aboutImage = this.$refs.aboutImage;
      if (aboutImage) {
        const scrollPosition = window.pageYOffset;
        const aboutOffset = aboutImage.offsetTop;
        const windowHeight = window.innerHeight;
        
        if (scrollPosition > aboutOffset - windowHeight * 0.7) {
          aboutImage.style.transform = `translateY(${(scrollPosition - aboutOffset) * 0.1}px)`;
        }
      }
    }
  }
}
</script>

<style scoped>
.about {
  padding: 100px 0;
  background: linear-gradient(135deg, #ffffff 0%, #f8fafc 100%);
  position: relative;
  overflow: hidden;
}

.about::before {
  content: '';
  position: absolute;
  top: -50%;
  right: -20%;
  width: 60%;
  height: 150%;
  background: radial-gradient(circle, rgba(37, 99, 235, 0.05) 0%, transparent 70%);
  z-index: 0;
}

.section-title {
  position: relative;
  z-index: 1;
}

.section-title h2 {
  font-size: 2.8rem;
  background: linear-gradient(135deg, var(--primary), var(--accent));
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  margin-bottom: 20px;
  opacity: 0;
  transform: translateY(30px);
  animation: fadeInUp 0.8s ease 0.3s forwards;
}

.section-title p {
  font-size: 1.2rem;
  color: var(--gray);
  max-width: 700px;
  margin: 0 auto;
  opacity: 0;
  transform: translateY(20px);
  animation: fadeInUp 0.8s ease 0.5s forwards;
}

.about-content {
  display: flex;
  align-items: center;
  gap: 60px;
  margin: 80px 0;
  position: relative;
  z-index: 1;
}

.about-text {
  flex: 1;
}

.about-image {
  flex: 1;
  position: relative;
  transition: transform 0.3s ease-out;
}

.about-heading {
  margin-bottom: 40px;
}

.about-heading h3 {
  font-size: 2.2rem;
  color: var(--secondary);
  margin-bottom: 15px;
  line-height: 1.3;
  opacity: 0;
  transform: translateX(-30px);
  animation: fadeInLeft 0.8s ease 0.7s forwards;
}

.heading-line {
  width: 100px;
  height: 4px;
  background: linear-gradient(90deg, var(--primary), var(--accent));
  border-radius: 2px;
  transform: scaleX(0);
  transform-origin: left;
  transition: transform 1s cubic-bezier(0.65, 0, 0.35, 1);
}

.heading-line.animate {
  transform: scaleX(1);
}

.about-paragraphs p {
  font-size: 1.1rem;
  line-height: 1.8;
  color: var(--gray);
  margin-bottom: 25px;
  opacity: 0;
  transform: translateY(20px);
  transition: all 0.6s ease;
}

.paragraph-animate.animate {
  opacity: 1;
  transform: translateY(0);
}

.about-stats {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
  margin: 50px 0;
}

.stat-item {
  text-align: center;
  padding: 20px;
  background: white;
  border-radius: 12px;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
  transition: all 0.4s ease;
  opacity: 0;
  transform: translateY(30px);
}

.stat-item.animate {
  opacity: 1;
  transform: translateY(0);
}

.stat-item:hover {
  transform: translateY(-10px);
  box-shadow: 0 15px 30px rgba(37, 99, 235, 0.1);
}

.stat-number {
  font-size: 2.5rem;
  font-weight: 700;
  color: var(--primary);
  margin-bottom: 10px;
  background: linear-gradient(135deg, var(--primary), var(--accent));
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.stat-label {
  font-size: 0.9rem;
  color: var(--gray);
  font-weight: 500;
}

.about-cta {
  margin-top: 40px;
}

.cta-button {
  display: inline-flex;
  align-items: center;
  gap: 15px;
  background: linear-gradient(135deg, var(--primary), var(--accent));
  color: white;
  padding: 18px 35px;
  border-radius: 12px;
  text-decoration: none;
  font-weight: 600;
  font-size: 1.1rem;
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  box-shadow: 0 10px 20px rgba(37, 99, 235, 0.2);
  position: relative;
  overflow: hidden;
  z-index: 1;
}

.cta-button::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, var(--primary-dark), var(--primary));
  z-index: -1;
  opacity: 0;
  transition: opacity 0.4s ease;
}

h2 {
text-align: center;
}
.cta-button:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 30px rgba(37, 99, 235, 0.3);
}

.cta-button:hover::before {
  opacity: 1;
}

.cta-button i {
  transition: transform 0.3s ease;
}

.cta-button:hover i {
  transform: translateX(5px);
}

.image-container {
  position: relative;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
  transform: perspective(1000px) rotateY(-10deg) rotateX(5deg);
  transition: all 1s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  opacity: 0;
}

.image-container.animate {
  opacity: 1;
  transform: perspective(1000px) rotateY(0) rotateX(0);
}

.image-container img {
  width: 100%;
  height: auto;
  display: block;
  transition: transform 0.5s ease;
}

.image-container:hover img {
  transform: scale(1.05);
}

.image-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, rgba(37, 99, 235, 0.1), rgba(6, 182, 212, 0.1));
  z-index: 1;
}

.floating-elements {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 2;
}

.floating-element {
  position: absolute;
  width: 60px;
  height: 60px;
  background: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.5rem;
  color: var(--primary);
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
  opacity: 0;
  transform: scale(0.5);
  transition: all 0.6s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

.floating-element.animate {
  opacity: 1;
  transform: scale(1);
}

.element-1 {
  top: 20%;
  left: -30px;
  animation: float-1 6s ease-in-out infinite;
}

.element-2 {
  top: 60%;
  right: -30px;
  animation: float-2 7s ease-in-out infinite 0.5s;
}

.element-3 {
  bottom: 20%;
  left: 40%;
  animation: float-3 5s ease-in-out infinite 1s;
}

.about-values {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 30px;
  margin-top: 80px;
  position: relative;
  z-index: 1;
}

.value-card {
  padding: 40px 30px;
  background: white;
  border-radius: 16px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.05);
  text-align: center;
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  opacity: 0;
  transform: translateY(40px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  position: relative;
  overflow: hidden;
}

.value-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 5px;
  background: linear-gradient(90deg, var(--primary), var(--accent));
  transform: scaleX(0);
  transition: transform 0.4s ease;
}

.value-card.animate {
  opacity: 1;
  transform: translateY(0);
}

.value-card:hover {
  transform: translateY(-15px);
  box-shadow: 0 20px 40px rgba(37, 99, 235, 0.1);
}

.value-card:hover::before {
  transform: scaleX(1);
}

.value-icon {
  width: 80px;
  height: 80px;
  margin: 0 auto 25px;
  background: linear-gradient(135deg, rgba(37, 99, 235, 0.1), rgba(6, 182, 212, 0.1));
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 2rem;
  color: var(--primary);
  transition: all 0.4s ease;
}

.value-card:hover .value-icon {
  background: linear-gradient(135deg, var(--primary), var(--accent));
  color: white;
  transform: rotate(15deg) scale(1.1);
}

.value-card h4 {
  font-size: 1.4rem;
  color: var(--secondary);
  margin-bottom: 15px;
  transition: color 0.3s ease;
}

.value-card:hover h4 {
  color: var(--primary);
}

.value-card p {
  color: var(--gray);
  line-height: 1.6;
}

/* Animations */
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes fadeInLeft {
  from {
    opacity: 0;
    transform: translateX(-30px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes float-1 {
  0%, 100% {
    transform: translateY(0) rotate(0deg);
  }
  50% {
    transform: translateY(-20px) rotate(10deg);
  }
}

@keyframes float-2 {
  0%, 100% {
    transform: translateY(0) rotate(0deg);
  }
  50% {
    transform: translateY(-15px) rotate(-10deg);
  }
}

@keyframes float-3 {
  0%, 100% {
    transform: translateY(0) rotate(0deg);
  }
  50% {
    transform: translateY(-25px) rotate(15deg);
  }
}

/* Responsive */
@media (max-width: 992px) {
  .about-content {
    flex-direction: column;
    gap: 40px;
  }
  
  .about-stats {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .section-title h2 {
    font-size: 2.4rem;
  }
  
  .about-heading h3 {
    font-size: 1.8rem;
  }
}

@media (max-width: 768px) {
  .about {
    padding: 80px 0;
  }
  
  .about-stats {
    grid-template-columns: 1fr;
  }
  
  .about-values {
    grid-template-columns: 1fr;
  }
  
  .value-card {
    padding: 30px 20px;
  }
}

@media (max-width: 480px) {
  .section-title h2 {
    font-size: 2rem;
  }
  
  .about-heading h3 {
    font-size: 1.5rem;
  }
  
  .floating-element {
    width: 50px;
    height: 50px;
    font-size: 1.2rem;
  }
  
  .element-1, .element-2, .element-3 {
    display: none; /* Hide floating elements on very small screens */
  }
}
</style>