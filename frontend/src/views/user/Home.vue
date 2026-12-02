<template>
  <div class="home-page pb-5">
    <!-- LARGE SCREEN-WIDE HERO BANNER -->
    <div class="row align-items-center text-white rounded-3 p-5 shadow-sm overflow-hidden position-relative mb-5 hero-banner" :style="{ '--banner-image': `url(${bannerBooks})` }">
      <div class="col-12 position-relative" style="z-index: 2;">
        <span v-if="authStore.isAuthenticated" class="badge bg-white bg-opacity-10 text-white border border-white border-opacity-25 px-3 py-2 mb-4 d-inline-flex align-items-center gap-2">
          <span class="spinner-grow spinner-grow-sm" style="width: 8px; height: 8px;" role="status"></span>
          Chào mừng trở lại, {{ authStore.user?.ten || authStore.user?.hoTenNV }}! 👋
        </span>
        <span v-else class="badge bg-white bg-opacity-10 text-white border border-white border-opacity-25 px-3 py-2 mb-4 d-inline-flex align-items-center gap-2">
          <i class="bi bi-stars"></i> Thư Viện Thế Hệ Mới
        </span>

        <h1 class="display-4 fw-black text-white mb-3">
          MỞ CỬA TRI THỨC
        </h1>
        <p class="lead text-light opacity-75 mb-4" style="max-width: 550px; font-size: 15px; line-height: 1.6;">
          Hệ thống quản lý mượn sách trực tuyến hiện đại, giúp tra cứu đầu sách nhanh chóng, theo dõi thời hạn mượn trả chính xác và tối ưu hóa quy trình vận hành thư viện.
        </p>

        <div class="d-flex gap-3">
          <button @click="goToCatalog" class="btn btn-light text-navy px-4 py-3 fw-bold shadow-sm d-flex align-items-center gap-2" style="font-size: 13px;">
            Khám Phá Ngay <i class="bi bi-arrow-right"></i>
          </button>
          <router-link v-if="authStore.isAuthenticated" to="/history" class="btn btn-outline-light px-4 py-3 fw-bold d-flex align-items-center gap-2" style="font-size: 13px;">
            <i class="bi bi-clock-history"></i> Lịch sử mượn
          </router-link>
        </div>
      </div>
    </div>

    <!-- MAIN UPDATES SECTION -->
    <div class="mb-5">
      <div class="d-flex justify-content-between align-items-end mb-4 border-bottom pb-2">
        <h4 class="fw-bold text-dark border-start border-4 border-navy ps-3 mb-0 d-flex align-items-center gap-2" style="font-size: 24px;">
          Các sách mới
        </h4>
        <router-link to="/books" class="text-navy small fw-bold text-decoration-none d-flex align-items-center" style="font-size: 16px;">
          Xem tất cả <i class="bi bi-arrow-right ms-1"></i>
        </router-link>
      </div>

      <div v-if="isLoading" class="text-center py-5">
        <div class="spinner-border text-navy" role="status">
          <span class="visually-hidden">Loading...</span>
        </div>
        <p class="mt-3 text-muted small fw-semibold">Đang tải dữ liệu thư viện...</p>
      </div>

      <div v-else-if="recentBooks.length === 0" class="text-center py-5 text-muted small border border-dashed rounded-4 bg-light">
        Chưa có sách nào khả dụng trong hệ thống.
      </div>

      <div v-else class="row row-cols-2 row-cols-sm-3 row-cols-md-4 row-cols-lg-5 g-4">
        <div v-for="book in recentBooks" :key="book._id" class="col">
          <div class="card h-100 border shadow-sm overflow-hidden position-relative hover-lift cursor-pointer bg-white" @click="$router.push(`/books/${book._id}`)">
            <!-- Book Cover Frame with Overlay on Hover -->
            <div class="d-flex align-items-center justify-content-center p-3 bg-light position-relative text-center overflow-hidden" style="height: 220px;">
              <img :src="getImageUrl(book.hinhAnh)" class="img-fluid rounded shadow-sm hover-zoom" :alt="book.tenSach" @error="handleImageError" style="height: 100%; object-fit: contain; transition: transform 0.3s ease;">
              
              <!-- Image Hover Overlay -->
              <div class="book-card-overlay position-absolute top-0 start-0 w-100 h-100 d-flex align-items-center justify-content-center" style="background: rgba(15, 23, 42, 0.65); opacity: 0; transition: opacity 0.3s ease;">
                <span class="btn btn-light btn-sm fw-bold text-navy px-3 py-2 shadow d-flex align-items-center gap-1.5" style="font-size: 11px;">
                  <i class="bi bi-eye-fill"></i> Chi Tiết
                </span>
              </div>

              <!-- Status badge -->
              <div class="position-absolute" style="top: 10px; right: 10px; z-index: 10;">
                <span v-if="book.soQuyenHienTai > 0" class="badge bg-success-subtle text-success border border-success-subtle px-2 py-1 rounded shadow-sm" style="font-size: 10px;">
                  Còn sách
                </span>
                <span v-else class="badge bg-danger-subtle text-danger border border-danger-subtle px-2 py-1 rounded shadow-sm" style="font-size: 10px;">
                  Hết sách
                </span>
              </div>
            </div>

            <!-- Info details -->
            <div class="card-body p-3 text-start d-flex flex-column justify-content-between">
              <div>
                <h6 class="card-title fw-bold text-dark mb-1 text-truncate hover-text-navy" :title="book.tenSach" style="font-size: 13px;">{{ book.tenSach }}</h6>
                <div class="text-muted small mb-3 text-truncate" style="font-size: 11px;">{{ book.tacGia }}</div>
              </div>
              <div class="pt-2 border-top d-flex align-items-center justify-content-between">
                <span class="badge price-badge fw-bold px-2 py-1">{{ formatPrice(book.donGia) }}đ</span>
                <span class="small text-muted" style="font-size: 10px;">{{ book.namXuatBan }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import { useRouter } from 'vue-router';
import { useAuthStore } from '../../store/auth.store';
import api from '../../services/api';
import bannerBooks from '../../assets/banner-books.jpg';

const router = useRouter();
const authStore = useAuthStore();

const recentBooks = ref([]);
const isLoading = ref(true);

const fetchRecentBooks = async () => {
    isLoading.value = true;
    try {
        const res = await api.get('/books', { params: { limit: 5 } });
        const allBooks = res.data?.data?.books || res.data?.data || res.data || [];
        recentBooks.value = Array.isArray(allBooks) ? allBooks.slice(0, 5) : [];
    } catch (error) {
        console.error("Lỗi Home:", error);
        recentBooks.value = [];
    } finally {
        isLoading.value = false;
    }
};

const formatPrice = (val) => {
    if (!val) return '0';
    return val.toLocaleString('vi-VN');
};

const goToCatalog = () => {
    router.push('/books');
};

const defaultImage = 'data:image/svg+xml;charset=UTF-8,%3Csvg%20width%3D%2250%22%20height%3D%2270%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20viewBox%3D%220%200%2050%2070%22%20preserveAspectRatio%3D%22none%22%3E%3Crect%20width%3D%2250%22%20height%3D%2270%22%20fill%3D%22%23eeeeee%22%2F%3E%3Ctext%20text-anchor%3D%22middle%22%20x%3D%2225%22%20y%3D%2238%22%20style%3D%22fill%3A%23aaaaaa%3Bfont-weight%3Abold%3Bfont-size%3A10px%3Bfont-family%3AArial%2CHelvetica%2Csans-serif%22%3ENo%20Image%3C%2Ftext%3E%3C%2Fsvg%3E';

const getImageUrl = (path) => {
    if (!path) return defaultImage;
    if (path.startsWith('http') || path.startsWith('data:')) return path;
    const baseUrl = 'http://localhost:3000';
    return path.startsWith('/') ? `${baseUrl}${path}` : `${baseUrl}/${path}`;
};

const handleImageError = (e) => {
    e.target.src = defaultImage;
    e.target.onerror = null; 
};

onMounted(() => {
    fetchRecentBooks();
});
</script>

<style scoped>
.hero-banner {
  background-color: var(--navy);
  background-image:
    linear-gradient(90deg, rgba(8, 18, 40, 0.82) 0%, rgba(8, 18, 40, 0.58) 46%, rgba(8, 18, 40, 0.28) 100%),
    var(--banner-image);
  background-size: cover;
  background-position: center;
}
.hover-text-navy:hover {
  color: var(--navy) !important;
}
.card:hover .book-card-overlay {
  opacity: 1 !important;
}
.card:hover .hover-zoom {
  transform: scale(1.05);
}
.fw-black {
  font-weight: 900;
}
.price-badge {
  background-color: var(--bs-primary-bg-subtle);
  color: var(--navy);
  font-size: 11px;
}
</style>
