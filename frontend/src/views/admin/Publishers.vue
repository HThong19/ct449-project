<template>
  <div class="d-flex flex-column gap-4">
    
    <!-- Header Toolbar -->
    <div class="d-flex flex-wrap justify-content-between align-items-center gap-3">
      <div>
        <h4 class="fw-bold mb-1 d-flex align-items-center gap-2">
          <i class="bi bi-building text-navy"></i>
          <span>Danh Mục Nhà Xuất Bản</span>
        </h4>
        <p class="text-muted small mb-0">Quản lý các đơn vị đối tác liên kết phát hành sách</p>
      </div>

      <button class="btn btn-primary btn-sm fw-bold d-inline-flex align-items-center gap-2 px-3 py-2" @click="openModal()">
        <i class="bi bi-plus-lg fs-6"></i>
        <span>Thêm NXB Mới</span>
      </button>
    </div>

    <!-- Search Card -->
    <div class="card rounded-3 bg-white">
      <div class="card-body p-3">
        <div class="input-group">
          <span class="input-group-text bg-page text-muted">
            <i class="bi bi-search"></i>
          </span>
          <input type="text" class="form-control bg-white" v-model="searchQuery" placeholder="Nhập tên nhà xuất bản để tìm kiếm...">
          <button v-if="searchQuery" class="btn btn-outline-primary" @click="searchQuery = ''">
            <i class="bi bi-x-lg"></i>
          </button>
        </div>
      </div>
    </div>

    <!-- Publishers Table Card -->
    <div class="card rounded-3 bg-white overflow-hidden">
      <div class="table-responsive">
        <table class="table table-hover align-middle mb-0">
          <thead>
            <tr>
              <th scope="col" class="ps-4 py-3" style="width: 70px;">STT</th>
              <th scope="col" class="py-3">TÊN NHÀ XUẤT BẢN</th>
              <th scope="col" class="py-3">ĐỊA CHỈ TRỤ SỞ</th>
              <th scope="col" class="text-end pe-4 py-3">THAO TÁC</th>
            </tr>
          </thead>
          <tbody>
            <tr v-if="isLoading">
              <td colspan="4" class="text-center py-5">
                <div class="spinner-border text-navy mx-auto mb-2" style="width: 2rem; height: 2rem;"></div>
                <div class="text-muted small fw-medium">Đang nạp danh sách nhà xuất bản...</div>
              </td>
            </tr>

            <tr v-else-if="filteredPublishers.length === 0">
              <td colspan="4" class="text-center py-5 text-muted">
                <i class="bi bi-building-exclamation fs-1 d-block mb-2"></i>
                Không tìm thấy nhà xuất bản nào phù hợp.
              </td>
            </tr>

            <tr v-else v-for="(nxb, index) in filteredPublishers" :key="nxb._id">
              <td class="ps-4 py-3 font-monospace text-muted fw-semibold">
                #{{ index + 1 }}
              </td>

              <td class="py-3">
                <div class="fw-bold d-flex align-items-center gap-2">
                  <div class="rounded-2 p-1 bg-navy-subtle text-navy border d-inline-flex">
                    <i class="bi bi-building fs-6"></i>
                  </div>
                  <span>{{ nxb.tenNXB }}</span>
                </div>
              </td>

              <td class="py-3">
                <span v-if="nxb.diaChi" class="d-inline-flex align-items-center gap-2">
                  <i class="bi bi-geo-alt-fill text-muted"></i>
                  {{ nxb.diaChi }}
                </span>
                <span v-else class="text-muted fst-italic">Chưa cập nhật địa chỉ</span>
              </td>

              <td class="text-end pe-4 py-3">
                <div class="d-inline-flex align-items-center gap-1">
                  <button class="btn btn-sm btn-outline-primary px-2 py-1" @click="openModal(nxb)" title="Sửa thông tin NXB">
                    <i class="bi bi-pencil-square"></i>
                  </button>
                  <button class="btn btn-sm btn-outline-danger px-2 py-1" @click="deletePublisher(nxb._id)" title="Xóa NXB">
                    <i class="bi bi-trash3"></i>
                  </button>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- Publisher Edit / Create Modal -->
    <div class="modal fade" id="nxbModal" tabindex="-1" aria-hidden="true">
      <div class="modal-dialog modal-dialog-centered">
        <div class="modal-content rounded-3 shadow">

          <div class="modal-header py-3 px-4">
            <div class="d-flex align-items-center gap-2">
              <i class="bi bi-building text-navy fs-5"></i>
              <h5 class="modal-title fw-bold text-navy fs-6">
                {{ isEditing ? 'Chỉnh Sửa Nhà Xuất Bản' : 'Thêm Nhà Xuất Bản Mới' }}
              </h5>
            </div>
            <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
          </div>

          <div class="modal-body p-4 text-start">
            <form @submit.prevent="savePublisher" id="nxbForm">
              <div class="mb-3">
                <label class="form-label fw-semibold small mb-1">Tên Nhà Xuất Bản <span class="text-danger">*</span></label>
                <input type="text" class="form-control" v-model="formData.tenNXB" required placeholder="Ví dụ: NXB Trẻ, NXB Kim Đồng...">
              </div>
              <div>
                <label class="form-label fw-semibold small mb-1">Địa chỉ trụ sở</label>
                <textarea class="form-control" v-model="formData.diaChi" rows="3" placeholder="Nhập địa chỉ trụ sở (không bắt buộc)"></textarea>
              </div>
            </form>
          </div>

          <div class="modal-footer py-3 px-4">
            <button type="button" class="btn btn-outline-primary fw-semibold" data-bs-dismiss="modal">Hủy bỏ</button>
            <button type="submit" form="nxbForm" class="btn btn-primary fw-bold px-4" :disabled="isSaving">
              <span v-if="isSaving" class="spinner-border spinner-border-sm me-2"></span>
              {{ isEditing ? 'Cập Nhật' : 'Thêm Mới' }}
            </button>
          </div>

        </div>
      </div>
    </div>

  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';
import api from '../../services/api';
import notify from '../../utils/notify';
import { useNotificationStore } from '../../store/notification.store';
import { Modal } from 'bootstrap';

const notifStore = useNotificationStore();

const publishers = ref([]);
const searchQuery = ref('');
const isLoading = ref(true);
const isSaving = ref(false);

let modalInstance = null;
const isEditing = ref(false);
const currentId = ref(null);
const formData = ref({ tenNXB: '', diaChi: '' });

const filteredPublishers = computed(() => {
    if (!Array.isArray(publishers.value)) return [];
    if (!searchQuery.value) return publishers.value;
    
    return publishers.value.filter(nxb => 
        nxb.tenNXB && nxb.tenNXB.toLowerCase().includes(searchQuery.value.toLowerCase())
    );
});

const fetchPublishers = async () => {
    isLoading.value = true;
    try {
        const res = await api.get('/publishers');
        if (res.data && res.data.success) {
            publishers.value = res.data.data || [];
        } else {
            publishers.value = Array.isArray(res.data) ? res.data : [];
        }
    } catch (error) { 
        console.error("Lỗi fetchPublishers:", error);
        publishers.value = [];
    } finally { 
        isLoading.value = false; 
    }
};

const openModal = (nxb = null) => {
    if (nxb) {
        isEditing.value = true;
        currentId.value = nxb._id;
        formData.value = { tenNXB: nxb.tenNXB, diaChi: nxb.diaChi };
    } else {
        isEditing.value = false;
        currentId.value = null;
        formData.value = { tenNXB: '', diaChi: '' };
    }
    
    const modalElement = document.getElementById('nxbModal');
    if (!modalInstance && modalElement) modalInstance = new Modal(modalElement);
    if (modalInstance) modalInstance.show();
};

const savePublisher = async () => {
    isSaving.value = true;
    try {
        if (isEditing.value) {
            await api.put(`/publishers/${currentId.value}`, formData.value);
            notify.toastSuccess(`Đã cập nhật Nhà xuất bản: ${formData.value.tenNXB}`);
        } else {
            await api.post('/publishers', formData.value);
            notify.toastSuccess(`Đã thêm Nhà xuất bản mới: ${formData.value.tenNXB}`);
            notifStore.addNotification({
                title: 'Thêm Nhà xuất bản',
                message: `Đã bổ sung NXB "${formData.value.tenNXB}" vào hệ thống.`,
                type: 'system',
                icon: 'bi-building text-teal'
            });
        }
        if (modalInstance) modalInstance.hide();
        fetchPublishers();
    } catch (error) {
        console.error("Lỗi savePublisher:", error);
        notify.toastError('Không thể lưu thông tin NXB.');
    } finally {
        isSaving.value = false;
    }
};

const deletePublisher = async (id) => {
    const confirmed = await notify.confirm({
        title: 'Xóa Nhà xuất bản?',
        text: 'Lưu ý: Các cuốn sách thuộc NXB này sẽ cần được cập nhật lại.',
        confirmText: 'Xóa NXB',
        cancelText: 'Hủy bỏ',
        confirmButtonColor: '#dc3545'
    });

    if (confirmed) {
        try {
            await api.delete(`/publishers/${id}`);
            notify.toastSuccess('Đã xóa Nhà xuất bản khỏi danh mục.');
            fetchPublishers();
        } catch (error) { 
            console.error(error);
            notify.toastError('Không thể xóa NXB.');
        }
    }
};

onMounted(() => {
    fetchPublishers();
});
</script>
