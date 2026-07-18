# BÀI KIỂM TRA XẾP LỚP TIẾNG ANH
## THIẾU NIÊN CUỐI TUẦN

## Nội dung
- Beyond Placement Test – Grammar and Vocabulary.
- 60 câu trắc nghiệm, không gồm 20 câu Reading.
- Thời gian: 30 phút.
- Không có audio.
- Chấm điểm và hiển thị kết quả trực tiếp trên màn hình.

## Quy đổi xếp lớp
- 0–9 câu đúng: Thiếu niên 1A
- 10–19 câu đúng: Thiếu niên 2A
- 20–29 câu đúng: Thiếu niên 3A
- 30–60 câu đúng: Thiếu niên 4A

## File cần upload lên thư mục gốc của GitHub Pages
1. `index.html`
2. `logo-cfl.jpg`
3. `logo-35y.jpg`

## Triển khai GitHub Pages
1. Tạo repository mới trên GitHub.
2. Upload ba file ở trên vào thư mục gốc.
3. Vào **Settings → Pages**.
4. Chọn **Deploy from a branch**.
5. Chọn branch `main` và thư mục `/root`, sau đó lưu.
6. Mở địa chỉ GitHub Pages và kiểm tra trên máy tính lẫn điện thoại.

## Chức năng
- Timer tự chạy 30 phút và tiếp tục đúng thời gian còn lại khi tải lại trang.
- Tự lưu thông tin thí sinh và câu trả lời bằng `localStorage`.
- Cảnh báo khi còn 5 phút và 1 phút.
- Hết giờ tự động nộp, khóa bài, chấm điểm và hiển thị kết quả.
- Nộp chủ động có cảnh báo số câu chưa làm.
- Kết quả gồm họ tên, ngày sinh, số điện thoại, số câu đúng và gợi ý xếp lớp.
- Có nút **LÀM BÀI LẠI** để xóa lượt cũ và bắt đầu lại 30 phút.
- Có nút in kết quả và các nút gọi điện liên hệ.

## Kiểm tra trước khi bàn giao
- Logo CFL ở bên trái, logo 35 năm ở bên phải.
- Hiển thị liên tục đủ 60 câu trên cùng một trang; câu 1–40 có A–C, câu 41–60 có A–D.
- Khi chọn đáp án, toàn bộ ô phương án được làm nổi bật.
- Không có phần Reading và không có audio.
- Điểm quy đổi đúng theo bốn mức đã cung cấp.
- Không có mã Google Apps Script hoặc kết nối Google Sheets.
- Tiêu đề được ngắt thành hai dòng theo thiết kế yêu cầu.
