<script setup>
import { ref, onMounted, computed, watch } from 'vue';
import client from '../api/client';
import { useRouter } from 'vue-router';
import dayjs from 'dayjs';

const diaries = ref([]);
const diaryDates = ref([]);
const loading = ref(true);
const router = useRouter();
const selectedDate = ref(new Date());

const fetchDiaries = async () => {
  try {
    const response = await client.get('/diaries/');
    diaries.value = response.data.data.reverse(); // Show newest first
  } catch (err) {
    console.error(err);
  } finally {
    loading.value = false;
  }
};

const fetchDiaryDates = async () => {
  try {
    const response = await client.get('/diaries/dates');
    diaryDates.value = response.data.data; // List of "YYYY-MM-DD"
  } catch (err) {
    console.error(err);
  }
};

const formatDate = (dateString, format = 'MMM D, YYYY h:mm A') => {
  return dayjs(dateString).format(format);
};

const goToEdit = (id) => {
  router.push(`/edit/${id}`);
};

const hasDiary = (date) => {
  const dateStr = dayjs(date).format('YYYY-MM-DD');
  return diaryDates.value.includes(dateStr);
};

// Filter diaries based on selected date
const filteredDiaries = computed(() => {
  const dateStr = dayjs(selectedDate.value).format('YYYY-MM-DD');
  // Check if we want to show all or just selected date?
  // Let's show diaries for the selected date if any, otherwise showing all might be confusing with calendar.
  // Actually usually dashboard shows all recent.
  // Let's make the calendar filter the list.
  return diaries.value.filter(d => dayjs(d.created_at).format('YYYY-MM-DD') === dateStr);
});

onMounted(() => {
  fetchDiaries();
  fetchDiaryDates();
});
</script>

<template>
  <div class="dashboard">
    <el-row :gutter="20">
      <el-col :span="16">
        <header class="header">
          <h1>Your Diaries</h1>
          <el-button type="primary" @click="$router.push('/new')">New Entry</el-button>
        </header>

        <div v-if="loading" class="loading">Loading...</div>

        <div v-else-if="filteredDiaries.length === 0" class="empty-state">
          <p>No diaries found for {{ dayjs(selectedDate).format('YYYY-MM-DD') }}.</p>
        </div>

        <div v-else class="diary-grid">
          <div 
            v-for="diary in filteredDiaries" 
            :key="diary.id" 
            class="glass-panel diary-card"
            @click="goToEdit(diary.id)"
          >
            <div class="card-header">
              <span class="mood-badge" v-if="diary.mood">{{ diary.mood }}</span>
              <span class="date">{{ formatDate(diary.created_at) }}</span>
            </div>
            <h3>{{ diary.title }}</h3>
            <div class="preview" v-html="diary.content.substring(0, 150) + '...'"></div>
          </div>
        </div>
      </el-col>
      
      <el-col :span="8">
        <div class="glass-panel calendar-container">
            <el-calendar v-model="selectedDate">
              <template #date-cell="{ data }">
                <div class="custom-cell" :class="{ 'has-diary': hasDiary(data.day) }">
                  <span class="day-text">{{ data.day.split('-')[2] }}</span>
                  <div v-if="hasDiary(data.day)" class="dot"></div>
                </div>
              </template>
            </el-calendar>
        </div>
      </el-col>
    </el-row>
  </div>
</template>

<style scoped>
.dashboard {
    max-width: 1200px;
    margin: 0 auto;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
}

.diary-grid {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.diary-card {
  cursor: pointer;
  transition: transform 0.2s, background 0.2s;
  padding: 1.5rem;
}

.diary-card:hover {
  transform: translateY(-2px);
  background: rgba(30, 41, 59, 0.8);
}

.card-header {
  display: flex;
  justify-content: space-between;
  margin-bottom: 0.5rem;
  font-size: 0.85rem;
  color: #94a3b8;
}

.mood-badge {
  background: rgba(56, 189, 248, 0.2);
  color: #38bdf8;
  padding: 0.2rem 0.6rem;
  border-radius: 1rem;
}

.calendar-container {
    padding: 1rem;
    background: white; /* Element calendar needs light background or serious override, let's keep it simple or override */
}
/* Override Element Plus Calendar for dark mode if needed, but for now standard */
:deep(.el-calendar) {
    --el-calendar-border: none;
    background: transparent;
}
:deep(.el-calendar__header) {
    border-bottom: 1px solid var(--glass-border);
}
:deep(.el-calendar__body) {
    padding: 0;
}
:deep(.el-calendar-table td) {
    border: none;
}
:deep(.el-calendar-table td.is-selected .text) {
    background: var(--primary-color);
    color: white;
}

.custom-cell {
    height: 100%;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    position: relative;
}
.day-text {
    z-index: 1;
}
.dot {
    width: 6px;
    height: 6px;
    background-color: var(--primary-color);
    border-radius: 50%;
    margin-top: 2px;
}
.has-diary .day-text {
    font-weight: bold;
}
</style>
