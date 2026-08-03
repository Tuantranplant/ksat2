# Khảo sát sinh kế bền vững nông dân — GitHub Pages & Domain Guide

Trang web khảo sát này đã được chuẩn bị đầy đủ cấu trúc để đưa lên **GitHub Pages** và chạy với **Tên miền riêng (Custom Domain)** hoặc tên miền mặc định của GitHub (`username.github.io/ksat`).

---

## 📁 Các tệp trong thư mục:

1. **[index.html](file:///c:/Users/Hi%20Windows%2011/Downloads/ksat/index.html)**: Trang chính của ứng dụng khảo sát.
2. **[CNAME](file:///c:/Users/Hi%20Windows%2011/Downloads/ksat/CNAME)**: Tệp cấu hình tên miền riêng cho GitHub Pages.
3. **[.nojekyll](file:///c:/Users/Hi%20Windows%2011/Downloads/ksat/.nojekyll)**: Tệp vô hiệu hóa trình biên dịch Jekyll để GitHub Pages load trang web `index.html` trực tiếp.

---

## 🚀 Hướng dẫn đưa Web lên GitHub và tạo Domain

### Bước 1: Tạo Repository trên GitHub
1. Đăng nhập vào [GitHub](https://github.com).
2. Tạo một **Repository mới** (ví dụ đặt tên là `ksat` hoặc `khaosat-nghean`).
3. Chọn chế độ **Public**.

### Bước 2: Tải các tệp lên GitHub
- Tải toàn bộ các tệp (`index.html`, `CNAME`, `.nojekyll`, `HUONG_DAN.md`) lên GitHub repository.

### Bước 3: Bật GitHub Pages
1. Trong Repository trên GitHub, truy cập **Settings** (Cài đặt) -> **Pages** (ở cột bên trái).
2. Tại mục **Build and deployment**:
   - Source: Chọn **Deploy from a branch**.
   - Branch: Chọn **main** và thư mục **/(root)**.
3. Nhấn **Save**.
4. Chờ 1–2 phút, trang web của bạn sẽ hoạt động tại link:
   `https://USERNAME.github.io/ksat/`

---

### Bước 4: Gắn Tên Miền Riêng (Custom Domain)

Nếu bạn muốn trang khảo sát chạy bằng tên miền riêng (ví dụ: `khaosat.ten-mien-cua-ban.com` hoặc `ten-mien-cua-ban.com`):

#### 4.1 Sửa tệp `CNAME`
- Mở tệp `CNAME` trong thư mục/repository và thay thế `yourdomain.com` bằng tên miền chính xác của bạn (ví dụ: `khaosat.dhn.edu.vn` hoặc `khaosat.com`).

#### 4.2 Cấu hình DNS tại nhà cung cấp Tên miền (Mắt Bão, TENTEN, Cloudflare, GoDaddy, v.v.)
- **Trường hợp 1: Tên miền phụ (Subdomain - Ví dụ: `khaosat.domain.com`)**
  - Loại (Type): `CNAME`
  - Tên (Name/Host): `khaosat`
  - Giá trị (Value/Target): `USERNAME.github.io`
- **Trường hợp 2: Tên miền gốc (Apex Domain - Ví dụ: `domain.com`)**
  - Loại (Type): `A`
  - Tên (Name/Host): `@`
  - Giá trị (Points to): Thêm 4 bản ghi A chỉ đến các IP sau của GitHub:
    - `185.199.108.153`
    - `185.199.109.153`
    - `185.199.110.153`
    - `185.199.111.153`

#### 4.3 Bật HTTPS trên GitHub Pages
1. Vào lại **Settings** -> **Pages** trên GitHub.
2. Tại mục **Custom domain**, nhập tên miền của bạn nếu chưa có.
3. Tích chọn **Enforce HTTPS** để kích hoạt chứng chỉ SSL miễn phí (chờ vài phút để GitHub cấp phát SSL).
