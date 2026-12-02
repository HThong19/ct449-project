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
          <div class="card-body p-4 d-flex align-items-center justify-content-between">
            <div>
              <span class="text-muted fw-semibold" style="font-size: 13px;">Tổng Độc Giả</span>
              <h3 class="fw-bold mb-1 mt-1">{{ stats.tongDocGia }}</h3>
              <div class="d-flex align-items-center gap-1 text-muted small">
                <i class="bi bi-check-circle-fill"></i> Thành viên hệ thống
              </div>
            </div>
            <div class="rounded-3 bg-navy-subtle text-navy d-flex align-items-center justify-content-center flex-shrink-0" style="width: 52px; height: 52px;">
              <i class="bi bi-people-fill fs-3"></i>
            </div>
          </div>
        </div>
      </div>

      <div class="col-12 col-sm-6 col-xl-3">
        <div class="card rounded-3 bg-white h-100">
          <div class="card-body p-4 d-flex align-items-center justify-content-between">
            <div>
              <span class="text-muted fw-semibold" style="font-size: 13px;">Sách Trong Kho</span>
              <h3 class="fw-bold mb-1 mt-1">{{ stats.tongSach }}</h3>
              <div class="d-flex align-items-center gap-1 text-muted small">
                <i class="bi bi-journal-check"></i> Số lượng sách sẵn sàng
              </div>
            </div>
            <div class="rounded-3 bg-navy-subtle text-navy d-flex align-items-center justify-content-center flex-shrink-0" style="width: 52px; height: 52px;">
              <i class="bi bi-book-fill fs-3"></i>
            </div>
          </div>
        </div>
      </div>

      <div class="col-12 col-sm-6 col-xl-3">
        <div class="card rounded-3 bg-white h-100">
          <div class="card-body p-4 d-flex align-items-center justify-content-between">
            <div>
              <span class="text-muted fw-semibold" style="font-size: 13px;">Lượt Mượn (Kỳ Này)</span>
              <h3 class="fw-bold mb-1 mt-1">{{ stats.soLuotMuon }}</h3>
              <div class="d-flex align-items-center gap-1 text-muted small">
                <i class="bi bi-arrow-repeat"></i> Phiếu lưu hành
              </div>
            </div>
            <div class="rounded-3 bg-navy-subtle text-navy d-flex align-items-center justify-content-center flex-shrink-0" style="width: 52px; height: 52px;">
              <i class="bi bi-bookmark-star-fill fs-3"></i>
            </div>
          </div>
        </div>
      </div>

      <div class="col-12 col-sm-6 col-xl-3">
        <div class="card rounded-3 bg-white h-100">
          <div class="card-body p-4 d-flex align-items-center justify-content-between">
            <div>
              <span class="text-muted fw-semibold" style="font-size: 13px;">Doanh Thu Phạt Trễ</span>
              <h3 class="fw-bold mb-1 mt-1 text-gold">{{ formatCurrency(stats.tongDoanhThu) }}</h3>
              <div class="d-flex align-items-center gap-1 text-muted small">
                <i class="bi bi-shield-check"></i> Tiền phạt trễ hạn
              </div>
            </div>
            <div class="rounded-3 bg-gold-subtle text-gold d-flex align-items-center justify-content-center flex-shrink-0" style="width: 52px; height: 52px;">
              <i class="bi bi-cash-stack fs-3"></i>
            </div>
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
          <div class="card-body p-4">
            <Bar v-if="chartData.labels?.length > 0" :data="chartData" :options="chartOptions" style="max-height: 280px;" />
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
const chartOptions = ref({
  responsive: true,
  maintainAspectRatio: false,
  plugins: { legend: { display: false } },
  scales: {
    y: {
      beginAtZero: true,
      ticks: { stepSize: 1, color: '#5c6773' },
      grid: { color: '#e2e8f0' }
    },
    x: {
      ticks: { color: '#5c6773' },
      grid: { display: false }
    }
  }
});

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
      const startDateStr = filter.value.fromDate || stats.value.chartData[0]._id;
      const endDateStr = filter.value.toDate || new Date().toISOString().split('T')[0];

      const startDate = new Date(startDateStr);
      const endDate = new Date(endDateStr);

      const allDates = [];
      const dataMap = {};

      stats.value.chartData.forEach(item => {
        dataMap[item._id] = item.count;
      });

      for (let d = new Date(startDate); d <= endDate; d.setDate(d.getDate() + 1)) {
        const dateStr = d.toISOString().split('T')[0];
        allDates.push(dateStr);
      }

      chartData.value = {
        labels: allDates,
        datasets: [{
          label: 'Số lượt mượn',
          backgroundColor: '#1a365d',
          borderRadius: 4,
          data: allDates.map(date => dataMap[date] || 0)
        }]
      };
    } else {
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
.rank-gold { background-color: #b8860b; color: #fff; }
.rank-silver { background-color: #8b95a3; color: #fff; }
.rank-bronze { background-color: #a98467; color: #fff; }
.rank-rest { background-color: var(--page); color: var(--text); border: 1px solid var(--border); }
</style>
