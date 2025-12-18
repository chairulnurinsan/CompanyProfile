<template>
  <section class="services" id="services">
    <div class="container">
      <div class="section-title">
        <h2>Layanan Kami</h2>
        <p>NavDev menawarkan solusi komprehensif untuk semua kebutuhan transformasi digital Anda.</p>
      </div>
      
      <div class="services-grid">
        <div 
          class="service-card" 
          v-for="(service, index) in services" 
          :key="service.id"
          :class="`service-${index + 1}`"
          ref="serviceCards"
        >
          <div class="service-icon-container">
            <div class="service-icon">
              <i :class="service.icon"></i>
            </div>
            <div class="icon-ornament"></div>
          </div>
          
          <div class="service-content">
            <h3>{{ service.title }}</h3>
            <div class="service-divider"></div>
            <p>{{ service.description }}</p>
          </div>
          
          <div class="service-number">0{{ index + 1 }}</div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'Services',
  props: {
    services: Array
  },
  data() {
    return {
      animatedCards: false,
      observer: null
    }
  },
  mounted() {
    this.initScrollAnimations();
  },
  beforeUnmount() {
    if (this.observer) {
      this.observer.disconnect();
    }
  },
  methods: {
    initScrollAnimations() {
      this.observer = new IntersectionObserver((entries) => {
        entries.forEach(entry => {
          if (entry.isIntersecting && !this.animatedCards) {
            this.animateServiceCards();
            this.animatedCards = true;
          }
        });
      }, {
        threshold: 0.1,
        rootMargin: '0px 0px -50px 0px'
      });

      const servicesGrid = document.querySelector('.services-grid');
      if (servicesGrid) {
        this.observer.observe(servicesGrid);
      }
    },
    
    animateServiceCards() {
      this.$nextTick(() => {
        const cards = this.$refs.serviceCards || [];
        cards.forEach((card, index) => {
          setTimeout(() => {
            card.classList.add('animate');
            
            // Animate icon
            const icon = card.querySelector('.service-icon');
            if (icon) {
              setTimeout(() => {
                icon.classList.add('animate');
              }, 300);
            }
            
            // Animate divider
            const divider = card.querySelector('.service-divider');
            if (divider) {
              setTimeout(() => {
                divider.classList.add('animate');
              }, 500);
            }
            
          }, index * 200);
        });
      });
    }
  }
}
</script>

<style scoped>
.services {
  padding: 120px 0;
  background: linear-gradient(135deg, #ffffff 0%, #fafcff 100%);
  position: relative;
  overflow: hidden;
}

.services::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: 
    radial-gradient(circle at 10% 20%, rgba(37, 99, 235, 0.03) 0%, transparent 40%),
    radial-gradient(circle at 90% 80%, rgba(6, 182, 212, 0.03) 0%, transparent 40%);
  pointer-events: none;
}

.section-title {
  text-align: center;
  margin-bottom: 80px;
  opacity: 0;
  transform: translateY(30px);
  animation: fadeInUp 0.8s ease 0.3s forwards;
}

.section-title h2 {
  font-size: 2.8rem;
  color: #1e293b;
  margin-bottom: 20px;
  font-weight: 700;
  letter-spacing: -0.5px;
  position: relative;
  display: inline-block;
}

.section-title h2::after {
  content: '';
  position: absolute;
  bottom: -10px;
  left: 50%;
  transform: translateX(-50%);
  width: 60px;
  height: 3px;
  background: linear-gradient(90deg, #2563eb, #06b6d4);
  border-radius: 2px;
  opacity: 0;
  animation: lineExpand 0.8s ease 0.8s forwards;
}

.section-title p {
  font-size: 1.2rem;
  color: #64748b;
  max-width: 700px;
  margin: 0 auto;
  line-height: 1.6;
  opacity: 0;
  transform: translateY(20px);
  animation: fadeInUp 0.8s ease 0.5s forwards;
}

.services-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 40px;
  position: relative;
  z-index: 1;
}

.service-card {
  background: white;
  border-radius: 16px;
  padding: 50px 40px;
  position: relative;
  overflow: hidden;
  opacity: 0;
  transform: translateY(40px) scale(0.95);
  transition: all 0.6s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  border: 1px solid rgba(226, 232, 240, 0.8);
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.04);
}

.service-card.animate {
  opacity: 1;
  transform: translateY(0) scale(1);
}

.service-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, rgba(37, 99, 235, 0.02) 0%, rgba(6, 182, 212, 0.02) 100%);
  z-index: 0;
}

.service-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 12px 30px rgba(37, 99, 235, 0.08);
  border-color: rgba(37, 99, 235, 0.2);
}

.service-icon-container {
  position: relative;
  width: 80px;
  height: 80px;
  margin-bottom: 35px;
}

.service-icon {
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, #2563eb, #1d4ed8);
  border-radius: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-size: 2.2rem;
  position: relative;
  z-index: 2;
  transform: scale(0) rotate(-180deg);
  transition: all 0.6s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

.service-icon.animate {
  transform: scale(1) rotate(0deg);
}

.service-card:hover .service-icon {
  transform: scale(1.05) rotate(5deg);
  box-shadow: 0 10px 25px rgba(37, 99, 235, 0.2);
}

.icon-ornament {
  position: absolute;
  top: -10px;
  left: -10px;
  width: 100px;
  height: 100px;
  background: linear-gradient(135deg, rgba(37, 99, 235, 0.1), rgba(6, 182, 212, 0.1));
  border-radius: 25px;
  z-index: 1;
  transform: rotate(45deg) scale(0);
  transition: all 0.6s cubic-bezier(0.175, 0.885, 0.32, 1.275) 0.1s;
}

.service-card:hover .icon-ornament {
  transform: rotate(0deg) scale(1);
}

.service-content {
  position: relative;
  z-index: 2;
}

.service-content h3 {
  font-size: 1.6rem;
  color: #1e293b;
  margin-bottom: 20px;
  font-weight: 600;
  line-height: 1.3;
  transition: color 0.3s ease;
}

.service-card:hover .service-content h3 {
  color: #2563eb;
}

.service-divider {
  width: 50px;
  height: 2px;
  background: linear-gradient(90deg, #2563eb, #06b6d4);
  margin: 0 0 25px 0;
  transform: scaleX(0);
  transform-origin: left;
  transition: transform 0.8s cubic-bezier(0.65, 0, 0.35, 1);
}

.service-divider.animate {
  transform: scaleX(1);
}

.service-content p {
  color: #64748b;
  line-height: 1.7;
  font-size: 1.05rem;
  transition: color 0.3s ease;
}

.service-card:hover .service-content p {
  color: #475569;
}

.service-number {
  position: absolute;
  bottom: 25px;
  right: 30px;
  font-size: 4.5rem;
  font-weight: 800;
  color: rgba(226, 232, 240, 0.7);
  line-height: 1;
  z-index: 0;
  transition: all 0.4s ease;
  user-select: none;
}

.service-card:hover .service-number {
  color: rgba(37, 99, 235, 0.15);
  transform: translateY(-5px);
}

/* Individual card color variations */
.service-1 .service-icon {
  background: linear-gradient(135deg, #2563eb, #1d4ed8);
}

.service-2 .service-icon {
  background: linear-gradient(135deg, #06b6d4, #0891b2);
}

.service-3 .service-icon {
  background: linear-gradient(135deg, #8b5cf6, #7c3aed);
}

.service-4 .service-icon {
  background: linear-gradient(135deg, #10b981, #059669);
}

.service-5 .service-icon {
  background: linear-gradient(135deg, #f59e0b, #d97706);
}

.service-1 .service-divider {
  background: linear-gradient(90deg, #2563eb, #1d4ed8);
}

.service-2 .service-divider {
  background: linear-gradient(90deg, #06b6d4, #0891b2);
}

.service-3 .service-divider {
  background: linear-gradient(90deg, #8b5cf6, #7c3aed);
}

.service-4 .service-divider {
  background: linear-gradient(90deg, #10b981, #059669);
}

.service-5 .service-divider {
  background: linear-gradient(90deg, #f59e0b, #d97706);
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

@keyframes lineExpand {
  from {
    width: 0;
    opacity: 0;
  }
  to {
    width: 60px;
    opacity: 1;
  }
}

/* Responsive */
@media (max-width: 1200px) {
  .services-grid {
    grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  }
}

@media (max-width: 992px) {
  .services {
    padding: 100px 0;
  }
  
  .section-title h2 {
    font-size: 2.4rem;
  }
  
  .services-grid {
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 30px;
  }
  
  .service-card {
    padding: 40px 30px;
  }
}

@media (max-width: 768px) {
  .services-grid {
    grid-template-columns: 1fr;
    max-width: 500px;
    margin: 0 auto;
  }
  
  .service-icon-container {
    width: 70px;
    height: 70px;
    margin-bottom: 30px;
  }
  
  .service-icon {
    font-size: 2rem;
    border-radius: 18px;
  }
  
  .service-content h3 {
    font-size: 1.5rem;
  }
  
  .service-number {
    font-size: 4rem;
  }
}

@media (max-width: 480px) {
  .services {
    padding: 80px 0;
  }
  
  .section-title h2 {
    font-size: 2rem;
  }
  
  .section-title p {
    font-size: 1.1rem;
  }
  
  .service-card {
    padding: 35px 25px;
  }
  
  .service-icon-container {
    width: 65px;
    height: 65px;
  }
  
  .service-content h3 {
    font-size: 1.4rem;
  }
  
  .service-content p {
    font-size: 1rem;
  }
  
  .service-number {
    font-size: 3.5rem;
  }
}
</style>