# Kế hoạch làm lại giao diện Thư Viện Online

Chỉ đổi phần nhìn. Giữ nguyên route, store, API, sự kiện và luồng dữ liệu.

## Đã chốt

| Hạng mục | Lựa chọn |
|---|---|
| Phạm vi | Cả phần độc giả và quản trị |
| Hướng nhìn | Thư viện học thuật, nền sáng, navy + một màu nhấn |
| Cách làm | Giữ Bootstrap 5 và Bootstrap Icons, không thêm thư viện |
| Mức đổi | Giữ khung trang. Chỉ đổi màu, khoảng cách, nút, card, chữ |
| File này | `docs/ke-hoach-giao-dien.md` |

Mục tiêu demo: giảng viên mở độc giả rồi sang quản trị và thấy cùng một hệ thống, không thấy hai giao diện ghép lại.

## Ranh giới

Được sửa:

- `frontend/src/style.css`
- Phần `<template>` và `<style>` của các file Vue giao diện
- Giá trị màu trong cấu hình Chart.js ở dashboard (chỉ mảng màu, không đổi dữ liệu hay cách tính)

Không sửa:

- `backend/`
- `frontend/src/services/`, `store/`, `router/`, `utils/`
- Phần `<script>` của các trang (trừ mảng màu chart nêu trên)
- `v-model`, `@click`, `@submit`, `router-link` `to`, điều kiện `v-if` / `v-for`
- Không thêm package, không tạo component Vue mới

## Bộ nhận diện (làm một lần, dùng cho mọi màn)

Ghi vào `:root` trong `frontend/src/style.css`, rồi map sang biến Bootstrap (`--bs-primary`, `--bs-body-bg`, `--bs-border-radius`, …) để `btn-primary`, form và bảng ăn theo mà không viết class riêng từng trang.

| Token | Giá trị | Dùng cho |
|---|---|---|
| Nền trang | `#f4f6f8` | `body`, vùng nội dung |
| Bề mặt | `#ffffff` | header, card, bảng, dropdown |
| Chữ chính | `#1c2430` | tiêu đề, nội dung |
| Chữ phụ | `#5c6773` | mô tả, label phụ |
| Viền | `#e2e8f0` | card, input, hàng bảng |
| Navy | `#1a365d` | sidebar admin, footer, nút chính, link active |
| Navy đậm | `#12243f` | hover nút chính, nền footer |
| Nhấn vàng | `#b8860b` | logo, gạch active, badge nổi bật. Dùng ít |
| Nguy hiểm | giữ đỏ Bootstrap | xóa, từ chối, quá hạn |
| Thành công | giữ xanh lá Bootstrap | còn sách, đã trả |

Quy tắc hình khối, áp dụng mọi nơi:

- Bo góc: `8px` cho card, bảng, input. Nút chính bo `8px`, bỏ dạng viên thuốc (`rounded-pill`) cho đồng bộ.
- Đổ bóng: một mức nhẹ cho card. Bỏ glass, blob, gradient teal–xanh.
- Font: giữ Be Vietnam Pro.
- Nút: một nút chính (nền navy, chữ trắng), một nút phụ (viền navy, nền trắng), một nút nguy hiểm (viền đỏ). Không còn `btn-teal`, `btn-teal-gradient`.
- Bảng admin: header nền `#f4f6f8`, chữ đậm, hàng hover nền nhạt, badge trạng thái cùng một kích thước.
- Khoảng cách trang: container độc giả giữ `max-width: 1200px`. Admin giữ sidebar + header 64px.

Màu nhấn vàng chỉ xuất hiện ở logo, mục menu đang chọn và số liệu cần nhấn. Nút bấm và link dùng navy để màn hình không bị loang màu.

## Vì sao hiện tại chưa đồng nhất

- Teal `#0d9488` bị ghi cứng trong `style=""` ở header, sidebar, avatar, nút.
- `AdminLayout.vue` tự khai báo lớp kiểu Tailwind (`.bg-slate-900`, `.text-slate-300`, …) trong style cục bộ. Phần độc giả dùng Bootstrap + teal. Hai hệ class không gặp nhau.
- Nút có lúc là `btn-teal`, lúc `btn-teal-gradient`, lúc `btn-primary`.
- `:root` khai báo gradient teal → xanh dương, trong khi `.text-gradient` lại là chữ trắng.
- Footer và sidebar đang là slate tối, header độc giả là trắng + teal. Đổi cả ba về navy + trắng theo token ở trên.
- SweetAlert đang màu teal, bo tròn 50px. Đưa về navy và bo góc 8px cho khớp nút trên trang.
- Hiệu ứng blob / kính mờ trên trang chủ lệch tông học thuật. Gỡ class trang trí ở template. Giữ keyframes trong CSS cũng được, miễn là không còn chỗ gọi.

## Thứ tự làm

Làm từ lớp dùng chung xuống từng màn. Mỗi bước xong thì mở trang đó trên trình duyệt trước khi sang bước sau.

### Bước 1 — Token và Bootstrap

Sửa `frontend/src/style.css`:

- Thay biến màu cũ bằng bảng token.
- Gán `--bs-primary` = navy, `--bs-body-bg` = nền trang, `--bs-body-color` = chữ chính, `--bs-border-radius` = `8px`.
- Viết lại `.btn-primary` (navy), nút phụ, card, bảng, badge, banner thông báo, popup SweetAlert theo token.
- Class cũ tên teal: trỏ tạm về navy để màn chưa sửa không bị vỡ màu giữa chừng. Cuối kế hoạch xóa class teal không còn ai dùng.

Chưa đụng file Vue ở bước này. Chạy `npm run dev` trong `frontend` và xem trang chủ còn hiện đúng nội dung.

### Bước 2 — Khung dùng chung

Bốn file, chỉ template và style:

| File | Việc |
|---|---|
| `components/AppHeader.vue` | Logo navy + chấm vàng. Link active nền nhạt, chữ navy. Nút đăng nhập dùng `btn-primary`. Bỏ màu teal trong `style=""`. |
| `components/AppFooter.vue` | Nền navy đậm, chữ trắng, link vàng khi hover. |
| `components/UserLayout.vue` | Nền trang theo token. Giữ `margin-top: 85px` và `max-width: 1200px`. |
| `components/AdminLayout.vue` | Sidebar nền navy. Mục active có gạch vàng bên trái. Header trắng, nút "về trang độc giả" dùng nút phụ. Xóa các class slate cục bộ, dùng class Bootstrap hoặc class token trong `style.css`. |

Giữ nguyên: mở/đóng sidebar, menu mobile, dropdown hồ sơ, đăng xuất, `router-link`.

### Bước 3 — Phần độc giả

Mỗi file: đổi class màu và class trang trí. Giữ form, giỏ, lọc sách, điều kiện hiển thị.

| File | Việc nhìn |
|---|---|
| `views/user/Home.vue` | Hero nền navy, chữ trắng, một nút chính. Card sách nền trắng, viền nhạt, bóng nhẹ. Bỏ blob / floating. |
| `views/user/BooksCatalog.vue` | Thanh lọc và card sách cùng kiểu với trang chủ. |
| `views/user/BookDetail.vue` | Ảnh, thông tin, nút mượn/thêm giỏ theo nút chính–phụ. |
| `views/user/Cart.vue` | Bảng hoặc danh sách giỏ cùng bo góc và nút với các bảng admin. |
| `views/user/History.vue` | Badge trạng thái cùng quy ước với màn mượn của admin. |
| `views/Profile.vue` | Form hồ sơ: label, input, nút lưu giống trang đăng nhập. |
| `views/user/Login.vue` | Card giữa trang, nút navy, link sang đăng ký cùng màu link toàn site. |
| `views/user/Register.vue` | Cùng khung với đăng nhập. |
| `views/user/About.vue` | Tiêu đề và đoạn văn theo token chữ, không khối màu lạ. |
| `views/user/Contact.vue` | Form liên hệ cùng style input với đăng nhập. |

Quy ước badge trạng thái (dùng lại ở lịch sử và admin):

- Chờ xử lý: nền vàng nhạt, chữ nâu
- Đang mượn: nền navy nhạt, chữ navy
- Đã trả: nền xanh lá nhạt
- Quá hạn / từ chối: nền đỏ nhạt

### Bước 4 — Phần quản trị

| File | Việc nhìn |
|---|---|
| `views/admin/Dashboard.vue` | Thẻ số liệu cùng kích thước, icon navy, một thẻ dùng vàng cho số cần chú ý. Đổi màu cột/đường của chart sang navy và vàng. Không đổi dữ liệu chart. |
| `views/admin/Books.vue` | Tiêu đề trang, nút thêm, ô tìm, bảng, modal theo mẫu bảng chung. |
| `views/admin/Borrows.vue` | Cùng mẫu bảng. Badge trạng thái dùng quy ước bước 3. |
| `views/admin/Readers.vue` | Cùng mẫu bảng. |
| `views/admin/Publishers.vue` | Cùng mẫu bảng. |
| `views/admin/Settings.vue` | Form cùng style với hồ sơ độc giả. |

Mẫu một màn quản trị (để các file kia copy cảm giác, không copy logic):

1. Một dòng tiêu đề + một nút chính bên phải.
2. Một thanh công cụ (ô tìm, bộ lọc) trên nền trắng, bo 8px.
3. Một bảng trong card trắng.
4. Modal Bootstrap: tiêu đề navy, nút lưu là nút chính, nút đóng là nút phụ.

### Bước 5 — Dọn và đối chiếu

- Tìm `#0d9488`, `btn-teal`, `teal-gradient`, `bg-slate-` trong `frontend/src`. Chỗ còn lại đổi sang token hoặc xóa.
- Popup SweetAlert (xác nhận xóa, toast) nhìn cùng nút trên trang.
- So hai ảnh cạnh nhau: header độc giả và header admin cùng font, cùng nút, cùng bo góc.

## Lối demo cho giảng viên

Đi đúng thứ tự này, mỗi màn dừng vài giây:

1. Trang chủ → Tủ sách → mở một cuốn → thêm giỏ → Giỏ.
2. Đăng nhập độc giả → Hồ sơ → Lịch sử mượn.
3. Đăng nhập quản trị → Tổng quan (nhìn chart) → Kho sách → Phiếu mượn → Độc giả.
4. Quay lại trang độc giả từ nút trên header admin để thấy hai khu cùng một nhận diện.

Không cần demo mobile nếu thời gian ít. Bootstrap vẫn giữ hamburger và sidebar thu nhỏ như hiện tại. Nếu còn thời gian, thu hẹp cửa sổ một lần ở trang chủ và một lần ở trang kho sách.

## Việc không làm trong đợt này

- Đổi bố cục (thêm sidebar cho độc giả, làm lại hero thành nhiều khối, đổi vị trí form).
- Thêm trang, thêm icon pack, thêm font mới.
- Sửa thông báo, validate, phân quyền, giỏ hàng, thống kê.
- Đổi chữ hiển thị tiếng Việt đang có, trừ khi một nhãn đang lệch kiểu chữ hoa/thường giữa các menu. Khi đó chỉ sửa cho cùng một kiểu: chữ thường có dấu, viết hoa chữ cái đầu (ví dụ "Kho sách", "Tổng quan").
