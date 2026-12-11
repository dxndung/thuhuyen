# 🎂 Banhtrungthu - Thiệp Chúc Mừng Sinh Nhật (Mobile-First) 🎉

Một trang web chúc mừng sinh nhật vui tươi dành tặng bạn bè và người thân, tối ưu cho điện thoại với lời chúc gõ chữ, bóng bay và ảnh kỷ niệm.

Bất kỳ ai cũng có thể dễ dàng tạo một trang web sinh nhật riêng để gửi tặng bạn bè hoặc người thân, chỉ mất **3 phút** mà **không cần biết lập trình**!

---

## ✨ Điểm Nổi Bật

- 🎂 **Không gian tiệc sinh nhật**: Bánh kem trang trí, bóng bay nhiều màu và nền tiệc rực rỡ.
- ✍️ **Lời chúc gõ chữ tự động (Typewriter)**: Tên người nhận và lời chúc sinh nhật xuất hiện từng ký tự.
- 🎈 **Ảnh kỷ niệm bay lên**: Các bức ảnh trôi giữa những quả bóng bay và có thể chạm để xem.
- 🎉 **Chuyển động nhiều lớp**: Ảnh bay theo hai luồng và ba tầng xa - gần.
- 🔍 **Xem ảnh phóng to (Lightbox)**: Chạm vào ảnh để xem rõ hơn cùng lời nhắn gửi.
- 🎵 **Tự động phát nhạc (Smart Autoplay)**: Tự động thử phát nhạc nền kèm nút bật/tắt tiện lợi.
- ⚡ **Tùy chỉnh siêu đơn giản**: Chỉ cần sửa file text `noidung.txt` và chép ảnh vào thư mục `anh/`.

---

## 🚀 Hướng Dẫn Sử Dụng (Dành Cho Mọi Người)

### 👉 Cách 1: Tải Về Máy Tính & Đồng Bộ 1-Click (Khuyên Dùng)

#### Bước 1: Chuẩn bị kho GitHub của bạn
1. Đăng nhập tài khoản [GitHub](https://github.com/) của bạn.
2. Bấm vào nút **"+"** (góc trên bên phải) -> Chọn **New repository**.
3. Đặt tên kho (ví dụ: `Banhtrungthu` hoặc `Tang-Em`), chọn **Public** rồi bấm **Create repository**.
4. Sao chép đường link repository của bạn (chấp nhận cả dạng SSH `git@github.com:...` lẫn HTTPS `https://github.com/...`).

#### Bước 2: Tải mã nguồn về máy & thay đổi nội dung
1. Tải toàn bộ mã nguồn dự án này về máy tính (bấm nút **Code** -> **Download ZIP** rồi giải nén).
2. **Sửa lời chúc**: Mở file `noidung.txt` và nhập tên người nhận cùng lời chúc sinh nhật -> Bấm `Ctrl + S` để lưu.
3. **Thêm ảnh**: Mở thư mục `anh/` và chép những bức ảnh kỷ niệm của hai bạn vào đó (chấp nhận mọi định dạng `.jpg`, `.png`, `.webp`...).

#### Bước 3: Đẩy lên GitHub tự động
1. Dán link GitHub của bạn vào file **`github_repo.txt`** (hoặc để trống và dán khi chạy tool).
2. Nhấp đúp chuột vào file **`DONG-BO-LEN-GITHUB.bat`**.
3. Chương trình sẽ tự động đồng bộ ảnh, nội dung lên GitHub và hiển thị ngay đường link website của bạn!
*(Mẹo: Bạn cũng có thể gửi link GitHub Repository trực tiếp cho AI trong khung chat để được đồng bộ tự động 100%)*

---

### 👉 Cách 2: Fork / Dùng Trực Tiếp Trên Trình Duyệt

1. Bấm nút **Fork** (hoặc **Use this template**) ở góc trên bên phải trang repository này để nhân bản về tài khoản của bạn.
2. Chỉnh sửa file `noidung.txt` trực tiếp trên web GitHub.
3. Vào thư mục `anh/`, bấm **Add file** -> **Upload files** để tải ảnh của bạn lên.
4. Bấm **Commit changes** để lưu lại.

---

## 🌐 Kích Hoạt GitHub Pages (Để Chia Sẻ Thiệp Sinh Nhật)

Sau khi mã nguồn đã được tải lên kho GitHub của bạn:

1. Mở kho GitHub của bạn trên trình duyệt, chọn thẻ **Settings** (Cài đặt) -> Chọn mục **Pages** ở menu bên trái.
2. Tại mục **Build and deployment** -> **Branch**:
   - Chọn nhánh **`main`** (hoặc `master`).
   - Chọn thư mục **`/(root)`**.
   - Bấm nút **Save**.
3. Đợi khoảng **1 - 2 phút**, GitHub sẽ tạo cho bạn một đường link website trực tiếp:
   ```text
   👉 https://<tai-khoan-cua-ban>.github.io/<ten-kho>/
   ```
4. Gửi đường link này cho bạn bè hoặc người thân mở trên điện thoại để nhận lời chúc!

---

## 📁 Cấu Trúc Thư Mục

```text
Banhtrungthu/
├── noidung.txt              # NƠI SỬA LỜI CHÚC (Tên người nhận, lời chúc và chú thích ảnh)
├── anh/                     # NƠI THẢ ẢNH KỶ NIỆM (Tự động nạp toàn bộ ảnh trong thư mục này)
├── github_repo.txt          # NƠI ĐIỀN LINK GITHUB REPOSITORY CỦA BẠN (SSH hoặc HTTPS)
├── DONG-BO-LEN-GITHUB.bat   # 1-CLICK TỰ ĐỘNG ĐẨY LÊN GITHUB CỦA BẠN
├── audio/                   # Nhạc nền sinh nhật
├── index.html               # Cấu trúc giao diện chuẩn Mobile Viewport
├── style.css                # Giao diện tiệc sinh nhật, bóng bay và hoạt họa CSS
└── script.js                # Logic gõ chữ, ảnh bay và phát nhạc
```

---

## 💡 Mẹo Nhỏ
- Nhạc chúc mừng sinh nhật hiện dùng file `audio/Khúc Hát Mừng Sinh Nhật.mp3`.
- Khi người nhận mở web trên điện thoại, chạm vào màn hình nếu trình duyệt chưa tự phát nhạc.
- Chạm vào từng ảnh đang bay để xem ảnh phóng to!
