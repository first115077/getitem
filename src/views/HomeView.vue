<template>
  <div class="dashboard-wrapper">
    <div class="container py-5">
      <div class="text-center mb-5 animate-fade-in">
        <div class="icon-box mb-3">
          <span class="display-4">📦</span>
        </div>
        <h1 class="main-title">ระบบจัดการการเบิกอุปกรณ์</h1>
        <p class="sub-title">ข้อมูลเรียลไทม์จาก Google Sheets ผ่าน n8n</p>
        <div class="header-divider"></div>
      </div>

      <div class="row mb-4 animate-slide-up">
        <div class="col-md-4 mb-3">
          <div class="stat-card">
            <div class="stat-label">รายการทั้งหมด</div>
            <div class="stat-value">{{ equipmentList.length }}</div>
          </div>
        </div>
      </div>

      <div class="glass-card animate-slide-up-delay">
        <div class="table-responsive">
          <table class="table table-custom">
            <thead>
              <tr>
                <th>วันที่เบิก</th>
                <th>ชื่อ-นามสกุล</th>
                <th>แผนก</th>
                <th>รายการอุปกรณ์</th>
                <th>จำนวน</th>
                <th>สถานะ</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(item, index) in equipmentList" :key="index" class="table-row">
                <td class="text-muted small">{{ item["วันที่เบิก"] || item["Timestamp"] }}</td>
                <td>
                  <div class="d-flex align-items-center">
                    <div class="user-avatar">{{ item["ชื่อ-นามสกุล"]?.charAt(0) }}</div>
                    <span class="fw-bold ms-2">{{ item["ชื่อ-นามสกุล"] }}</span>
                  </div>
                </td>
                <td>
                  <span :class="['badge-dept', getDeptClass(item['แผนก'])]">
                    {{ item["แผนก"] }}
                  </span>
                </td>
                <td class="fw-medium text-dark">{{ item["รายชื่ออุปกรณ์"] }}</td>
                <td>
                  <span class="qty-badge">{{ item["จำนวน"] }}</span>
                </td>
                <td>
                  <span class="status-pill">สำเร็จ</span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <div class="text-center mt-5">
        <button @click="fetchData" class="btn-refresh" :disabled="loading">
          <span v-if="loading" class="spinner-border spinner-border-sm me-2"></span>
          🔄 {{ loading ? 'กำลังอัปเดต...' : 'อัปเดตข้อมูล' }}
        </button>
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

.dashboard-wrapper {
  font-family: 'Sarabun', sans-serif;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  min-height: 100vh;
  color: #2d3436;
}

.main-title {
  font-weight: 800;
  color: #4834d4;
  letter-spacing: -1px;
}

.sub-title {
  color: #636e72;
  font-size: 1.1rem;
}

.header-divider {
  width: 80px;
  height: 5px;
  background: #4834d4;
  margin: 20px auto;
  border-radius: 10px;
}

/* Glassmorphism Card */
.glass-card {
  background: rgba(255, 255, 255, 0.8);
  backdrop-filter: blur(10px);
  border-radius: 24px;
  border: 1px solid rgba(255, 255, 255, 0.3);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.05);
  overflow: hidden;
}

/* Custom Table */
.table-custom {
  margin-bottom: 0;
}

.table-custom thead {
  background: #4834d4;
  color: white;
}

.table-custom th {
  padding: 20px;
  font-weight: 600;
  border: none;
}

.table-row {
  transition: all 0.3s;
}

.table-row:hover {
  background: rgba(72, 52, 212, 0.05);
  transform: scale(1.005);
}

.table-custom td {
  padding: 18px 20px;
  vertical-align: middle;
  border-top: 1px solid rgba(0,0,0,0.03);
}

/* UI Elements */
.user-avatar {
  width: 35px;
  height: 35px;
  background: #be2edd;
  color: white;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
}

.qty-badge {
  background: #ebfbee;
  color: #27ae60;
  padding: 5px 15px;
  border-radius: 10px;
  font-weight: 700;
}

.badge-dept {
  padding: 5px 12px;
  border-radius: 8px;
  font-size: 0.85rem;
  font-weight: 600;
}

.dept-it { background: #e3f2fd; color: #1976d2; }
.dept-hr { background: #fce4ec; color: #c2185b; }
.dept-other { background: #f5f5f5; color: #616161; }

.status-pill {
  background: #4834d4;
  color: white;
  padding: 4px 12px;
  border-radius: 50px;
  font-size: 0.75rem;
}

.btn-refresh {
  background: #4834d4;
  color: white;
  border: none;
  padding: 12px 30px;
  border-radius: 50px;
  font-weight: 600;
  box-shadow: 0 10px 20px rgba(72, 52, 212, 0.3);
  transition: 0.3s;
}

.btn-refresh:hover {
  transform: translateY(-3px);
  box-shadow: 0 15px 25px rgba(72, 52, 212, 0.4);
}

/* Animations */
.animate-fade-in { animation: fadeIn 0.8s ease-out; }
.animate-slide-up { animation: slideUp 0.8s ease-out; }
.animate-slide-up-delay { animation: slideUp 1s ease-out backwards; }

@keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
@keyframes slideUp { from { opacity: 0; transform: translateY(30px); } to { opacity: 1; transform: translateY(0); } }
</style>