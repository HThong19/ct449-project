<template>
  <div class="about-page">
    <div class="container py-4">
      <div class="text-center mb-5">
        <h1 class="display-5 fw-black text-dark mb-3 tracking-tight">
          Về <span class="text-navy">Thư Viện Online</span>
        </h1>
        <div class="heading-line mx-auto mt-3"></div>
      </div>
      <div class="row g-4 mb-5 pb-4">
        <div class="col-md-6">
          <div class="h-100 p-5 rounded-3 shadow-sm border bg-white hover-lift">
            <div class="d-flex align-items-center mb-4">
              <div class="icon-circle me-3">
                <i class="bi bi-compass-fill fs-3"></i>
              </div>
              <h3 class="fw-bold mb-0 text-dark">Sứ Mệnh Của Chúng Tôi</h3>
            </div>
            <p class="text-muted fs-5 lh-lg mb-0" style="text-align: justify;">
              Thư Viện Online được thành lập với mục tiêu mang tri thức đến gần hơn với mọi người. Chúng tôi tin rằng mỗi cuốn sách là một cánh cửa mở ra thế giới mới, và việc tiếp cận những cánh cửa này cần phải dễ dàng, thuận tiện cho tất cả độc giả.
            </p>
          </div>
        </div>

        <div class="col-md-6">
          <div class="h-100 p-5 rounded-3 shadow-sm border bg-white hover-lift">
            <div class="d-flex align-items-center mb-4">
              <div class="icon-circle me-3">
                <i class="bi bi-eye-fill fs-3"></i>
              </div>
              <h3 class="fw-bold mb-0 text-dark">Tầm Nhìn Phát Triển</h3>
            </div>
            <p class="text-muted fs-5 lh-lg mb-0" style="text-align: justify;">
              Trở thành nền tảng thư viện số hàng đầu, kiến tạo một hệ sinh thái học tập hiện đại và thông minh. Nơi kết nối hàng triệu tâm hồn yêu sách, đồng thời nuôi dưỡng tinh thần tự học, tự nghiên cứu sáng tạo suốt đời trong cộng đồng.
            </p>
          </div>
        </div>
      </div>

      <!-- Section 2: Core Values -->
      <div class="mb-5 pb-4">
        <div class="text-center mb-5">
          <h2 class="fw-bolder text-navy display-6">Giá Trị Cốt Lõi</h2>
          <div class="heading-line mx-auto"></div>
        </div>
        <div class="row g-4">
          <!-- Value 1 -->
          <div class="col-lg-4">
            <div class="h-100 p-4 rounded-3 bg-white border shadow-sm text-center hover-lift">
              <div class="icon-circle-lg mx-auto mb-4 rounded-circle">
                <i class="bi bi-journal-bookmark-fill fs-2"></i>
              </div>
              <h4 class="fw-bold text-dark mb-3">Đa Dạng & Chất Lượng</h4>
            </div>
          </div>

          <!-- Value 2 -->
          <div class="col-lg-4">
            <div class="h-100 p-4 rounded-3 bg-white border shadow-sm text-center hover-lift">
              <div class="icon-circle-lg mx-auto mb-4 rounded-circle">
                <i class="bi bi-arrow-left-right fs-2"></i>
              </div>
              <h4 class="fw-bold text-dark mb-3">Tối Ưu & Nhanh Chóng</h4>
            </div>
          </div>

          <!-- Value 3 -->
          <div class="col-lg-4">
            <div class="h-100 p-4 rounded-3 bg-white border shadow-sm text-center hover-lift">
              <div class="icon-circle-lg mx-auto mb-4 rounded-circle">
                <i class="bi bi-people-fill fs-2"></i>
              </div>
              <h4 class="fw-bold text-dark mb-3">Văn Minh & Kết Nối</h4>
            </div>
          </div>
        </div>
      </div>

      <!-- Section 3: Commitment Card -->
      <div class="p-5 rounded-3 shadow-sm border text-center bg-white">
        <div class="max-w-700 mx-auto">
          <i class="bi bi-patch-check-fill text-navy display-5 mb-3 d-inline-block"></i>
          <h3 class="fw-bold text-dark mb-3">Cam Kết Của Chúng Tôi</h3>
          <p class="text-muted fs-5 lh-lg mb-4">
            Chúng tôi cam kết không ngừng đổi mới công nghệ, nâng cao chất lượng dịch vụ và cập nhật tài nguyên tri thức phong phú nhất để đồng hành cùng bạn trên con đường chinh phục đỉnh cao tri thức mới.
          </p>
          <router-link to="/books" class="btn btn-primary btn-lg px-5 py-3 fw-bold shadow-sm">
            <i class="bi bi-journal-richtext me-2"></i>Khám Phá Thư Viện Ngay
          </router-link>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.max-w-700 { max-width: 700px; margin-left: auto; margin-right: auto; }

.icon-circle,
.icon-circle-lg {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  background-color: var(--bs-primary-bg-subtle);
  color: var(--navy);
}
.icon-circle {
  width: 54px;
  height: 54px;
  border-radius: 8px;
}
.icon-circle-lg {
  width: 76px;
  height: 76px;
}

.heading-line {
  width: 60px;
  height: 4px;
  background: var(--navy);
  border-radius: 2px;
  margin-top: 15px;
}

.fw-black {
  font-weight: 900;
}
</style>
