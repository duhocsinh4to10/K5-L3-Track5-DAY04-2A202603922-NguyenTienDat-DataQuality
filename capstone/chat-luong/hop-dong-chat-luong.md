# Hợp đồng chất lượng dữ liệu · nguồn chuyến đi và thanh toán · Cá nhân (duhocsinh4to10)

> Mốc: trước buổi Ngày 5. Hợp đồng là cam kết giữa bên sinh dữ liệu (ứng dụng, hệ thống thanh toán) và bên dùng
> (Data Engineering, báo cáo doanh thu, mô hình tài xế). Mỗi cột ghi kiểu, đơn vị hoặc định dạng, miền giá trị hợp lệ,
> mã quy tắc trong `quy-tac-cde.md` kiểm cột đó, và chiều theo chuẩn ODCS (Open Data Contract Standard):
> `accuracy`, `completeness`, `conformity`, `consistency`, `coverage`, `timeliness`, `uniqueness` (có thể ghi nhiều, cách nhau dấu phẩy).

**Bên cung cấp:** Đội phát triển ứng dụng đặt chuyến CaseCo, cổng tích hợp đối tác (ví dụ HK02, TT03, KS01) và hệ thống cổng thanh toán
**Bên sử dụng:** Data Engineering (vận hành pipeline), Giám đốc Kinh doanh & Phòng Tài chính (dashboard doanh thu ngày), Nhóm Khoa học dữ liệu (mô hình chấm điểm tài xế)
**Owner hợp đồng (chức danh):** Trưởng phòng Tài chính

| Cột | Kiểu | Đơn vị hoặc định dạng | Miền giá trị hợp lệ | Quy tắc (mã) | Chiều ODCS |
|---|---|---|---|---|---|
| chuyen_di.gia_cuoc_vnd | INTEGER | Đồng Việt Nam (VND), số nguyên | Chuyến hoan_thanh không dùng FREE100: >= 5000; có FREE100: = 0; chuyến huy: NULL | DQ-R01, DQ-R02, DQ-R08 | completeness, conformity, accuracy |
| chuyen_di.trang_thai | TEXT | Chuỗi chữ thường có gạch dưới (snake_case) | Thuộc {'hoan_thanh', 'huy'}; khi hoan_thanh thì ket_thuc_luc >= dat_luc | DQ-R03, DQ-R04 | conformity, consistency |
| chuyen_di.tai_xe_id | TEXT | Mã TX kèm 4 chữ số (TX0000–TX9999) | Khớp mẫu TX[0-9][0-9][0-9][0-9], không rỗng khi hoan_thanh, không hậu tố -B | DQ-R05, DQ-R06 | completeness, conformity, uniqueness |
| chuyen_di.kenh | TEXT | Mã danh mục kênh chữ thường | Thuộc {'ung_dung', 'doi_tac', 'doanh_nghiep'} | DQ-R07 | conformity |
| thanh_toan.so_tien | INTEGER | Đồng Việt Nam (VND), số nguyên | Số nguyên dương (> 0) và khớp chuyen_di.gia_cuoc_vnd khi don_vi = 'VND' | DQ-R10 | consistency, accuracy |
| thanh_toan.don_vi | TEXT | Mã tiền tệ viết hoa | Chỉ nhận 'VND' (không nhận 'nghin_VND' hoặc NULL) | DQ-R09 | conformity |

## Thay đổi và vi phạm

**Số ngày báo trước khi đổi kiểu hoặc đơn vị:** 14
**Khi bên cung cấp vi phạm hợp đồng, ai quyết định chặn pipeline:** Trưởng phòng Tài chính (với dữ liệu giá cước và thanh toán) hoặc Trưởng phòng Vận hành (với dữ liệu trạng thái chuyến và tài xế)
**dbt contract có bắt được đổi đơn vị không:** Không. dbt model contract chỉ kiểm tra tên cột, kiểu dữ liệu vật lý (ví dụ INTEGER) và ràng buộc cơ bản lúc build; nếu đối tác HK02 đổi so_tien từ 160000 (VND) sang 160 (nghìn VND) thì 160 vẫn là kiểu INTEGER hợp lệ nên dbt contract vẫn cho qua. Chỉ phần miền giá trị hợp lệ, quy tắc kiểm tra cột đơn vị (DQ-R09), quy tắc ngưỡng hợp lý (DQ-R08: gia_cuoc_vnd >= 5000) và đối chiếu chéo hai bảng (DQ-R10) trong hợp đồng chất lượng dữ liệu mới phát hiện được lỗi đổi đơn vị.

> Gợi ý cho câu cuối: dbt model contract kiểm tên cột và kiểu dữ liệu lúc build. Nếu `so_tien` vẫn là số nguyên
> nhưng tính theo nghìn đồng thì sao? Phần nào của hợp đồng ở trên mới bắt được?
