<template>
  <div class="row justify-content-center">
    <div class="col-12 col-lg-10 col-xl-9">

      <div class="card rounded-3 bg-white overflow-hidden">

        <div class="card-header bg-white border-bottom py-3 px-4 d-flex align-items-center gap-2">
          <div class="rounded-2 p-2 bg-navy-subtle text-navy d-flex align-items-center justify-content-center">
            <i class="bi bi-gear-fill fs-5"></i>
          </div>
          <h5 class="fw-bold text-navy mb-0 fs-6">Cài Đặt Tham Số Quy Định Thư Viện</h5>
        </div>

        <div class="card-body p-4 text-start">
          <form v-if="!isLoading" class="row g-3" @submit.prevent="saveSettings">
            <div class="col-md-4">
              <div class="p-3 rounded-3 bg-page border h-100 d-flex flex-column justify-content-between">
                <label class="form-label fw-semibold mb-2 d-flex align-items-center gap-2">
                  <i class="bi bi-calendar-check text-navy"></i>
                  <span>Thời Gian Mượn Tối Đa</span>
                </label>
                <div class="input-group mt-auto">
                  <input type="number" class="form-control bg-white font-monospace fw-bold" v-model="settings.soNgayMuonToiDa" min="1">
                  <span class="input-group-text bg-page fw-semibold">Ngày</span>
                </div>
              </div>
            </div>

            <div class="col-md-4">
              <div class="p-3 rounded-3 bg-page border h-100 d-flex flex-column justify-content-between">
                <label class="form-label fw-semibold mb-2 d-flex align-items-center gap-2">
                  <i class="bi bi-book text-navy"></i>
                  <span>Giới Hạn Sách Mượn</span>
                </label>
                <div class="input-group mt-auto">
                  <input type="number" class="form-control bg-white font-monospace fw-bold" v-model="settings.soSachMuonToiDa" min="1">
                  <span class="input-group-text bg-page fw-semibold">Cuốn</span>
                </div>
              </div>
            </div>

            <div class="col-md-4">
              <div class="p-3 rounded-3 bg-page border h-100 d-flex flex-column justify-content-between">
                <label class="form-label fw-semibold mb-2 d-flex align-items-center gap-2">
                  <i class="bi bi-cash-stack text-navy"></i>
                  <span>Phí Phạt Trễ Hạn</span>
                </label>
                <div class="input-group mt-auto">
                  <input type="number" class="form-control bg-white font-monospace fw-bold" v-model="settings.phiPhatTrenNgay" min="0" step="1000">
                  <span class="input-group-text bg-page fw-semibold">đ / ngày</span>
                </div>
              </div>
            </div>

          </form>

          <div v-else class="text-center py-5">
            <div class="spinner-border text-navy mx-auto mb-2" style="width: 2rem; height: 2rem;" role="status"></div>
            <div class="text-muted small fw-medium">Đang tải tham số cài đặt...</div>
          </div>
        </div>

        <div class="card-footer bg-white border-top py-3 px-4 d-flex justify-content-end align-items-center gap-2">
          <button class="btn btn-outline-primary btn-sm fw-semibold" @click="fetchSettings">
            <i class="bi bi-arrow-clockwise me-1"></i> Tải lại
          </button>
          <button class="btn btn-primary btn-sm fw-bold px-3" @click="saveSettings" :disabled="isSaving">
            <span v-if="isSaving" class="spinner-border spinner-border-sm me-1"></span>
            <i v-else class="bi bi-check2-circle me-1"></i> Lưu Quy Định
          </button>
        </div>

      </div>

    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import api from '../../services/api';
import notify from '../../utils/notify';
import { useNotificationStore } from '../../store/notification.store';

const notifStore = useNotificationStore();
const isSaving = ref(false);

const settings = ref({
    soNgayMuonToiDa: 14,
    phiPhatTrenNgay: 5000,
    soSachMuonToiDa: 5
});

const isLoading = ref(true);

const fetchSettings = async () => {
    isLoading.value = true;
    try {
        const response = await api.get('/settings');
        if (response.data && response.data.success) {
            if (response.data.data) {
                settings.value = response.data.data;
            }
        } else if (response.data) {
            settings.value = response.data;
        }
    } catch (error) {
        console.error("Lỗi lấy cài đặt:", error);
    } finally {
        isLoading.value = false;
    }
};

const saveSettings = async () => {
    isSaving.value = true;
    try {
        await api.post('/settings', settings.value);
        notify.toastSuccess('Đã cập nhật quy định mượn trả thành công!');
        
        notifStore.addNotification({
            title: 'Cập nhật quy định thư viện',
            message: `Quy định mới: ${settings.value.soNgayMuonToiDa} ngày mượn, phạt ${settings.value.phiPhatTrenNgay.toLocaleString()}đ/ngày, tối đa ${settings.value.soSachMuonToiDa} cuốn.`,
            type: 'system',
            icon: 'bi-gear-fill text-teal'
        });
    } catch (error) {
        console.error("Lỗi lưu cài đặt:", error);
        notify.toastError('Không thể lưu tham số quy định.');
    } finally {
        isSaving.value = false;
    }
};

onMounted(() => {
    fetchSettings();
});
</script>
