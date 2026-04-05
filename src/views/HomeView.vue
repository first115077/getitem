<template>
  <div class="home-wrapper">
    <div class="glass-bg">
      <div class="shape s1"></div>
      <div class="shape s2"></div>
    </div>

    <div class="container min-vh-100 d-flex flex-column justify-content-center align-items-center position-relative">
      
      <div class="hero-section text-center mb-5 animate-slide-up">
        <div class="badge-new mb-3">v2.0 Update Available</div>
        <h1 class="display-3 fw-bold main-title">
          Inventory <span class="text-purple">Management</span>
        </h1>
        <p class="lead text-muted sub-header">
          ระบบจัดการเบิกอุปกรณ์อัจฉริยะ เชื่อมต่อ Google Sheets ผ่าน n8n <br>
          ใช้งานง่าย รวดเร็ว และสวยงาม
        </p>
        
        <div class="d-flex gap-3 justify-content-center mt-4">
          <button @click="$router.push('/shop')" class="btn-primary-custom">
            🛒 เข้าสู่ร้านค้า (Shop)
          </button>
          <button @click="$router.push('/about')" class="btn-secondary-custom">
            📊 ดูประวัติการเบิก (Data)
          </button>
        </div>
      </div>

      <div class="creator-card animate-slide-up-delay">
        <div class="d-flex align-items-center gap-3">
          <div class="creator-avatar">
            <span class="avatar-text">XD</span>
          </div>
          <div class="creator-info">
            <span class="label">Developed by</span>
            <h5 class="m-0 name">FIRST XD</h5>
            <div class="social-tags">
              <span class="tag">SPU Student</span>
              <span class="tag">Full-Stack Dev</span>
            </div>
          </div>
        </div>
      </div>

      <footer class="mt-5 text-muted small animate-fade-in">
        © 2024 Inventory System Project. Built with Vue.js & n8n.
      </footer>
    </div>
  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Sarabun:wght@300;400;600;700&display=swap');

.home-wrapper {
  font-family: 'Sarabun', sans-serif;
  background: #fdfdfd;
  overflow: hidden;
  position: relative;
}

/* Glass Background Shapes */
.glass-bg {
  position: absolute; width: 100%; height: 100%; z-index: 0;
}
.shape { position: absolute; border-radius: 50%; filter: blur(100px); opacity: 0.15; }
.s1 { width: 500px; height: 500px; background: #4834d4; top: -100px; left: -100px; }
.s2 { width: 400px; height: 400px; background: #be2edd; bottom: -100px; right: -50px; }

/* Hero Styles */
.main-title { color: #2d3436; letter-spacing: -2px; }
.text-purple {
  background: linear-gradient(135deg, #4834d4, #be2edd);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}
.badge-new {
  display: inline-block; background: #ebfbee; color: #27ae60;
  padding: 5px 15px; border-radius: 50px; font-weight: 700; font-size: 0.8rem;
}

/* Buttons */
.btn-primary-custom {
  background: #4834d4; color: white; border: none; padding: 15px 35px;
  border-radius: 18px; font-weight: 700; font-size: 1.1rem;
  box-shadow: 0 10px 20px rgba(72, 52, 212, 0.2); transition: 0.3s;
}
.btn-primary-custom:hover { transform: translateY(-5px); box-shadow: 0 15px 30px rgba(72, 52, 212, 0.3); }

.btn-secondary-custom {
  background: white; color: #2d3436; border: 2px solid #f1f2f6; padding: 15px 35px;
  border-radius: 18px; font-weight: 700; font-size: 1.1rem; transition: 0.3s;
}
.btn-secondary-custom:hover { background: #f8f9fa; border-color: #4834d4; }

/* Creator Card */
.creator-card {
  margin-top: 80px;
  background: rgba(255, 255, 255, 0.8);
  backdrop-filter: blur(10px);
  padding: 20px 30px;
  border-radius: 25px;
  border: 1px solid rgba(0,0,0,0.05);
  box-shadow: 0 15px 35px rgba(0,0,0,0.05);
}
.creator-avatar {
  width: 60px; height: 60px;
  background: linear-gradient(135deg, #4834d4, #be2edd);
  border-radius: 18px; display: flex; align-items: center; justify-content: center;
  box-shadow: 0 8px 15px rgba(72, 52, 212, 0.2);
}
.avatar-text { color: white; font-weight: 800; font-size: 1.2rem; }
.creator-info .label { font-size: 0.75rem; color: #b2bec3; font-weight: 600; text-transform: uppercase; }
.creator-info .name { font-weight: 800; color: #2d3436; }
.social-tags { display: flex; gap: 8px; margin-top: 5px; }
.tag { font-size: 0.65rem; background: #f1f2f6; color: #636e72; padding: 2px 8px; border-radius: 5px; font-weight: 700; }

/* Animations */
.animate-slide-up { animation: slideUp 0.8s ease-out; }
.animate-slide-up-delay { animation: slideUp 0.8s ease-out 0.3s backwards; }
.animate-fade-in { animation: fadeIn 1s ease-out 0.6s backwards; }

@keyframes slideUp {
  from { opacity: 0; transform: translateY(40px); }
  to { opacity: 1; transform: translateY(0); }
}
@keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
</style>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Sarabun:wght@300;400;600;800&display=swap');

.home-wrapper {
  font-family: 'Sarabun', sans-serif;
  background-color: #f8faff;
  min-height: 100vh;
  overflow-x: hidden;
}

/* Navigation */
.logo-brand {
  font-weight: 800;
  font-size: 1.5rem;
  color: #4834d4;
}
.nav-item {
  text-decoration: none;
  color: #636e72;
  margin-left: 20px;
  font-weight: 600;
  transition: 0.3s;
}
.nav-item:hover { color: #4834d4; }

/* Hero Section */
.hero-section {
  padding: 80px 0;
  background: radial-gradient(circle at top right, rgba(72, 52, 212, 0.05), transparent);
}
.badge-new {
  display: inline-block;
  background: #ebfbee;
  color: #27ae60;
  padding: 5px 15px;
  border-radius: 50px;
  font-weight: 700;
  font-size: 0.8rem;
  margin-bottom: 20px;
}
.hero-title {
  font-size: 3.5rem;
  font-weight: 800;
  color: #2d3436;
  line-height: 1.2;
}
.text-gradient {
  background: linear-gradient(135deg, #4834d4 0%, #be2edd 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}
.hero-subtitle {
  font-size: 1.2rem;
  color: #636e72;
  max-width: 700px;
  margin: 25px auto;
}

/* Buttons */
.btn-primary-custom {
  background: #4834d4;
  color: white;
  border: none;
  padding: 15px 35px;
  border-radius: 12px;
  font-weight: 700;
  box-shadow: 0 10px 20px rgba(72, 52, 212, 0.2);
  transition: 0.3s;
}
.btn-secondary-custom {
  background: white;
  color: #4834d4;
  border: 2px solid #4834d4;
  padding: 15px 35px;
  border-radius: 12px;
  font-weight: 700;
  transition: 0.3s;
}
.btn-primary-custom:hover { transform: translateY(-3px); box-shadow: 0 15px 25px rgba(72, 52, 212, 0.3); }

/* Visual */
.floating-img {
  width: 300px;
  animation: float 4s ease-in-out infinite;
}
@keyframes float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-20px); }
}

/* Features */
.feature-card {
  background: white;
  padding: 40px;
  border-radius: 24px;
  text-align: center;
  transition: 0.3s;
  border: 1px solid #f1f2f6;
}
.feature-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 20px 40px rgba(0,0,0,0.05);
}
.feature-icon {
  font-size: 3rem;
  margin-bottom: 20px;
}

/* Animations */
.animate-fade-in { animation: fadeIn 1s ease-out; }
.animate-slide-up { animation: slideUp 1s ease-out; }
@keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
@keyframes slideUp { from { opacity: 0; transform: translateY(50px); } to { opacity: 1; transform: translateY(0); } }

@media (max-width: 768px) {
  .hero-title { font-size: 2.5rem; }
}
</style>