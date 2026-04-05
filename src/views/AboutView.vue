<template>
  <div class="container py-5">
    
    <div class="text-center mb-4">
      <h2 class="fw-bold" style="color: #673ab7;">📦 ระบบแสดงรายการเบิกอุปกรณ์</h2>
      <p class="text-muted">ข้อมูลเรียลไทม์จาก Google Sheets ผ่าน n8n</p>
    </div>

    <div v-if="loading" class="text-center my-5">
      <div class="spinner-border" style="color: #673ab7;"></div>
      <p class="mt-2 text-muted">กำลังดึงข้อมูลจากระบบ...</p>
    </div>

    <div v-else class="card shadow-lg border-0 rounded-4 overflow-hidden">
      <div class="table-responsive">
        <table class="table table-hover align-middle mb-0">
          <thead style="background-color: #673ab7; color: white;">
            <tr class="text-center">
              <th class="py-3">วันที่เบิก</th>
              <th class="py-3">ชื่อ-นามสกุล</th>
              <th class="py-3">แผนก</th>
              <th class="py-3">รายชื่ออุปกรณ์</th>
              <th class="py-3">จำนวน</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(item, index) in equipmentList" :key="index" class="text-center">
              <td class="text-secondary">{{ item["วันที่เบิก"] || item["Timestamp"] }}</td>
              <td class="fw-bold">{{ item["ชื่อ-นามสกุล"] }}</td>
              <td>
                <span class="badge rounded-pill px-3 py-2" style="background-color: #ede7f6; color: #673ab7;">
                  {{ item["แผนก"] }}
                </span>
              </td>
              <td>{{ item["รายชื่ออุปกรณ์"] }}</td>
              <td class="fw-bold text-primary">{{ item["จำนวน"] }}</td>
            </tr>
          </tbody>
        </table>
      </div>
      
      <div v-if="equipmentList.length === 0" class="text-center py-5 text-muted">
        ❌ ไม่พบข้อมูลการเบิกอุปกรณ์
      </div>
    </div>

    <div class="text-center mt-4">
      <button class="btn btn-sm text-white" style="background-color: #673ab7;" @click="fetchData">
        🔄 อัปเดตข้อมูล
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios' // แนะนำให้ใช้ axios เพราะจัดการ JSON ง่ายกว่า

// แก้ชื่อตัวแปรให้ตรงกับใน Template (ใช้ equipmentList)
const equipmentList = ref([])
const loading = ref(false)

const fetchData = async () => {
  loading.value = true
  try {
    // ใช้ Webhook URL จาก n8n (ตรวจสอบว่าเป็น Production หรือ Test)
    const response = await axios.get('http://localhost:5678/webhook/data')
    
    // ตรวจสอบโครงสร้างข้อมูลที่ส่งมาจาก n8n
    equipmentList.value = Array.isArray(response.data) ? response.data : [response.data]
    
    console.log("Data Loaded:", equipmentList.value)
  } catch (error) {
    console.error('Error fetching data:', error)
    alert("ดึงข้อมูลไม่สำเร็จ ตรวจสอบ n8n ของคุณ")
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  fetchData()
})
</script>

<style>
/* นำเข้า Bootstrap เพื่อให้ตารางสวยงาม */
@import url('https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css');

body {
  background-color: #f3f0f7; /* พื้นหลังม่วงอ่อนๆ */
  font-family: 'Sarabun', sans-serif;
}

.card {
  transition: 0.3s;
}

.table thead th {
  font-weight: 500;
  border: none;
}
</style>