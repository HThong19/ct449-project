<template>
  <div class="d-flex flex-column gap-4">

    <div class="card rounded-3 bg-white">
      <div class="card-body p-3 d-flex flex-wrap align-items-center justify-content-between gap-3">

        <div class="d-flex align-items-center gap-2">
          <div class="rounded-2 bg-navy-subtle text-navy d-flex align-items-center justify-content-center" style="width: 36px; height: 36px;">
            <i class="bi bi-funnel-fill fs-5"></i>
          </div>
          <h6 class="fw-bold mb-0">Bộ Lọc Thời Gian</h6>
        </div>

        <div class="d-flex flex-wrap align-items-center gap-2">
          <div class="input-group input-group-sm" style="max-width: 170px;">
            <span class="input-group-text bg-page text-muted">Từ</span>
            <input type="date" class="form-control bg-white fw-medium" v-model="filter.fromDate">
          </div>

          <span class="text-muted fw-bold">-</span>

          <div class="input-group input-group-sm" style="max-width: 170px;">
            <span class="input-group-text bg-page text-muted">Đến</span>
            <input type="date" class="form-control bg-white fw-medium" v-model="filter.toDate">
          </div>

          <button class="btn btn-primary btn-sm px-3 fw-bold d-inline-flex align-items-center gap-2" @click="fetchStats" :disabled="isLoading">
            <span v-if="isLoading" class="spinner-border spinner-border-sm"></span>
            <i v-else class="bi bi-search"></i>
            <span>Áp dụng</span>
          </button>

          <button class="btn btn-outline-primary btn-sm fw-semibold" @click="resetFilter" title="Xóa bộ lọc về 90 ngày gần đây">
            <i class="bi bi-arrow-counterclockwise me-1"></i> Mặc định
          </button>
        </div>

      </div>
    </div>

    <div class="row g-3" v-if="!isLoading">

      <div class="col-12 col-sm-6 col-xl-3">
        <div class="card rounded-3 bg-white h-100">
          <div class="card-body stat-body">
            <span class="stat-label">Tổng Độc Giả</span>
            <h3 class="stat-number">{{ stats.tongDocGia }}</h3>
            <span class="stat-note">Thành viên hệ thống</span>
          </div>
        </div>
      </div>

      <div class="col-12 col-sm-6 col-xl-3">
        <div class="card rounded-3 bg-white h-100">
          <div class="card-body stat-body">
            <span class="stat-label">Sách Trong Kho</span>
            <h3 class="stat-number">{{ stats.tongSach }}</h3>
            <span class="stat-note">Số lượng sách sẵn sàng</span>
          </div>
        </div>
      </div>

      <div class="col-12 col-sm-6 col-xl-3">
        <div class="card rounded-3 bg-white h-100">
          <div class="card-body stat-body">
            <span class="stat-label">Lượt Mượn (Kỳ Này)</span>
            <h3 class="stat-number">{{ stats.soLuotMuon }}</h3>
            <span class="stat-note">Phiếu lưu hành</span>
          </div>
        </div>
      </div>

      <div class="col-12 col-sm-6 col-xl-3">
        <div class="card rounded-3 bg-white h-100">
          <div class="card-body stat-body">
            <span class="stat-label">Doanh Thu Phạt Trễ</span>
            <h3 class="stat-number text-gold">{{ formatCurrency(stats.tongDoanhThu) }}</h3>
            <span class="stat-note">Tiền phạt trễ hạn</span>
          </div>
        </div>
      </div>

    </div>

    <div class="row g-4" v-if="!isLoading">

      <div class="col-12 col-xl-7">
        <div class="card rounded-3 bg-white h-100">
          <div class="card-header bg-white border-bottom py-3 px-4 d-flex align-items-center justify-content-between">
            <div class="d-flex align-items-center gap-2">
              <i class="bi bi-bar-chart-line-fill text-navy fs-5"></i>
              <h6 class="fw-bold mb-0">Biểu Đồ Lượt Mượn Theo Ngày</h6>
            </div>
          </div>
          <div class="card-body p-4 pt-3">
            <p v-if="chartHint" class="chart-hint">{{ chartHint }}</p>
            <div v-if="chartData.labels?.length > 0" class="chart-frame">
              <Bar :data="chartData" :options="chartOptions" />
            </div>
            <div v-else class="text-center text-muted py-5 my-3 border rounded-3 bg-page">
              <i class="bi bi-calendar-x fs-1 d-block mb-2"></i>
              Không có dữ liệu mượn sách phát sinh trong khoảng thời gian này.
            </div>
          </div>
        </div>
      </div>

      <div class="col-12 col-xl-5">
        <div class="card rounded-3 bg-white h-100">
          <div class="card-header bg-white border-bottom py-3 px-4 d-flex align-items-center justify-content-between">
            <div class="d-flex align-items-center gap-2">
              <i class="bi bi-trophy-fill text-navy fs-5"></i>
              <h6 class="fw-bold mb-0">Top 5 Sách Đón Đọc Nhiều Nhất</h6>
            </div>
            <router-link to="/admin/books" class="small fw-semibold text-navy">
              Xem kho <i class="bi bi-arrow-right"></i>
            </router-link>
          </div>

          <div class="card-body p-0">
            <div class="table-responsive">
              <table class="table table-hover align-middle mb-0">
                <thead>
                  <tr>
                    <th scope="col" class="ps-4 py-3">XẾP HẠNG</th>
                    <th scope="col" class="py-3">TÊN SÁCH</th>
                    <th scope="col" class="text-end pe-4 py-3">LƯỢT MƯỢN</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="(sach, index) in stats.topSach" :key="sach._id">
                    <td class="ps-4 py-3">
                      <span
                        class="badge rounded-circle d-inline-flex align-items-center justify-content-center fw-bold"
                        :class="getRankBadgeClass(index)"
                        style="width: 28px; height: 28px;">
                        {{ index + 1 }}
                      </span>
                    </td>
                    <td class="py-3">
                      <div class="fw-bold text-truncate" style="max-width: 220px;">
                        {{ sach.tenSach }}
                      </div>
                      <span class="text-muted small">Tác giả: {{ sach.tacGia || 'N/A' }}</span>
                    </td>
                    <td class="text-end pe-4 py-3">
                      <span class="badge bg-page text-dark border px-3 py-1 fw-bold font-monospace">
                        {{ sach.luotMuon }} lượt
                      </span>
                    </td>
                  </tr>

                  <tr v-if="!stats.topSach || stats.topSach.length === 0">
                    <td colspan="3" class="text-center text-muted py-5">
                      Chưa có dữ liệu thống kê top sách.
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>
        </div>
      </div>

    </div>

    <div v-if="isLoading" class="card p-5 text-center my-4 bg-white rounded-3">
      <div class="spinner-border text-navy mx-auto mb-3" style="width: 2.5rem; height: 2.5rem;" role="status"></div>
      <h6 class="fw-semibold m-0">Đang tổng hợp dữ liệu thống kê...</h6>
    </div>

  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import api from '../../services/api';

import { Bar } from 'vue-chartjs';
import { Chart as ChartJS, Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale } from 'chart.js';
ChartJS.register(Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale);

const stats = ref({ tongDocGia: 0, tongSach: 0, soLuotMuon: 0, tongDoanhThu: 0, topSach: [], chartData: [] });
const isLoading = ref(true);

const today = new Date();
const lastMonth = new Date();
lastMonth.setDate(today.getDate() - 90);

const filter = ref({
  fromDate: lastMonth.toISOString().split('T')[0],
  toDate: today.toISOString().split('T')[0]
});

const chartData = ref({ labels: [], datasets: [] });
const chartHint = ref('');
const tooltipLabels = ref([]);

const toDateKey = (date) => {
  const year = date.getFullYear();
  const month = String(date.getMonth() + 1).padStart(2, '0');
  const day = String(date.getDate()).padStart(2, '0');
  return `${year}-${month}-${day}`;
};

const parseDateKey = (key) => {
  const [year, month, day] = key.split('-').map(Number);
  return new Date(year, month - 1, day);
};

const shortDate = (key) => {
  const [, month, day] = key.split('-');
  return `${day}/${month}`;
};

const fullDate = (key) => {
  const [year, month, day] = key.split('-');
  return `${day}/${month}/${year}`;
};

const startOfWeek = (date) => {
  const copy = new Date(date);
  const weekday = copy.getDay();
  const shift = weekday === 0 ? -6 : 1 - weekday;
  copy.setDate(copy.getDate() + shift);
  return copy;
};

const buildBorrowSeries = (dataMap, startDate, endDate) => {
  const days = [];
  for (let cursor = new Date(startDate); cursor <= endDate; cursor.setDate(cursor.getDate() + 1)) {
    days.push(toDateKey(cursor));
  }

  if (days.length <= 31) {
    return {
      labels: days.map(shortDate),
      tooltips: days.map(fullDate),
      counts: days.map((day) => dataMap[day] || 0),
      hint: 'Mỗi cột là một ngày. Cột vàng là ngày có nhiều lượt mượn nhất.'
    };
  }

  const buckets = [];
  days.forEach((day) => {
    const weekKey = toDateKey(startOfWeek(parseDateKey(day)));
    const current = buckets[buckets.length - 1];
    if (!current || current.key !== weekKey) {
      buckets.push({ key: weekKey, start: day, end: day, count: dataMap[day] || 0 });
      return;
    }
    current.end = day;
    current.count += dataMap[day] || 0;
  });

  return {
    labels: buckets.map((bucket) => shortDate(bucket.start)),
    tooltips: buckets.map((bucket) => `${fullDate(bucket.start)} – ${fullDate(bucket.end)}`),
    counts: buckets.map((bucket) => bucket.count),
    hint: 'Mỗi cột là một tuần. Cột vàng là tuần có nhiều lượt mượn nhất.'
  };
};

const chartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  interaction: { mode: 'index', intersect: false },
  plugins: {
    legend: { display: false },
    tooltip: {
      backgroundColor: '#0f172a',
      titleColor: '#e2e8f0',
      bodyColor: '#ffffff',
      titleFont: { size: 12, weight: 600 },
      bodyFont: { size: 13, weight: 700 },
      padding: 12,
      cornerRadius: 10,
      displayColors: false,
      callbacks: {
        title: (items) => tooltipLabels.value[items[0].dataIndex] || items[0].label,
        label: (item) => `${item.parsed.y} lượt mượn`
      }
    }
  },
  scales: {
    y: {
      beginAtZero: true,
      grace: '15%',
      ticks: {
        color: '#94a3b8',
        precision: 0,
        font: { size: 11, weight: 600 },
        padding: 8
      },
      grid: { color: '#eef2f6' },
      border: { display: false }
    },
    x: {
      ticks: {
        color: '#64748b',
        maxRotation: 0,
        autoSkip: true,
        maxTicksLimit: 8,
        font: { size: 11, weight: 600 },
        padding: 6
      },
      grid: { display: false },
      border: { display: false }
    }
  }
};

const formatCurrency = (val) => {
  return new Intl.NumberFormat('vi-VN', { style: 'currency', currency: 'VND' }).format(val || 0);
};

const getRankBadgeClass = (index) => {
  if (index === 0) return 'rank-gold';
  if (index === 1) return 'rank-silver';
  if (index === 2) return 'rank-bronze';
  return 'rank-rest';
};

const resetFilter = () => {
  filter.value = {
    fromDate: lastMonth.toISOString().split('T')[0],
    toDate: today.toISOString().split('T')[0]
  };
  fetchStats();
};

const fetchStats = async () => {
  isLoading.value = true;
  try {
    let query = '';
    if (filter.value.fromDate && filter.value.toDate) {
      query = `?fromDate=${filter.value.fromDate}&toDate=${filter.value.toDate}`;
    }

    const response = await api.get(`/stats${query}`);
    const responseData = response.data?.success ? response.data.data : (response.data?.data || response.data);

    stats.value = {
      tongDocGia: responseData?.tongDocGia || 0,
      tongSach: responseData?.tongSach || 0,
      soLuotMuon: responseData?.soLuotMuon || 0,
      tongDoanhThu: responseData?.tongDoanhThu || 0,
      topSach: responseData?.topSach || [],
      chartData: responseData?.chartData || []
    };

    if (stats.value.chartData && stats.value.chartData.length > 0) {
      const startDate = parseDateKey(filter.value.fromDate || stats.value.chartData[0]._id);
      const endDate = parseDateKey(filter.value.toDate || toDateKey(new Date()));
      const dataMap = {};

      stats.value.chartData.forEach(item => {
        dataMap[item._id] = item.count;
      });

      const series = buildBorrowSeries(dataMap, startDate, endDate);
      const peak = Math.max(0, ...series.counts);
      tooltipLabels.value = series.tooltips;
      chartHint.value = series.hint;
      chartData.value = {
        labels: series.labels,
        datasets: [{
          label: 'Lượt mượn',
          data: series.counts,
          backgroundColor: series.counts.map((count) => (count > 0 && count === peak ? '#b8860b' : '#1a365d')),
          hoverBackgroundColor: series.counts.map((count) => (count > 0 && count === peak ? '#9a7020' : '#27497a')),
          borderRadius: 8,
          borderSkipped: false,
          maxBarThickness: 28,
          categoryPercentage: 0.72,
          barPercentage: 0.86
        }]
      };
    } else {
      tooltipLabels.value = [];
      chartHint.value = '';
      chartData.value = { labels: [], datasets: [] };
    }
  } catch (error) {
    console.error("Lỗi lấy thống kê:", error);
    stats.value = { tongDocGia: 0, tongSach: 0, soLuotMuon: 0, tongDoanhThu: 0, topSach: [], chartData: [] };
  } finally {
    isLoading.value = false;
  }
};

onMounted(() => {
  fetchStats();
});
</script>

<style scoped>
.stat-body {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 2px;
  padding: 1rem 1.15rem;
}
.stat-label {
  font-size: 12px;
  font-weight: 600;
  color: #64748b;
}
.stat-number {
  margin: 2px 0 0;
  font-size: 1.65rem;
  font-weight: 800;
  line-height: 1.15;
  letter-spacing: -0.03em;
}
.stat-note {
  margin-top: 4px;
  font-size: 12px;
  color: #94a3b8;
}
.chart-hint {
  margin: 0 0 12px;
  font-size: 12px;
  color: #64748b;
}
.chart-frame {
  height: 300px;
}
.rank-gold { background-color: #b8860b; color: #fff; }
.rank-silver { background-color: #8b95a3; color: #fff; }
.rank-bronze { background-color: #a98467; color: #fff; }
.rank-rest { background-color: var(--page); color: var(--text); border: 1px solid var(--border); }
</style>
