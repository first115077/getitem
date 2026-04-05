<template>
  <div class="shop-wrapper">
    <div class="bg-blur-accent"></div>

    <div class="container py-5">
      <div class="d-flex justify-content-between align-items-center mb-5 animate-fade-in nav-bar">
        <button @click="$router.push('/')" class="btn-back">
          <span class="me-2">←</span> หน้าหลัก
        </button>
        <div class="cart-trigger" @click="showCart = true">
          <div class="cart-icon-wrapper">
            <span class="cart-emoji">🛒</span>
            <span v-if="cartTotalItems > 0" class="cart-badge">{{ cartTotalItems }}</span>
          </div>
          <span class="cart-text">ตะกร้าของฉัน</span>
        </div>
      </div>

      <div class="text-center mb-5 animate-slide-up">
        <h1 class="shop-title">คลังอุปกรณ์ <span class="text-gradient">Premium</span></h1>
        <p class="shop-subtitle">จัดการการเบิกอุปกรณ์ง่ายๆ โดย FIRST XD</p>
      </div>

      <div class="categories mb-5 d-flex justify-content-center gap-2 animate-slide-up">
        <button v-for="cat in ['ทั้งหมด', 'อุปกรณ์ IT', 'เครื่องเขียน', 'เฟอร์นิเจอร์']" 
                :key="cat" 
                :class="['cat-btn', { active: activeCat === cat }]"
                @click="activeCat = cat">
          {{ cat }}
        </button>
      </div>

      <div class="row g-4 animate-slide-up-delay">
        <div v-for="product in filteredProducts" :key="product.id" class="col-md-4 col-lg-3">
          <div class="product-card">
            <div class="product-img-box">
              <img :src="product.image" :alt="product.name" class="product-img" @error="handleImgError">
              <div class="product-badge" v-if="product.isNew">New</div>
            </div>
            <div class="product-info">
              <span class="product-category">{{ product.category }}</span>
              <h5 class="product-name">{{ product.name }}</h5>
              <div class="d-flex justify-content-between align-items-center mt-3">
                <span :class="['stock-info', { 'out-of-stock': product.stock === 0 }]">
                  คงเหลือ: {{ product.stock }}
                </span>
                <button @click="addToCart(product)" class="btn-add" :disabled="product.stock === 0">
                  {{ product.stock === 0 ? 'หมด' : '+ เพิ่ม' }}
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <Transition name="slide">
      <div v-if="showCart" class="cart-overlay" @click.self="showCart = false">
        <div class="cart-drawer">
          <div class="cart-header">
            <h4><span class="me-2">🛒</span>รายการเบิกของคุณ</h4>
            <button @click="showCart = false" class="btn-close-drawer">✕</button>
          </div>

          <div class="cart-body">
            <div v-if="cartItems.length === 0" class="empty-cart text-center py-5">
              <div class="empty-icon">📦</div>
              <p>ยังไม่มีของในตะกร้า</p>
            </div>
            <div v-for="item in cartItems" :key="item.id" class="cart-item">
              <img :src="item.image" class="cart-item-img" @error="handleImgError">
              <div class="cart-item-info">
                <h6 class="mb-1">{{ item.name }}</h6>
                <div class="qty-control">
                  <button @click="decreaseQty(item)" class="btn-qty">-</button>
                  <span class="qty-num">{{ item.quantity }}</span>
                  <button @click="increaseQty(item)" class="btn-qty">+</button>
                </div>
              </div>
              <button @click="removeFromCart(item)" class="btn-remove-item">🗑️</button>
            </div>
          </div>

          <div class="cart-footer" v-if="cartItems.length > 0">
            <div class="d-flex justify-content-between mb-3">
              <span>จำนวนรวมทั้งหมด:</span>
              <strong>{{ cartTotalItems }} ชิ้น</strong>
            </div>
            <button @click="confirmOrder" class="btn-checkout" :disabled="loading">
              {{ loading ? 'กำลังส่งข้อมูล...' : 'ยืนยันการเบิกพัสดุ' }}
            </button>
          </div>
        </div>
      </div>
    </Transition>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';

const activeCat = ref('ทั้งหมด');
const showCart = ref(false);
const cartItems = ref([]);
const loading = ref(false);

// ฟังก์ชันแก้ปัญหาถ้ารูปโหลดไม่ขึ้น
const handleImgError = (e) => {
  e.target.src = "https://via.placeholder.com/500x500?text=No+Image";
};

const getRandomInt = (min, max) => Math.floor(Math.random() * (max - min + 1)) + min;

// ระบบจำลองสินค้า 100 รายการพร้อมรูปภาพที่ตรงหมวดหมู่
const generateProducts = () => {
  const items = [];
  const categories = ['อุปกรณ์ IT', 'เครื่องเขียน', 'เฟอร์นิเจอร์'];
  
  const itImgs = [
    'https://images.unsplash.com/photo-1496181133206-80ce9b88a853?w=500',
    'https://images.unsplash.com/photo-1527443224154-c4a3942d3acf?w=500',
    'https://images.unsplash.com/photo-1587829741301-dc798b83aca2?w=500'
  ];
  const stationImgs = [
    'https://images.unsplash.com/photo-1583485088034-697b5bc54ccd?w=500',
    'https://images.unsplash.com/photo-1516962215378-7fa2e137ae93?w=500',
    'https://images.unsplash.com/photo-1531346878377-a5be20888e57?w=500'
  ];
  const furnImgs = [
    'https://images.unsplash.com/photo-1505843490538-5133c6c7d0e1?w=500',
    'https://images.unsplash.com/photo-1524758631624-e2822e304c36?w=500',
    'https://images.unsplash.com/photo-1586023492125-27b2c045efd7?w=500'
  ];

  for (let i = 1; i <= 100; i++) {
    const cat = categories[getRandomInt(0, categories.length - 1)];
    let img;
    if(cat === 'อุปกรณ์ IT') img = itImgs[getRandomInt(0, itImgs.length-1)];
    else if(cat === 'เครื่องเขียน') img = stationImgs[getRandomInt(0, stationImgs.length-1)];
    else img = furnImgs[getRandomInt(0, furnImgs.length-1)];

    items.push({
      id: i,
      name: `${cat} รายการที่ ${i}`,
      category: cat,
      stock: getRandomInt(2, 20),
      isNew: i % 10 === 0,
      image: `${img}&sig=${i}` // ใส่ sig เพื่อป้องกันการโหลดรูปซ้ำจากแคช
    });
  }
  return items;
};

const products = ref(generateProducts());

// คำนวณจำนวนชิ้นทั้งหมดในตะกร้า
const cartTotalItems = computed(() => cartItems.value.reduce((t, i) => t + i.quantity, 0));

// กรองสินค้าตามหมวดหมู่
const filteredProducts = computed(() => {
  return activeCat.value === 'ทั้งหมด' ? products.value : products.value.filter(p => p.category === activeCat.value);
});

// ระบบจัดการตะกร้าสินค้า
const addToCart = (p) => {
  if (p.stock > 0) {
    const item = cartItems.value.find(i => i.id === p.id);
    if (item) item.quantity++; 
    else cartItems.value.push({ ...p, quantity: 1 });
    p.stock--;
  }
};

const increaseQty = (item) => {
  const p = products.value.find(x => x.id === item.id);
  if (p.stock > 0) { item.quantity++; p.stock--; }
};

const decreaseQty = (item) => {
  const p = products.value.find(x => x.id === item.id);
  if (item.quantity > 1) { item.quantity--; p.stock++; } 
  else { removeFromCart(item); }
};

const removeFromCart = (item) => {
  const p = products.value.find(x => x.id === item.id);
  p.stock += item.quantity;
  cartItems.value = cartItems.value.filter(i => i.id !== item.id);
};

// ส่งข้อมูลไปที่ n8n Webhook
const confirmOrder = async () => {
  if (cartItems.value.length === 0) return;
  loading.value = true;
  const details = cartItems.value.map(i => `${i.name} (${i.quantity})`).join(', ');
  try {
    const res = await fetch("http://localhost:5678/webhook/data", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ 
        "ชื่อ": "FIRST XD", 
        "รายการ": details, 
        "จำนวนรวม": cartTotalItems.value,
        "วันที่": new Date().toLocaleString('th-TH') 
      })
    });
    if (res.ok) { 
      alert("✅ ส่งรายการเบิกสำเร็จ!"); 
      cartItems.value = []; 
      showCart.value = false; 
    }
  } catch (e) { 
    alert("❌ Error: ไม่สามารถเชื่อมต่อ n8n ได้"); 
  } finally { 
    loading.value = false; 
  }
};
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Sarabun:wght@400;700&display=swap');

.shop-wrapper { font-family: 'Sarabun', sans-serif; background: #f8fafc; min-height: 100vh; position: relative; overflow-x: hidden; }
.bg-blur-accent { position: absolute; top: -100px; right: -100px; width: 400px; height: 400px; background: rgba(72, 52, 212, 0.1); filter: blur(100px); border-radius: 50%; }

.btn-back { background: white; border: none; padding: 10px 25px; border-radius: 15px; font-weight: 700; color: #4834d4; box-shadow: 0 4px 15px rgba(0,0,0,0.05); }
.cart-trigger { display: flex; align-items: center; gap: 15px; background: white; padding: 8px 20px; border-radius: 50px; cursor: pointer; position: relative; z-index: 10; box-shadow: 0 4px 15px rgba(0,0,0,0.05); }
.cart-badge { position: absolute; top: -5px; right: -10px; background: #ff4757; color: white; font-size: 0.7rem; width: 18px; height: 18px; border-radius: 50%; display: flex; align-items: center; justify-content: center; }

.shop-title { font-weight: 800; font-size: 3rem; margin-top: 20px; }
.text-gradient { background: linear-gradient(135deg, #4834d4, #be2edd); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
.shop-subtitle { color: #636e72; }

.cat-btn { background: white; border: none; padding: 10px 25px; border-radius: 50px; color: #636e72; font-weight: 600; margin: 0 5px; transition: 0.3s; }
.cat-btn.active { background: #4834d4; color: white; box-shadow: 0 10px 20px rgba(72,52,212,0.2); }

.product-card { background: white; border-radius: 25px; overflow: hidden; height: 100%; transition: 0.3s; border: 1px solid #eee; }
.product-card:hover { transform: translateY(-5px); box-shadow: 0 10px 20px rgba(0,0,0,0.05); }
.product-img-box { height: 200px; background: #f1f1f1; position: relative; }
.product-img { width: 100%; height: 100%; object-fit: cover; }
.product-badge { position: absolute; top: 15px; right: 15px; background: #ff4757; color: white; padding: 4px 12px; border-radius: 50px; font-size: 0.7rem; font-weight: 800; }

.product-info { padding: 20px; }
.product-category { color: #4834d4; font-size: 0.7rem; font-weight: 800; text-transform: uppercase; }
.product-name { font-weight: 700; margin: 5px 0 15px; }

.btn-add { background: #f1f2f6; border: none; padding: 8px 18px; border-radius: 12px; color: #4834d4; font-weight: 700; transition: 0.3s; }
.btn-add:hover:not(:disabled) { background: #4834d4; color: white; }

/* Cart Styling */
.cart-overlay { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.3); z-index: 9999; display: flex; justify-content: flex-end; backdrop-filter: blur(4px); }
.cart-drawer { width: 100%; max-width: 400px; background: white; padding: 30px; display: flex; flex-direction: column; box-shadow: -10px 0 30px rgba(0,0,0,0.1); }
.cart-item { display: flex; gap: 15px; padding: 15px 0; border-bottom: 1px solid #eee; align-items: center; }
.cart-item-img { width: 60px; height: 60px; border-radius: 12px; object-fit: cover; }
.qty-control { display: flex; align-items: center; gap: 10px; margin-top: 5px; }
.btn-qty { width: 28px; height: 28px; border-radius: 8px; border: 1px solid #ddd; background: white; font-weight: bold; }
.btn-qty:hover { background: #4834d4; color: white; }
.btn-remove-item { background: none; border: none; font-size: 1.2rem; margin-left: auto; }

.btn-checkout { width: 100%; background: #4834d4; color: white; border: none; padding: 18px; border-radius: 20px; font-weight: 700; margin-top: 20px; box-shadow: 0 10px 20px rgba(72,52,212,0.2); }

.slide-enter-active, .slide-leave-active { transition: 0.4s ease; }
.slide-enter-from, .slide-leave-to { transform: translateX(100%); }
</style>