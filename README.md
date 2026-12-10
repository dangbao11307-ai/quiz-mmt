# QuizHub React — Hệ Thống Luyện Tập & Kiểm Tra Trắc Nghiệm (Hỗ trợ đọc PDF có hình ảnh)

Ứng dụng web hiện đại xây dựng bằng **React 18 + Vite + PDF.js + IndexedDB**, tích hợp sẵn **8 chương Ngân hàng câu hỏi Mạng máy tính (592 câu + 54 hình minh họa)** và triển khai tự động miễn phí lên **GitHub Pages**.

---

## ✨ Tính năng nổi bật

1. **Hai chế độ học tập song song trên từng bộ đề**:
   - **🎯 Luyện tập (Practice Mode)**: Chọn đáp án sẽ **báo Đúng / Sai ngay lập tức**, tô xanh đáp án chuẩn, hiển thị lời giải thích (nếu có), cho phép *Chọn lại câu này* hoặc bấm **Câu tiếp theo →** để học từng câu.
   - **📝 Kiểm tra (Exam Mode)**: Đếm ngược thời gian làm bài như thi thật, tự động nộp bài khi hết giờ, chấm điểm thang 10 và cho phép **Luyện tập lại riêng các câu làm sai**.
2. **Tạo đề trực tiếp từ tài liệu PDF có hình ảnh (`.pdf`), `.txt`, `.md`, `.json`**:
   - Tích hợp **PDF.js + HTML5 Canvas** ngay trên trình duyệt (không cần máy chủ backend):
     - Tự động tách câu hỏi, các phương án `A, B, C, D` và tự động khớp **Bảng ĐÁP ÁN** ở cuối file PDF (hoặc đáp án đánh dấu `*`, dòng `Đáp án: A`, hoặc phương án tô **in đậm**).
     - **Tự động phát hiện và cắt gọn hình ảnh / sơ đồ mạng / lưu đồ / bảng biểu** nằm trong câu hỏi PDF và nhúng thẳng vào đề!
3. **Hệ thống Tài khoản Nhiều người dùng & Chia sẻ Công khai (Supabase Cloud + Local Demo)**:
   - **Khách (Chưa đăng nhập)**: Xem và làm bài ngay toàn bộ **🌐 Kho đề Công khai** (bao gồm 8 chương Mạng máy tính) và xem **🏅 Bảng xếp hạng**.
   - **Thành viên (Đã đăng nhập)**: Lưu lịch sử điểm cá nhân, đua **Bảng xếp hạng**, tạo đề riêng ở chế độ **🔒 Cá nhân (Private)** hoặc đăng **🌐 Công khai (Public)** cho cộng đồng, sao chép đề về kho riêng (**📋 Bản sao**).
   - **Phân quyền bảo mật (RLS)**: Chỉ **Tác giả của bộ đề** hoặc **👑 Quản trị viên (Admin)** mới có quyền Sửa, Ẩn/Đăng hoặc Xóa bộ đề đó (tài khoản đầu tiên đăng ký vào hệ thống tự động được cấp quyền Admin).
   - **Lưu trữ kép thông minh**: Chạy thử ngay lập tức ở chế độ **Local Multi-User Demo** (IndexedDB, mật khẩu băm SHA-256), và khi kết nối **Supabase Cloud** miễn phí thì toàn bộ tài khoản, đề Public & điểm số đồng bộ trực tuyến trên mọi điện thoại/máy tính!

---

## 📄 Quy định Định dạng Tài liệu Chuẩn

### 1. Định dạng PDF (`.pdf`)
- Sử dụng tệp PDF xuất từ Word / Google Docs (có lớp văn bản).
- Câu hỏi bắt đầu ở lề trái bằng số thứ tự (`1.`, `2.` hoặc `1`, `2`) hoặc `Câu 1:`, `Câu 2:`.
- Phương án bắt đầu bằng `A.`, `B.`, `C.`, `D.`.
- **Hình ảnh / Sơ đồ / Bảng biểu**: Đặt giữa phần lời dẫn câu hỏi và phương án `A.` (hoặc ngay dưới câu hỏi có nhắc chữ *"hình / sơ đồ / bảng"*), hệ thống sẽ tự động quét pixel và cắt ảnh sắc nét.
- **Đáp án đúng**: Đặt ở **Bảng ĐÁP ÁN** cuối file (`1 A  2 B  3 C...`), hoặc đặt dấu `*` trước đáp án đúng (`*B. ...`), hoặc ghi dòng `Đáp án: B`, hoặc tô **in đậm** đáp án đúng.

### 2. Định dạng Văn bản (`.txt` / `.md`)
```text
# Tên bộ đề trắc nghiệm
$ Chủ đề: Mạng máy tính
> Mô tả ngắn về bài thi
@ Thời gian: 45

Câu 1: Quan sát hình: các máy cùng nối vào một đường truyền chính. Đây là topology nào?
Hình: images/mmt-c1-q19.png
A. Star.
B. Ring.
*C. Bus.
D. Mesh.
Giải thích: Mạng Bus nối các máy vào một đường cáp trục chính.
```

---

## 💻 Chạy thử trên máy cá nhân (Local Development)

```bash
npm install
npm run dev
```
Sau đó mở đường dẫn `http://localhost:5173` trên trình duyệt.

---

 