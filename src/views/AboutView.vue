<template>
  <div class="data-wrapper">
    <div class="bg-circles">
      <div class="circle c1"></div>
      <div class="circle c2"></div>
    </div>

    <div class="container py-5 position-relative">
      <div class="d-flex justify-content-between align-items-center mb-5 animate-fade-in">
        <button @click="$router.push('/')" class="btn-back">
          <span class="icon">←</span> กลับหน้าหลัก
        </button>
        <div class="system-status">
          <span class="dot"></span> Connected to n8n
        </div>
      </div>

      <div class="text-center mb-5 animate-slide-up">
        <h1 class="main-title">ประวัติการเบิกอุปกรณ์</h1>
        <p class="sub-title">ตรวจสอบและติดตามรายการพัสดุแบบ Real-time</p>
      </div>

      <div class="row mb-4 animate-slide-up-delay">
        <div class="col-md-4">
          <div class="mini-stat-card">
            <div class="stat-info">
              <span class="label">รายการทั้งหมด</span>
              <span class="value">{{ equipmentList.length }}</span>
            </div>
            <div class="stat-icon">📄</div>
          </div>
        </div>
      </div>

      <div class="glass-container animate-slide-up-delay-2">
        <div class="card-header-custom d-flex justify-content-between align-items-center">
          <h5 class="m-0">📦 รายละเอียดการเบิก</h5>
          <button @click="fetchData" class="btn-refresh-icon" :class="{ 'rotating': loading }">
            🔄
          </button>
        </div>
        
        <div class="table-responsive">
          <table class="table table-hover">
            <thead>
              <tr>
                <th>วัน-เวลา</th>
                <th>ผู้เบิก</th>
                <th>แผนก</th>
                <th>รายการ</th>
                <th>จำนวน</th>
                <th>สถานะ</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(item, index) in equipmentList" :key="index" class="data-row">
                <td class="date-cell">{{ item["วันที่เบิก"] || item["Timestamp"] }}</td>
                <td>
                  <div class="user-pill">
                    <div class="avatar">{{ item["ชื่อ-นามสกุล"]?.charAt(0) }}</div>
                    <span>{{ item["ชื่อ-นามสกุล"] }}</span>
                  </div>
                </td>
                <td>
                  <span :class="['dept-tag', getDeptClass(item['แผนก'])]">
                    {{ item["แผนก"] }}
                  </span>
                </td>
                <td class="item-name">{{ item["รายชื่ออุปกรณ์"] }}</td>
                <td class="text-center">
                  <span class="qty-circle">{{ item["จำนวน"] }}</span>
                </td>
                <td>
                  <span class="status-badge">Completed</span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <div v-if="equipmentList.length === 0 && !loading" class="text-center py-5">
          <p class="text-muted">ไม่พบข้อมูลการเบิกในขณะนี้</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';

const equipmentList = ref([]);
const loading = ref(false);

const fetchData = async () => {
  loading.value = true;
  try {
    const response = await fetch("http://localhost:5678/webhook/data");
    const data = await response.json();
    equipmentList.value = Array.isArray(data) ? data : [data];
  } catch (error) {
    console.error("Fetch error:", error);
  } finally {
    loading.value = false;
  }
};

const getDeptClass = (dept) => {
  if (dept === 'ไอที') return 'dept-it';
  if (dept === 'บุคคล') return 'dept-hr';
  return 'dept-other';
};

onMounted(fetchData);
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Sarabun:wght@300;400;600;700&display=swap');

.data-wrapper {
  font-family: 'Sarabun', sans-serif;
  background: #f0f3f7;
  min-height: 100vh;
  color: #2d3436;
  position: relative;
  overflow: hidden;
}

/* Background Circles */
.bg-circles .circle {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
  z-index: 0;
}
.c1 { width: 400px; height: 400px; background: rgba(72, 52, 212, 0.1); top: -100px; right: -100px; }
.c2 { width: 300px; height: 300px; background: rgba(190, 46, 221, 0.1); bottom: -50px; left: -50px; }

/* Top Nav Elements */
.btn-back {
  background: white;
  border: none;
  padding: 10px 20px;
  border-radius: 12px;
  font-weight: 600;
  color: #4834d4;
  box-shadow: 0 4px 15px rgba(0,0,0,0.05);
  transition: 0.3s;
}
.btn-back:hover { transform: translateX(-5px); background: #4834d4; color: white; }

.system-status {
  font-size: 0.85rem;
  background: #e1fbe5;
  color: #27ae60;
  padding: 5px 15px;
  border-radius: 50px;
  font-weight: 600;
}
.dot {
  display: inline-block;
  width: 8px; height: 8px;
  background: #27ae60;
  border-radius: 50%;
  margin-right: 5px;
  animation: pulse 2s infinite;
}

/* Header */
.main-title { font-weight: 800; color: #1a1a1a; font-size: 2.5rem; }
.sub-title { color: #636e72; font-size: 1.1rem; }

/* Stats */
.mini-stat-card {
  background: white;
  padding: 20px;
  border-radius: 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 10px 25px rgba(0,0,0,0.03);
}
.stat-info .label { display: block; color: #636e72; font-size: 0.9rem; }
.stat-info .value { font-size: 1.8rem; font-weight: 800; color: #4834d4; }
.stat-icon { font-size: 2rem; opacity: 0.2; }

/* Table Container */
.glass-container {
  background: rgba(255, 255, 255, 0.7);
  backdrop-filter: blur(10px);
  border-radius: 30px;
  border: 1px solid rgba(255, 255, 255, 0.5);
  box-shadow: 0 20px 50px rgba(0,0,0,0.05);
  overflow: hidden;
}
.card-header-custom {
  padding: 25px 30px;
  background: rgba(255, 255, 255, 0.5);
  border-bottom: 1px solid rgba(0,0,0,0.05);
}

/* Table Design */
.table thead th {
  background: transparent;
  border-bottom: 2px solid #f0f0f0;
  color: #636e72;
  font-weight: 600;
  padding: 20px;
  text-transform: uppercase;
  font-size: 0.8rem;
  letter-spacing: 1px;
}
.data-row { transition: 0.3s; }
.data-row:hover { background: rgba(72, 52, 212, 0.03); transform: scale(1.002); }
.table td { padding: 20px; vertical-align: middle; border-top: 1px solid #f8f9fa; }

/* UI Elements */
.user-pill {
  display: flex;
  align-items: center;
  font-weight: 600;
}
.avatar {
  width: 30px; height: 30px;
  background: #4834d4;
  color: white;
  border-radius: 8px;
  display: flex; align-items: center; justify-content: center;
  margin-right: 10px; font-size: 0.8rem;
}
.dept-tag {
  padding: 4px 12px;
  border-radius: 8px;
  font-size: 0.8rem;
  font-weight: 600;
}
.dept-it { background: #eef2ff; color: #4338ca; }
.dept-hr { background: #fff1f2; color: #be123c; }
.dept-other { background: #f3f4f6; color: #374151; }

.qty-circle {
  background: #1a1a1a;
  color: white;
  width: 28px; height: 28px;
  display: inline-flex; align-items: center; justify-content: center;
  border-radius: 50%; font-weight: 700; font-size: 0.85rem;
}
.status-badge {
  background: #ecfdf5;
  color: #059669;
  padding: 4px 10px;
  border-radius: 6px;
  font-size: 0.75rem;
  font-weight: 700;
}

/* Buttons & Animations */
.btn-refresh-icon {
  background: none; border: none; font-size: 1.2rem; cursor: pointer; transition: 0.5s;
}
.rotating { animation: rotate 1s linear infinite; }

@keyframes rotate { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }
@keyframes pulse { 0% { opacity: 1; } 50% { opacity: 0.4; } 100% { opacity: 1; } }

/* Slide Animations */
.animate-slide-up { animation: slideUp 0.8s ease-out; }
.animate-slide-up-delay { animation: slideUp 0.8s ease-out 0.2s backwards; }
.animate-slide-up-delay-2 { animation: slideUp 0.8s ease-out 0.4s backwards; }
@keyframes slideUp { from { opacity: 0; transform: translateY(30px); } to { opacity: 1; transform: translateY(0); } }
</style>