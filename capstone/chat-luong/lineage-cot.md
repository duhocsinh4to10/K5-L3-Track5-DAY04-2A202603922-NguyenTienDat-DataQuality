# Lineage cấp cột · pipeline doanh thu và đặc trưng tài xế · Cá nhân (duhocsinh4to10)

> Mốc: trước buổi Ngày 5. Đọc bốn file `du-lieu/sql/01…04_*.sql` và chạy `python3 scripts/chay_pipeline.py` để xem các bảng phía sau.
> Mỗi dòng là **một cạnh**: cột đích lấy giá trị (hoặc bị ảnh hưởng) từ một cột nguồn. Viết cột dạng `bang.cot`, đúng tên trong pipeline.
> Loại và kiểu con theo OpenLineage (column lineage facet):
>
> - `DIRECT`: giá trị cột đích tính từ cột nguồn. Kiểu con `IDENTITY` (chép nguyên), `TRANSFORMATION` (biến đổi từng dòng), `AGGREGATION` (gộp nhiều dòng: SUM, AVG, COUNT, MAX).
> - `INDIRECT`: cột nguồn không vào giá trị nhưng quyết định dòng nào có mặt hoặc nhóm thế nào. Kiểu con `FILTER` (WHERE), `JOIN` (ON), `GROUP_BY`, `SORT`, `WINDOW`, `CONDITIONAL` (CASE WHEN).
>
> Cạnh INDIRECT là cạnh hay bị bỏ sót nhất, và cũng là cạnh làm hỏng báo cáo khi nguồn đổi giá trị. Cần ít nhất 12 cạnh,
> có cạnh tới `doanh_thu_theo_kenh` và `dac_trung_tai_xe`, có ít nhất một cạnh `FILTER`, `JOIN` và `CONDITIONAL`.
> Hai dòng đầu là ví dụ đã điền; giữ hoặc sửa, rồi điền tiếp. Xóa các dòng "…" còn thừa.

| Cột đích | Cột nguồn | Loại | Kiểu con | Bước SQL |
|---|---|---|---|---|
| stg_chuyen_di.gia_cuoc_vnd | chuyen_di.gia_cuoc_vnd | DIRECT | IDENTITY | 01_stg_chuyen_di.sql |
| stg_chuyen_di.gia_cuoc_vnd | chuyen_di.trang_thai | INDIRECT | FILTER | 01_stg_chuyen_di.sql |
| stg_chuyen_di.chuyen_id | chuyen_di.chuyen_id | DIRECT | IDENTITY | 01_stg_chuyen_di.sql |
| stg_chuyen_di.kenh | chuyen_di.kenh | DIRECT | IDENTITY | 01_stg_chuyen_di.sql |
| stg_chuyen_di.ket_thuc_luc | chuyen_di.ket_thuc_luc | DIRECT | IDENTITY | 01_stg_chuyen_di.sql |
| stg_thanh_toan.chuyen_id | thanh_toan.chuyen_id | DIRECT | IDENTITY | 02_stg_thanh_toan.sql |
| stg_thanh_toan.so_tien | thanh_toan.so_tien | DIRECT | IDENTITY | 02_stg_thanh_toan.sql |
| stg_thanh_toan.so_tien | thanh_toan.trang_thai | INDIRECT | FILTER | 02_stg_thanh_toan.sql |
| doanh_thu_theo_kenh.ngay | stg_chuyen_di.ket_thuc_luc | DIRECT | TRANSFORMATION | 03_doanh_thu_theo_kenh.sql |
| doanh_thu_theo_kenh.kenh | stg_chuyen_di.kenh | DIRECT | IDENTITY | 03_doanh_thu_theo_kenh.sql |
| doanh_thu_theo_kenh.so_chuyen | stg_chuyen_di.chuyen_id | DIRECT | AGGREGATION | 03_doanh_thu_theo_kenh.sql |
| doanh_thu_theo_kenh.doanh_thu_vnd | stg_thanh_toan.so_tien | DIRECT | AGGREGATION | 03_doanh_thu_theo_kenh.sql |
| doanh_thu_theo_kenh.doanh_thu_vnd | stg_chuyen_di.chuyen_id | INDIRECT | JOIN | 03_doanh_thu_theo_kenh.sql |
| doanh_thu_theo_kenh.doanh_thu_vnd | stg_thanh_toan.chuyen_id | INDIRECT | JOIN | 03_doanh_thu_theo_kenh.sql |
| doanh_thu_theo_kenh.doanh_thu_vnd | stg_chuyen_di.kenh | INDIRECT | GROUP_BY | 03_doanh_thu_theo_kenh.sql |
| dac_trung_tai_xe.tai_xe_id | chuyen_di.tai_xe_id | DIRECT | IDENTITY | 04_dac_trung_tai_xe.sql |
| dac_trung_tai_xe.so_chuyen_dat | chuyen_di.chuyen_id | DIRECT | AGGREGATION | 04_dac_trung_tai_xe.sql |
| dac_trung_tai_xe.so_chuyen_dat | chuyen_di.tai_xe_id | INDIRECT | FILTER | 04_dac_trung_tai_xe.sql |
| dac_trung_tai_xe.ty_le_huy | chuyen_di.trang_thai | INDIRECT | CONDITIONAL | 04_dac_trung_tai_xe.sql |
| dac_trung_tai_xe.gia_tb_vnd | chuyen_di.gia_cuoc_vnd | DIRECT | AGGREGATION | 04_dac_trung_tai_xe.sql |
| dac_trung_tai_xe.gia_tb_vnd | chuyen_di.trang_thai | INDIRECT | CONDITIONAL | 04_dac_trung_tai_xe.sql |
| dac_trung_tai_xe.chuyen_cuoi_luc | chuyen_di.ket_thuc_luc | DIRECT | AGGREGATION | 04_dac_trung_tai_xe.sql |
| dac_trung_tai_xe.gia_tb_vnd | chuyen_di.tai_xe_id | INDIRECT | GROUP_BY | 04_dac_trung_tai_xe.sql |

## Phân tích tác động

> Chọn một thay đổi có thật ở nguồn (ví dụ hệ thống thanh toán bắt đầu ghi một phần `so_tien` theo nghìn đồng,
> hoặc ứng dụng thêm giá trị mới cho `trang_thai`). Lần theo bảng lineage ở trên tới các cột cuối cùng.

**Thay đổi:** Đối tác `HK02` truyền 15 giao dịch trong `thanh_toan` với `don_vi = 'nghin_VND'` và `so_tien` tính theo nghìn đồng (ví dụ `160` thay vì `160000`), đồng thời 4 chuyến ở `chuyen_di.gia_cuoc_vnd` cũng bị ghi theo nghìn đồng (ví dụ `47` thay vì `47000`).
**Cột hạ nguồn bị ảnh hưởng:** `stg_thanh_toan.so_tien` → `doanh_thu_theo_kenh.doanh_thu_vnd` (bước 3 cộng trực tiếp `SUM(t.so_tien)` mà không lọc/quy đổi `don_vi`, làm doanh thu kênh `doi_tac` sụt hụt gần 1.000 lần ở các giao dịch này); và `chuyen_di.gia_cuoc_vnd` → `stg_chuyen_di.gia_cuoc_vnd` (bước 1) cùng `dac_trung_tai_xe.gia_tb_vnd` (bước 4 tính `AVG` làm tụt giá cước trung bình của tài xế).
**Báo cho:** Trưởng phòng Tài chính (owner `thanh_toan.don_vi`, `thanh_toan.so_tien`, `chuyen_di.gia_cuoc_vnd`), Giám đốc Kinh doanh (người đọc dashboard `doanh_thu_theo_kenh`), Trưởng phòng Marketing / Đối tác (phụ trách kênh đối tác `HK02`), và Nhóm Khoa học dữ liệu (vận hành mô hình trên `dac_trung_tai_xe`).
**Chặn, cảnh báo hay cách ly:** chặn đối với pipeline doanh thu (`DQ-R09`, `DQ-R10`) trước khi nạp sang `doanh_thu_theo_kenh`, và cách ly các dòng `chuyen_di.gia_cuoc_vnd` sai đơn vị (`DQ-R08`) để xác minh với đối tác `HK02`.
**Vì sao:** `doanh_thu_theo_kenh` phục vụ trực tiếp quyết định điều hành của Giám đốc Kinh doanh và đối soát tài chính mỗi sáng 06:00; nếu chỉ cảnh báo, số liệu tổng tiền cộng lẫn `VND` và `nghin_VND` sẽ báo cáo doanh thu kênh đối tác giảm ảo nghiêm trọng, dẫn tới quyết định cắt nhầm ngân sách hoặc đối soát sai công nợ.

## Chất lượng cho mô hình

> Bước 4 do nhóm Khoa học dữ liệu chạy mỗi thứ Hai để chấm điểm tài xế (xếp chuyến ưu tiên, thưởng tuần).

**Đặc trưng nào bị lỗi tuần 48 làm sai, và sai theo hướng nào:** (1) `gia_tb_vnd` bị kéo thấp bất thường bởi các dòng `gia_cuoc_vnd` ghi theo nghìn đồng (`47`), giá âm (`-45000`) hoặc chuyến miễn phí `FREE100` (`0`); (2) `ty_le_huy` bị tính thấp giả tạo với các chuyến ghi sai chuẩn `trang_thai = 'hoan thanh'` hoặc biến thể khác (vì biểu thức `CASE WHEN trang_thai = 'huy' THEN 1.0 ELSE 0.0 END` gán `0.0` cho mọi giá trị khác `'huy'`); (3) `so_chuyen_dat` bị tách đôi cho tài xế có hậu tố trùng lặp như `TX0041-B` và bị đếm thừa ở các mã `chuyen_id` trùng lặp; (4) `chuyen_cuoi_luc` bị đẩy vọt sang tương lai bởi các bản ghi `ket_thuc_luc` lớn hơn thời điểm trích.
**Lệch giữa lúc huấn luyện và lúc chạy:** Bước 4 (`04_dac_trung_tai_xe.sql`) đọc thẳng bảng gốc `chuyen_di` thay vì đọc qua bảng đã lọc/làm sạch `stg_chuyen_di` ở bước 1. Nếu tập dữ liệu lịch sử dùng lúc huấn luyện đã được làm sạch (chuẩn hóa `trang_thai`, gộp mã `TX...-B`, loại giá âm/nhầm đơn vị và khử trùng `chuyen_id`), hoặc nếu Data Engineering chỉ sửa logic làm sạch ở `01_stg_chuyen_di.sql` mà bước 4 chạy lúc 07:00 sáng thứ Hai vẫn đọc thẳng `chuyen_di` thô, phân phối của `gia_tb_vnd`, `ty_le_huy`, `so_chuyen_dat` và `chuyen_cuoi_luc` lúc suy luận (serving) sẽ lệch hẳn so với lúc huấn luyện (train-serve skew), làm mô hình chấm sai điểm ưu tiên và thưởng tuần của tài xế.
**Quy tắc nào của nhóm nên chạy trước bước 4:** Cần chạy bộ cổng kiểm tra trên `chuyen_di` trước 07:00 thứ Hai gồm `DQ-R01`, `DQ-R02`, `DQ-R08` (đầy đủ, không âm và đúng đơn vị `gia_cuoc_vnd`), `DQ-R03`, `DQ-R04` (chuẩn hóa danh mục `trang_thai` và thứ tự thời gian `ket_thuc_luc`), `DQ-R05`, `DQ-R06` (đầy đủ và đúng định dạng `tai_xe_id` không hậu tố `-B`), và `DQ-R12` (khử trùng `chuyen_id`).
