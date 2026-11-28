# ⚽ FC Online Upgrade Analyzer Pro × ThanhDevHub

Công cụ web hỗ trợ phân tích nhịp dây mồi nâng cấp thẻ **EA Sports FC Online** (từ **+1 đến +13**), ước tính xác suất theo thời gian thực và lưu trữ lịch sử các chuỗi mồi nâng cấp thành công theo từng máy chủ.

---

## ✨ Tính năng nổi bật

- **Tùy chỉnh mục tiêu linh hoạt (+1 ➔ +13):** Chọn tự do cấp thẻ hiện tại và cấp muốn lên; hệ thống tự động tính chuẩn cấp phôi mồi tương ứng (bắt buộc đủ 5 vạch vàng) và mở khóa dải số rớt từ `1` đến `12`.
- **Nhập liệu siêu tốc & Biểu đồ sóng nhịp rớt:** Hỗ trợ bấm nút trực tiếp hoặc gõ phím tắt trên bàn phím (`1`–`9`, `L` khi mồi lên cấp, `Backspace` xóa 1 bước, `Esc` làm mới dây), kèm biểu đồ trực quan hóa biên độ rớt.
- **Thuật toán phân tích chuỗi mồi chuyên sâu:** Đánh giá độ sâu chuỗi xịt đáy (`+1`), nhịp hồi giả và cú rơi chốt điểm vào thẻ; hiển thị tỉ lệ tham khảo cùng khuyến nghị hành động rõ ràng (**Mồi tiếp**, **Canh nhịp**, hoặc **Đập chính ngay**).
- **Lưu lịch sử dây thành công theo Server:** Tự động lưu lại các dây đã đập lên thẻ chính thành công vào trình duyệt (`localStorage`), phân loại theo máy chủ (`VN`, `KR`, `TH`, `CN`) và mốc cộng để tra cứu hoặc nạp lại nhanh.
- **Tích hợp thương hiệu & Trình phát nhạc nền:** Hỗ trợ hiển thị `logo.jpg` (**× ThanhDevHub**), trình phát nhạc nền `nhac.mp3` cùng đĩa bìa xoay `nhac2.jpg` (cho phép thay đổi trực tiếp file ảnh/nhạc từ máy).

---

## 📂 Cấu trúc thư mục

Để hiển thị đầy đủ giao diện, logo và nhạc nền, hãy đặt các tệp trong cùng thư mục gốc của repository:

```text
fc-online-analyzer/
├── index.html      # Mã nguồn chính (HTML + CSS + JS)
├── logo.jpg        # Ảnh logo hiển thị trên thanh tiêu đề
├── nhac.mp3        # Nhạc nền phát trực tiếp trên web
├── nhac2.jpg       # Ảnh bìa đĩa nhạc xoay khi phát
└── README.md       # Tài liệu giới thiệu dự án
