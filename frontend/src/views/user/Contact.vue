<template>
  <article class="contact">
    <header>
      <h1>Liên hệ</h1>
      <p>
        Hỏi về phiếu mượn, sách quá hạn hoặc tài khoản.
        Nên ghi số điện thoại đã đăng ký để đối chiếu được độc giả.
      </p>
    </header>

    <div class="layout">
      <aside>
        <dl>
          <div>
            <dt>Địa chỉ</dt>
            <dd>123 Đường 3/2, Phường Tân An, TP. Cần Thơ</dd>
          </div>
          <div>
            <dt>Email</dt>
            <dd><a href="mailto:thuvien@online.vn">thuvien@online.vn</a></dd>
          </div>
          <div>
            <dt>Điện thoại</dt>
            <dd><a href="tel:+84123456789">+84 123 456 789</a></dd>
          </div>
        </dl>
      </aside>

      <form ref="formEl" @submit.prevent="submitForm">
        <label>
          Họ và tên
          <input type="text" name="name" autocomplete="name" required>
        </label>
        <label>
          Email
          <input type="email" name="email" autocomplete="email" required>
        </label>
        <label>
          Tiêu đề
          <input type="text" name="subject" required>
        </label>
        <label>
          Nội dung
          <textarea name="message" rows="5" required></textarea>
        </label>
        <button type="submit" class="btn btn-primary">Gửi lời nhắn</button>
      </form>
    </div>
  </article>
</template>

<script setup>
import { ref } from 'vue';
import Swal from 'sweetalert2';

const formEl = ref(null);

const submitForm = () => {
  Swal.fire({
    icon: 'success',
    title: 'Đã gửi lời nhắn',
    text: 'Nội dung đã được ghi nhận.',
    confirmButtonColor: '#1a365d'
  }).then(() => {
    formEl.value?.reset();
  });
};
</script>

<style scoped>
.contact {
  max-width: 860px;
  margin: 12px auto 28px;
  text-align: left;
}

h1 {
  font-size: 1.85rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin-bottom: 12px;
}

header p {
  max-width: 38rem;
  margin: 0;
  color: var(--text-muted);
  font-size: 1.05rem;
  line-height: 1.65;
}

.layout {
  display: grid;
  grid-template-columns: 240px minmax(0, 1fr);
  gap: 28px;
  align-items: start;
  margin-top: 28px;
}

aside {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 4px 16px;
}

dl {
  margin: 0;
}

dl > div {
  padding: 14px 0;
  border-bottom: 1px solid var(--border);
}

dl > div:last-child {
  border-bottom: 0;
}

dt {
  font-size: 0.8rem;
  color: var(--text-muted);
  margin-bottom: 2px;
}

dd {
  margin: 0;
  font-weight: 600;
  line-height: 1.45;
}

a {
  color: var(--navy);
  text-decoration: none;
}

a:hover {
  text-decoration: underline;
}

form {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

label {
  display: flex;
  flex-direction: column;
  gap: 6px;
  font-size: 0.85rem;
  font-weight: 600;
}

input,
textarea {
  font: inherit;
  font-weight: 400;
  color: var(--text);
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 10px 12px;
}

textarea {
  min-height: 120px;
  resize: vertical;
}

input:focus,
textarea:focus {
  outline: none;
  border-color: var(--navy);
  box-shadow: 0 0 0 3px rgba(26, 54, 93, 0.15);
}

.btn {
  align-self: flex-start;
}

@media (max-width: 720px) {
  .layout {
    grid-template-columns: 1fr;
  }
}
</style>
