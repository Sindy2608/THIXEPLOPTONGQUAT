# BÀI KIỂM TRA XẾP LỚP TIẾNG ANH TỔNG QUÁT

Website tĩnh dùng trực tiếp trên GitHub Pages.

## Nội dung

- 85 câu hỏi hiển thị liên tục trên một trang để học viên cuộn xuống làm hết bài.
- Thời gian làm bài: 60 phút.
- Thông tin bắt buộc: họ và tên, ngày tháng năm sinh, số điện thoại.
- Chấm điểm và hiển thị gợi ý xếp lớp trực tiếp trên màn hình.
- Không gửi dữ liệu đến Google Sheets.
- Có nút **LÀM BÀI LẠI** sau khi nộp hoặc hết giờ.

## Xếp lớp

- 0–25 câu đúng: A1-1
- 26–45 câu đúng: A2-1
- 46–65 câu đúng: A2-3
- 66–80 câu đúng: B1-2
- 81–85 câu đúng: Ôn B1

## Triển khai GitHub Pages

Upload ba file sau vào cùng thư mục gốc của repository:

- `index.html`
- `logo-cfl.jpg`
- `logo-35y.jpg`

Sau đó vào **Settings → Pages**, chọn nhánh cần xuất bản và thư mục `/root`.

Bài làm, câu trả lời và timer được lưu bằng `localStorage`. Khi tải lại trang, thời gian và đáp án vẫn được khôi phục. Nút **LÀM BÀI LẠI** xóa phiên cũ và bắt đầu một phiên mới 60 phút.
