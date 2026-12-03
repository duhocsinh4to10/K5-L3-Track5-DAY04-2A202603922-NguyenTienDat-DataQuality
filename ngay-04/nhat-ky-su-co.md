# Nhật ký sự cố chất lượng dữ liệu · Cá nhân (duhocsinh4to10)

> Mỗi sự cố một mục, đánh mã DQ-1, DQ-2… theo thứ tự. Lab 4 cần ít nhất một mục cho lỗi nặng nhất của tuần 48.
> Skill 3 nháp, nhóm duyệt. Mỗi lần "vì sao" dẫn một dữ kiện trong danh sách, ví dụ "(D2)". Thiếu dữ kiện thì dừng và ghi **Cần hỏi thêm:**, không bịa.
> Nhánh xương cá chọn một trong: con người, quy trình, hệ thống, dữ liệu đầu vào, đo lường, môi trường.
> Owner là chức danh nghiệp vụ trong `references/owners.md`, không phải Data Engineering hay IT.
> Đổi dòng tiêu đề dưới đây thành `### DQ-1 · <tên ngắn của sự cố>` rồi điền.

### DQ-1 · 15 giao dịch thanh toán ghi sai đơn vị `nghin_VND`

| Trường | Giá trị |
|---|---|
| Quy tắc trượt | chưa có quy tắc (kiểm tra hợp lệ `thanh_toan.don_vi`) |
| Phát hiện lúc, bởi | 2026-12-04 00:04 · Kiểm tra hồ sơ DQ bằng skill `caseco-dq-profile` (mốc trích `2026-11-30 06:00`) |
| Mức độ | 1 · Ảnh hưởng trực tiếp đến đối soát thanh toán và số liệu tài chính (sai lệch gần 1.000 lần nếu cộng gộp không quy đổi) |
| Owner | Trưởng phòng Tài chính |
| SLA | ≤ 2 giờ |
| Ảnh hưởng | Báo cáo doanh thu, đối soát thanh toán với đối tác `HK02` |
| Trạng thái | mới |

**Dữ kiện:** (D1) Có 15 dòng trong `du-lieu/thanh_toan_tuan48.csv` ghi `don_vi = 'nghin_VND'` thay vì `'VND'` (TT:10, TT:36, TT:56, TT:64, TT:76, TT:78, TT:133, TT:173, TT:192, TT:194, TT:205, TT:210, TT:244, TT:245, TT:271); (D2) Toàn bộ 15 giao dịch trên đều thuộc kênh `doi_tac` với `doi_tac_id = 'HK02'` trong `du-lieu/chuyen_di_tuan48.csv`; (D3) Trong 15 chuyến này, 11 chuyến có `gia_cuoc_vnd` ghi đúng VND (ví dụ `CX48011` là `160000` VND nhưng `TT480010` ghi `160` `nghin_VND`), 4 chuyến còn lại (`CX48150`, `CX48192`, `CX48230`, `CX48306`) bị ghi `gia_cuoc_vnd` theo nghìn đồng ở cả hai bảng.

**5 lần vì sao**

1. Vì sao số liệu thanh toán tuần 48 bị sai lệch đơn vị ở 15 giao dịch? Vì `thanh_toan_tuan48.csv` ghi `so_tien` theo nghìn đồng với `don_vi = 'nghin_VND'` thay vì `'VND'` (D1).
2. Vì sao 15 bản ghi sai đơn vị này vẫn lọt vào bảng `thanh_toan`? Vì cả 15 giao dịch đều đến từ đối tác `HK02` (D2) và hệ thống nạp dữ liệu không kiểm tra/chặn giá trị `don_vi` khác `'VND'` (D1, D3).
3. Vì sao phía đối tác `HK02` gửi `don_vi = 'nghin_VND'` (và 4 chuyến có `gia_cuoc_vnd` ghi theo nghìn đồng)? *Dừng lại do chưa đủ dữ kiện về cấu hình API/file đồng bộ của `HK02` và luồng ingest.*

**Nguyên nhân gốc:** Chưa kết luận (cần xác minh thêm ở bước 3) · **Nhánh xương cá:** hệ thống

**Sửa ở nguồn:** Chuẩn hóa lại luồng tích hợp dữ liệu từ đối tác `HK02` về đơn vị `VND` và bổ sung bước kiểm tra/quy đổi `don_vi` tại cổng ingest trước khi ghi vào bảng `thanh_toan`. · **Quy tắc mới:** `thanh_toan.don_vi` bắt buộc thuộc `{'VND'}` (100% bản ghi đạt) và `chuyen_di.gia_cuoc_vnd` cho chuyến hoàn thành không khuyến mãi phải `>= 5000` VND. · **Cần hỏi thêm:** Hỏi Data Engineering và Bộ phận Quản lý Đối tác (`HK02`): (1) Vì sao từ tuần 48 dữ liệu từ `HK02` lại truyền `don_vi = 'nghin_VND'` và 4 chuyến bị ghi `gia_cuoc_vnd` theo nghìn đồng? (2) Pipeline nạp bảng `thanh_toan` hiện có bước validate `don_vi = 'VND'` trước khi ghi kho hay không?
