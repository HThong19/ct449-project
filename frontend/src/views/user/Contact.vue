<template>
  <div class="contact-page position-relative overflow-hidden min-vh-100 py-3">
    <div class="container position-relative z-1 py-2 py-lg-3">
      <!-- Top Section: Large Text -->
      <div class="text-center mb-4">
        <h1 class="display-5 fw-black text-dark mb-0 tracking-tight">
          Kết Nối Với <span class="text-navy">Thư viện Online</span>
        </h1>
      </div>

      <!-- Middle Section: Form in the center -->
      <div class="row mb-4 justify-content-center">
        <div class="col-lg-8 col-xl-7">
          <div class="p-3 p-md-4 rounded-3 shadow-sm bg-white border">
            <h3 class="fw-bold mb-4 text-dark text-center">Gửi Lời Nhắn</h3>
            
            <div>
              <form @submit.prevent="submitForm">
                <div class="row g-3">
                  <div class="col-md-6">
                    <div class="form-floating">
                      <input type="text" class="form-control custom-input" id="nameInput" placeholder="Họ và Tên" required>
                      <label for="nameInput"><i class="bi bi-person me-2"></i>Họ và Tên</label>
                    </div>
                  </div>
                  <div class="col-md-6">
                    <div class="form-floating">
                      <input type="email" class="form-control custom-input" id="emailInput" placeholder="Email" required>
                      <label for="emailInput"><i class="bi bi-envelope me-2"></i>Email</label>
                    </div>
                  </div>
                  <div class="col-12">
                    <div class="form-floating">
                      <input type="text" class="form-control custom-input" id="subjectInput" placeholder="Tiêu Đề" required>
                      <label for="subjectInput"><i class="bi bi-chat-square-text me-2"></i>Tiêu Đề</label>
                    </div>
                  </div>
                  <div class="col-12">
                    <div class="form-floating">
                      <textarea class="form-control custom-input" id="messageInput" placeholder="Nội Dung" style="height: 110px" required></textarea>
                      <label for="messageInput"><i class="bi bi-pencil me-2"></i>Nội Dung Lời Nhắn...</label>
                    </div>
                  </div>
                  <div class="col-12 mt-3">
                    <button type="submit" class="btn btn-primary btn-lg w-100 fw-bold shadow-sm py-2.5">
                      <i class="bi bi-send-fill me-2"></i> Gửi Tin Nhắn
                    </button>
                  </div>
                </div>
              </form>
            </div>
          </div>
        </div>
      </div>

      <!-- Bottom Section: 3 horizontal cards -->
      <div class="row g-3 justify-content-center">
        <!-- Item 1: Dia Chi -->
        <div class="col-md-4">
          <div class="d-flex align-items-center p-3 rounded-3 bg-white border shadow-sm hover-lift h-100">
            <div class="icon-circle me-4 rounded-3">
              <i class="bi bi-geo-alt-fill fs-3"></i>
            </div>
            <div>
              <h6 class="fw-bold mb-1 text-dark">Địa Chỉ</h6>
              <span class="text-muted small">123 Đường 3/2, Phường Tân An, TP. Cần Thơ</span>
            </div>
          </div>
        </div>

        <!-- Item 2: Email -->
        <div class="col-md-4">
          <div class="d-flex align-items-center p-3 rounded-3 bg-white border shadow-sm hover-lift h-100">
            <div class="icon-circle me-4 rounded-3">
              <i class="bi bi-envelope-fill fs-3"></i>
            </div>
            <div>
              <h6 class="fw-bold mb-1 text-dark">Email</h6>
              <span class="text-muted small">thuvien@online.vn</span>
            </div>
          </div>
        </div>

        <!-- Item 3: Dien Thoai -->
        <div class="col-md-4">
          <div class="d-flex align-items-center p-3 rounded-3 bg-white border shadow-sm hover-lift h-100">
            <div class="icon-circle me-4 rounded-3">
              <i class="bi bi-telephone-fill fs-3"></i>
            </div>
            <div>
              <h6 class="fw-bold mb-1 text-dark">Điện Thoại</h6>
              <span class="text-muted small">+84 123 456 789</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import Swal from 'sweetalert2';

const submitForm = () => {
    Swal.fire({
        icon: 'success',
        title: 'Đã gửi thành công!',
        text: 'Cảm ơn bạn đã liên hệ. Chúng tôi sẽ phản hồi sớm nhất có thể.',
        confirmButtonColor: '#1a365d',
        background: '#fff',
        backdrop: `rgba(0,0,0,0.4)`
    });
};
</script>

<style scoped>
.icon-circle {
  width: 50px;
  height: 50px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  background-color: var(--bs-primary-bg-subtle);
  color: var(--navy);
}

.custom-input {
  background-color: var(--page);
  border: 1px solid var(--border);
  border-radius: 8px;
}

.custom-input:focus {
  background-color: #fff;
  border-color: var(--navy);
  box-shadow: 0 0 0 0.25rem rgba(26, 54, 93, 0.15) !important;
}

.form-floating > input.custom-input.form-control {
  height: 3rem;
  padding-top: 1.15rem;
  padding-bottom: 0.25rem;
}

.form-floating > input.custom-input.form-control:focus ~ label,
.form-floating > input.custom-input.form-control:not(:placeholder-shown) ~ label {
  transform: scale(0.85) translateY(-0.6rem) translateX(0.15rem);
}

.form-floating label {
  color: var(--text-muted);
  padding-left: 1.25rem;
  padding-top: 0.8rem;
}

.form-floating > .form-control {
  padding-left: 1.25rem;
}

.fw-black {
  font-weight: 900;
}

.tracking-tight {
  letter-spacing: -0.02em;
}
</style>
