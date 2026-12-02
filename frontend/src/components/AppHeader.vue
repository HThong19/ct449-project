<template>
  <nav class="navbar navbar-expand-lg navbar-light bg-white border-bottom shadow-sm fixed-top py-2">
    <div class="container-fluid px-4">
      <!-- Left Section: Logo Brand -->
      <router-link class="navbar-brand d-flex align-items-center fw-bold text-decoration-none" to="/" @click="closeMenu">
        <span class="brand-mark rounded-circle text-white d-flex align-items-center justify-content-center shadow-sm me-2">
          <i class="bi bi-book-half"></i>
          <span class="brand-dot"></span>
        </span>
        <span class="fw-bold tracking-tight text-navy">Thư Viện Online</span>
      </router-link>

      <!-- Hamburger Button for Mobile -->
      <button class="navbar-toggler border-0" type="button" @click="toggleMobileMenu" aria-label="Toggle navigation">
        <i class="bi bi-list fs-3"></i>
      </button>

      <!-- Navigation Links & Actions -->
      <div :class="['collapse navbar-collapse', isMobileMenuOpen ? 'show d-block mt-3 mt-lg-0' : '']" id="navbarNav">
        <!-- Nav Links centered -->
        <ul class="navbar-nav mx-auto mb-2 mb-lg-0 gap-lg-2">
          <li class="nav-item" @click="closeMenu">
            <router-link to="/books" class="nav-link app-nav-link px-3 py-2 fw-semibold" active-class="active">
              Tủ Sách
            </router-link>
          </li>
          <li class="nav-item" @click="closeMenu">
            <router-link to="/about" class="nav-link app-nav-link px-3 py-2 fw-semibold" active-class="active">
              Giới Thiệu
            </router-link>
          </li>
          <li class="nav-item" @click="closeMenu">
            <router-link to="/contact" class="nav-link app-nav-link px-3 py-2 fw-semibold" active-class="active">
              Liên Hệ
            </router-link>
          </li>
        </ul>

        <!-- Actions (Cart & Profile Dropdown / Login) -->
        <ul class="navbar-nav align-items-center gap-2">
          <!-- Cart button -->
          <li class="nav-item position-relative" @click="closeMenu">
            <router-link to="/cart" class="btn btn-light rounded-circle p-2 d-flex align-items-center justify-content-center position-relative border app-cart" style="width: 38px; height: 38px;" active-class="active">
              <i class="bi bi-cart3 fs-5"></i>
              <span v-if="cartStore.totalItems > 0" class="position-absolute top-0 start-100 translate-middle badge rounded-pill bg-danger border border-white" style="font-size: 9px; padding: 4px 6px;">
                {{ cartStore.totalItems }}
              </span>
            </router-link>
          </li>

          <!-- Profile Dropdown -->
          <li class="nav-item dropdown position-relative user-dropdown" v-if="authStore.isAuthenticated">
            <a class="nav-link dropdown-toggle d-flex align-items-center gap-2 border app-account bg-white py-1 px-2 text-dark" href="#" @click.prevent="toggleDropdown" role="button">
              <div class="rounded-circle text-white d-flex align-items-center justify-content-center fw-bold shadow-sm overflow-hidden app-avatar" style="width: 28px; height: 28px; font-size: 12px;">
                <img v-if="authStore.user?.hinhAnh" :src="userAvatar" class="w-100 h-100" style="width: 100%; height: 100%; object-fit: cover;" @error="handleImageError" alt="Avatar">
                <span v-else>{{ userInitials }}</span>
              </div>
              <span class="small fw-semibold">{{ authStore.user?.ten || authStore.user?.hoTenNV }}</span>
            </a>

            <!-- User Info Dropdown Card -->
            <ul v-if="isDropdownOpen" class="dropdown-menu dropdown-menu-end show shadow-lg border p-3 mt-2 position-absolute" style="min-width: 240px; right: 0; z-index: 1050;">
              <li class="d-flex align-items-center gap-2 pb-3 mb-2 border-bottom">
                <div class="rounded-circle text-white d-flex align-items-center justify-content-center fw-bold shadow-sm overflow-hidden app-avatar" style="width: 36px; height: 36px;">
                  <img v-if="authStore.user?.hinhAnh" :src="userAvatar" class="w-100 h-100" style="object-fit: cover; width: 100%; height: 100%;" @error="handleImageError" alt="Avatar">
                  <span v-else>{{ userInitials }}</span>
                </div>
                <div class="overflow-hidden text-start">
                  <h6 class="mb-0 text-sm fw-bold text-dark text-truncate" style="max-width: 150px;">{{ authStore.user?.ten || authStore.user?.hoTenNV }}</h6>
                  <span class="text-muted" style="font-size: 11px;">{{ authStore.user?.soDienThoai || 'Độc giả' }}</span>
                </div>
              </li>

              <li v-if="!authStore.isAdmin" class="mb-2">
                <div class="d-flex align-items-center justify-content-between p-2 rounded app-reputation border">
                  <span class="small text-muted fw-semibold">Điểm uy tín:</span>
                  <span class="badge bg-success-subtle text-success border border-success-subtle rounded-pill d-flex align-items-center gap-1 shadow-sm">
                    <i class="bi bi-star-fill text-warning"></i>{{ authStore.user?.diemUyTin || 100 }}
                  </span>
                </div>
              </li>

              <li @click="closeMenu">
                <router-link :to="authStore.isAdmin ? '/admin/profile' : '/profile'" class="dropdown-item d-flex align-items-center gap-2 py-2 rounded text-secondary">
                  <i class="bi bi-person-vcard text-navy fs-6"></i><span>Hồ sơ cá nhân</span>
                </router-link>
              </li>

              <li v-if="!authStore.isAdmin" @click="closeMenu">
                <router-link to="/history" class="dropdown-item d-flex align-items-center gap-2 py-2 rounded text-secondary">
                  <i class="bi bi-clock-history text-navy fs-6"></i><span>Lịch sử mượn trả</span>
                </router-link>
              </li>

              <li v-if="authStore.isAdmin" @click="closeMenu">
                <router-link to="/admin" class="dropdown-item d-flex align-items-center gap-2 py-2 rounded text-navy fw-bold bg-light">
                  <i class="bi bi-shield-lock-fill text-navy fs-6"></i><span>Trang quản trị</span>
                </router-link>
              </li>

              <li class="dropdown-divider my-2"></li>
              <li>
                <button @click.stop="handleLogout" class="dropdown-item d-flex align-items-center gap-2 py-2 rounded text-danger border-0 bg-transparent text-start w-100 cursor-pointer">
                  <i class="bi bi-box-arrow-right fs-6"></i><span>Đăng xuất</span>
                </button>
              </li>
            </ul>
          </li>

          <!-- Login Button -->
          <li v-else @click="closeMenu" class="nav-item">
            <router-link to="/login" class="btn btn-primary fw-bold px-4 py-2">
              Đăng nhập
            </router-link>
          </li>
        </ul>
      </div>
    </div>
  </nav>
</template>

<script setup>
import { computed, onMounted, onUnmounted, ref } from 'vue';
import { useRouter } from 'vue-router';
import { useAuthStore } from '../store/auth.store';
import { useCartStore } from '../store/cart.store';
import { useNotificationStore } from '../store/notification.store';
import notify from '../utils/notify';

const router = useRouter();
const authStore = useAuthStore();
const cartStore = useCartStore();
const notifStore = useNotificationStore();

// --- STATE MANAGEMENT ---
const isDropdownOpen = ref(false);
const isMobileMenuOpen = ref(false);
const isNotifOpen = ref(false);

const toggleDropdown = () => {
    isDropdownOpen.value = !isDropdownOpen.value;
};

const toggleMobileMenu = () => {
    isMobileMenuOpen.value = !isMobileMenuOpen.value;
};

const closeMenu = () => {
    isDropdownOpen.value = false;
    isMobileMenuOpen.value = false;
    isNotifOpen.value = false;
};

// Close dropdown on click outside
const handleClickOutside = (e) => {
    if (!e.target.closest('.user-dropdown')) {
        isDropdownOpen.value = false;
    }
    if (!e.target.closest('.notif-dropdown')) {
        isNotifOpen.value = false;
    }
};

onMounted(() => {
    document.addEventListener('click', handleClickOutside);
});

onUnmounted(() => {
    document.removeEventListener('click', handleClickOutside);
});

// --- PROFILE HELPERS ---
const userInitials = computed(() => {
    const name = authStore.user?.ten || authStore.user?.hoTenNV || 'U';
    const words = name.split(' ');
    return words[words.length - 1].charAt(0).toUpperCase();
});

const userAvatar = computed(() => {
    const path = authStore.user?.hinhAnh;
    if (!path) return '';
    if (path.startsWith('http') || path.startsWith('data:')) return path;
    const baseUrl = 'http://localhost:3000';
    return path.startsWith('/') ? `${baseUrl}${path}` : `${baseUrl}/${path}`;
});

const handleImageError = (e) => {
    e.target.style.display = 'none';
};

// --- LOGOUT HANDLER ---
const handleLogout = async () => {
    const isConfirmed = await notify.confirm({
        title: 'Đăng xuất tài khoản?',
        text: 'Bạn có chắc chắn muốn đăng xuất?',
        confirmText: 'Đăng xuất',
        cancelText: 'Quay lại',
        icon: null
    });
    if (isConfirmed) {
        closeMenu();
        authStore.logout();
        cartStore.clearCart();
        router.push('/login');
    }
};
</script>

<style scoped>
.brand-mark {
  position: relative;
  width: 32px;
  height: 32px;
  background-color: var(--navy);
}
.brand-dot {
  position: absolute;
  top: -1px;
  right: -1px;
  width: 8px;
  height: 8px;
  background-color: var(--gold);
  border: 2px solid #fff;
  border-radius: 50%;
}
.app-nav-link {
  color: var(--text-muted);
  border-radius: 8px;
}
.app-nav-link:hover,
.app-nav-link.active {
  color: var(--navy);
  background-color: var(--bs-primary-bg-subtle);
}
.app-nav-link.active {
  font-weight: 700;
}
.app-account {
  border-radius: 8px;
}
.app-avatar {
  background-color: var(--navy);
}
.app-cart.active {
  color: var(--navy);
  border-color: var(--navy);
  background-color: var(--bs-primary-bg-subtle);
}
.app-reputation {
  background-color: var(--bs-primary-bg-subtle);
}

@media (min-width: 992px) {
  .navbar.fixed-top {
    width: 80% !important;
    left: 50% !important;
    right: auto !important;
    transform: translateX(-50%);
    top: 15px;
    border-radius: 8px;
    border: 1px solid rgba(0, 0, 0, 0.08) !important;
    padding-left: 20px !important;
    padding-right: 20px !important;
  }
}
</style>
