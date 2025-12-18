<template>
  <footer>
    <div class="container">
      <div class="footer-content">
        <div class="footer-about">
          <a href="#" class="footer-logo">Nav<span>Dev</span></a>
          <p>NavDev adalah mitra terpercaya dalam transformasi digital, spesialis dalam pengembangan website, pemeliharaan sistem, edukasi teknologi, kecerdasan buatan (AI), dan desain kreatif.</p>
        </div>
        <div class="footer-links">
          <h3>Tautan Cepat</h3>
          <ul>
            <li><a href="#home">Beranda</a></li>
            <li><a href="#about">Tentang Kami</a></li>
            <li><a href="#services">Layanan</a></li>
            <li><a href="#contact">Kontak</a></li>
          </ul>
        </div>
        <div class="footer-contact">
          <h3>Kontak</h3>
          <p><i class="fas fa-map-marker-alt"></i> Jl. Digital Transformation No. 123, Jakarta</p>
          <p><i class="fas fa-phone"></i> +62 21 1234 5678</p>
          <p><i class="fas fa-envelope"></i> info@navdev.id</p>
        </div>
      </div>
      <div class="copyright">
        <p>&copy; {{ currentYear }} NavDev. Hak Cipta Dilindungi.</p>
      </div>
    </div>
  </footer>
</template>

<script>
export default {
  name: 'Footer',
  props: {
    currentYear: Number
  }
}
</script>

<style scoped>
footer {
  background-color: var(--secondary);
  color: white;
  padding: 70px 0 30px;
}

.footer-content {
  display: flex;
  justify-content: space-between;
  margin-bottom: 50px;
}

.footer-logo {
  font-size: 1.8rem;
  font-weight: 700;
  color: white;
  margin-bottom: 20px;
  display: block;
  text-decoration: none;
}

.footer-logo span {
  color: var(--accent);
}

.footer-about {
  max-width: 350px;
}

.footer-about p {
  color: #cbd5e1;
  line-height: 1.6;
}

.footer-links h3, .footer-contact h3 {
  font-size: 1.3rem;
  margin-bottom: 20px;
  color: white;
}

.footer-links ul {
  list-style: none;
}

.footer-links li {
  margin-bottom: 10px;
}

.footer-links a {
  color: #cbd5e1;
  text-decoration: none;
  transition: var(--transition);
}

.footer-links a:hover {
  color: white;
}

.footer-contact p {
  color: #cbd5e1;
  margin-bottom: 10px;
  display: flex;
  align-items: center;
}

.footer-contact i {
  margin-right: 10px;
  color: var(--accent);
  width: 20px;
}

.copyright {
  text-align: center;
  padding-top: 30px;
  border-top: 1px solid #334155;
  color: #cbd5e1;
  font-size: 0.9rem;
}

@media (max-width: 768px) {
  .footer-content {
    flex-direction: column;
    gap: 40px;
  }
}
</style>