<template>
  <article class="about">
    <header>
      <h1>Giới thiệu</h1>
      <p>
        Thư Viện Online dùng để tra cứu sách và gửi phiếu mượn.
        Độc giả đăng ký bằng số điện thoại, chọn sách còn bản, rồi xem hạn trả trong lịch sử mượn.
        Thủ thư duyệt phiếu trước khi sách được tính là đang mượn.
      </p>
    </header>

    <section class="panel" aria-label="Quy định đang áp dụng">
      <h2>Quy định đang áp dụng</h2>
      <dl>
        <div>
          <dt>Số sách cùng lúc</dt>
          <dd>{{ settings.soSachMuonToiDa }} cuốn</dd>
        </div>
        <div>
          <dt>Thời hạn mỗi lượt</dt>
          <dd>{{ settings.soNgayMuonToiDa }} ngày</dd>
        </div>
        <div>
          <dt>Gia hạn</dt>
          <dd>1 lần</dd>
        </div>
        <div>
          <dt>Phí trễ hạn</dt>
          <dd>{{ formatFee(settings.phiPhatTrenNgay) }}</dd>
        </div>
      </dl>
      <p>
        Xin gia hạn trước ngày hết hạn; sách đã trễ thì không gia hạn được.
        Còn phiếu phạt chưa đóng, hoặc đang giữ sách quá hạn, thì chưa gửi phiếu mới.
        Điểm uy tín dưới 50 sẽ tạm khóa quyền mượn.
      </p>
    </section>

    <section class="flow">
      <h2>Khi mượn một cuốn</h2>
      <ol>
        <li>
          <div>
            <strong>Tìm trong tủ sách</strong>
            <span>Gõ tên sách hoặc lọc theo nhà xuất bản. Chỉ sách còn bản mới thêm được vào phiếu.</span>
          </div>
        </li>
        <li>
          <div>
            <strong>Gửi phiếu mượn</strong>
            <span>Phiếu ở trạng thái chờ duyệt cho đến khi thủ thư xác nhận. Hạn trả tính từ lúc được duyệt.</span>
          </div>
        </li>
        <li>
          <div>
            <strong>Theo dõi trong lịch sử</strong>
            <span>Xem sách đang mượn, ngày hết hạn và khoản phạt nếu trả trễ.</span>
          </div>
        </li>
        <li>
          <div>
            <strong>Trả hoặc xin gia hạn</strong>
            <span>Gia hạn thêm một khoảng bằng thời hạn mượn, và chỉ một lần cho mỗi phiếu.</span>
          </div>
        </li>
      </ol>
    </section>

    <router-link to="/books" class="btn btn-primary">Xem tủ sách</router-link>
  </article>
</template>

<script setup>
import { onMounted, ref } from 'vue';
import api from '../../services/api';

const settings = ref({
  soNgayMuonToiDa: 14,
  phiPhatTrenNgay: 5000,
  soSachMuonToiDa: 5
});

const formatFee = (value) => `${Number(value || 0).toLocaleString('vi-VN')}đ/ngày`;

onMounted(async () => {
  try {
    const res = await api.get('/settings');
    const data = res.data?.data || res.data;
    if (data) settings.value = { ...settings.value, ...data };
  } catch {
    // Giữ số mặc định của hệ thống khi chưa tải được quy định.
  }
});
</script>

<style scoped>
.about {
  max-width: 720px;
  margin: 12px auto 28px;
  text-align: left;
}

h1 {
  font-size: 1.85rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin-bottom: 12px;
}

header p,
.panel p,
.flow span {
  color: var(--text-muted);
  line-height: 1.65;
}

header p {
  font-size: 1.05rem;
  margin: 0;
}

h2 {
  font-size: 1.05rem;
  font-weight: 700;
  margin-bottom: 14px;
}

.panel,
.flow {
  margin-top: 36px;
}

.panel {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 20px 22px 16px;
}

dl {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 16px 12px;
  margin: 0;
}

dt {
  font-size: 0.8rem;
  color: var(--text-muted);
  margin-bottom: 4px;
}

dd {
  margin: 0;
  font-size: 1.2rem;
  font-weight: 700;
  letter-spacing: -0.02em;
}

.panel p {
  margin: 16px 0 0;
  padding-top: 14px;
  border-top: 1px solid var(--border);
  font-size: 0.92rem;
}

ol {
  list-style: none;
  counter-reset: step;
  margin: 0;
  padding: 0;
  border-top: 1px solid var(--border);
}

li {
  display: grid;
  grid-template-columns: 1.75rem 1fr;
  gap: 8px 12px;
  padding: 14px 0;
  border-bottom: 1px solid var(--border);
}

li::before {
  content: counter(step, decimal-leading-zero);
  counter-increment: step;
  font-weight: 700;
  color: var(--navy);
  font-variant-numeric: tabular-nums;
  padding-top: 1px;
}

strong {
  display: block;
  font-weight: 600;
}

.flow span {
  display: block;
  margin-top: 2px;
  font-size: 0.92rem;
}

.btn {
  margin-top: 28px;
}

@media (max-width: 640px) {
  dl {
    grid-template-columns: 1fr 1fr;
  }

  dd {
    font-size: 1.05rem;
  }
}
</style>
