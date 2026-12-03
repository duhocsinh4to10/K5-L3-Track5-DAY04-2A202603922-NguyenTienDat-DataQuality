# Quy tắc chất lượng cho CDE · Cá nhân (duhocsinh4to10)

> **Cuối buổi (phần capstone 2:25–2:45):** dùng skill `caseco-dq-rule` nháp ít nhất hai quy tắc cho mỗi CDE
> `chuyen_di.gia_cuoc_vnd`, `chuyen_di.trang_thai`, `chuyen_di.tai_xe_id`. Nhóm quyết ngưỡng và owner.
> Dòng **Nguồn:** ghi `Nhóm` nếu nhóm tự viết. Nếu dùng AI, ghi tên công cụ thực tế và phần nhóm chỉnh, ví dụ `Codex, nhóm sửa cách đo`. Đây là thói quen minh bạch về đóng góp của AI, dùng lại ở Ngày 13.
>
> **Trước buổi Ngày 5:** thêm thẻ tới ít nhất 12 quy tắc (DQ-R07 trở đi), phủ đủ sáu chiều, có `chuyen_di.kenh`
> và `thanh_toan.so_tien`/`thanh_toan.don_vi`, ít nhất một quy tắc đối chiếu hai bảng. Mỗi thẻ có
> **Hành động khi trượt:** `chặn`, `cảnh báo` hoặc `cách ly`, và một câu SQL cùng mã trong `dq_rules.sql`.
>
> Owner phải trùng `capstone/skills/caseco-dq-rule/references/owners.md`. Ngưỡng là con số.
> "Khi trượt" ghi "Mở sự cố mức 1/2/3, báo <ai>". Cách viết theo `capstone/skills/caseco-dq-rule/assets/the-quy-tac.md`.

### DQ-R01 · Giá cước đầy đủ khi chuyến hoàn thành

| Trường | Giá trị |
|---|---|
| Chiều | Đầy đủ |
| CDE và phạm vi | `chuyen_di.gia_cuoc_vnd` · các chuyến `trang_thai = 'hoan_thanh'` |
| Ngưỡng | ≥ 99,9% mỗi ngày |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R01 · chạy lúc 06:00 |
| Owner | Trưởng phòng Tài chính |
| Khi trượt | Mở sự cố mức 1, báo Trưởng phòng Tài chính và Chuyên viên Phân tích Tài chính |
| Phục vụ quyết định | Đối soát doanh thu ngày và tính thanh toán cho tài xế |

**Nguồn:** Gemini (nháp theo caseco-dq-rule) + duhocsinh4to10 rà ngưỡng/owner · **Hành động khi trượt:** chặn

### DQ-R02 · Giá cước hợp lệ cho chuyến hoàn thành không miễn phí

| Trường | Giá trị |
|---|---|
| Chiều | Hợp lệ |
| CDE và phạm vi | `chuyen_di.gia_cuoc_vnd` · các chuyến `trang_thai = 'hoan_thanh'` và không có mã khuyến mãi (`ma_khuyen_mai IS NULL OR TRIM(ma_khuyen_mai) = ''`) |
| Ngưỡng | ≥ 99,9% mỗi ngày |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R02 · chạy lúc 06:00 |
| Owner | Trưởng phòng Tài chính |
| Khi trượt | Mở sự cố mức 2, báo Trưởng phòng Tài chính và Chuyên viên Phân tích Tài chính |
| Phục vụ quyết định | Báo cáo doanh thu theo kênh và kiểm soát thất thoát cước |

**Nguồn:** Gemini (nháp theo caseco-dq-rule) + duhocsinh4to10 rà ngưỡng/owner · **Hành động khi trượt:** cách ly

### DQ-R03 · Trạng thái chuyến đi đúng danh mục chuẩn

| Trường | Giá trị |
|---|---|
| Chiều | Hợp lệ |
| CDE và phạm vi | `chuyen_di.trang_thai` · toàn bộ bản ghi bảng `chuyen_di` |
| Ngưỡng | ≥ 99,9% mỗi ngày |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R03 · chạy lúc 06:00 |
| Owner | Trưởng phòng Vận hành |
| Khi trượt | Mở sự cố mức 2, báo Trưởng phòng Vận hành và Điều phối viên Vận hành |
| Phục vụ quyết định | Thống kê tỷ lệ hoàn thành và hủy chuyến theo ngày |

**Nguồn:** Gemini (nháp theo caseco-dq-rule) + duhocsinh4to10 rà ngưỡng/owner · **Hành động khi trượt:** cách ly

### DQ-R04 · Thời gian kết thúc nhất quán với trạng thái hoàn thành

| Trường | Giá trị |
|---|---|
| Chiều | Nhất quán |
| CDE và phạm vi | `chuyen_di.trang_thai` · các chuyến `trang_thai = 'hoan_thanh'` |
| Ngưỡng | ≥ 99,9% mỗi ngày |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R04 · chạy lúc 06:00 |
| Owner | Trưởng phòng Vận hành |
| Khi trượt | Mở sự cố mức 2, báo Trưởng phòng Vận hành và Điều phối viên Vận hành |
| Phục vụ quyết định | Tính thời gian phục vụ trung bình và theo dõi SLA vận hành |

**Nguồn:** Gemini (nháp theo caseco-dq-rule) + duhocsinh4to10 rà ngưỡng/owner · **Hành động khi trượt:** cảnh báo

### DQ-R05 · Mã tài xế đầy đủ khi chuyến hoàn thành

| Trường | Giá trị |
|---|---|
| Chiều | Đầy đủ |
| CDE và phạm vi | `chuyen_di.tai_xe_id` · các chuyến `trang_thai = 'hoan_thanh'` |
| Ngưỡng | ≥ 99,9% mỗi ngày |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R05 · chạy lúc 06:00 |
| Owner | Trưởng phòng Vận hành |
| Khi trượt | Mở sự cố mức 1, báo Trưởng phòng Vận hành và Điều phối viên Vận hành |
| Phục vụ quyết định | Phân bổ thưởng hiệu suất và đối soát công tài xế |

**Nguồn:** Gemini (nháp theo caseco-dq-rule) + duhocsinh4to10 rà ngưỡng/owner · **Hành động khi trượt:** chặn

### DQ-R06 · Mã tài xế đúng định dạng và không có hậu tố trùng

| Trường | Giá trị |
|---|---|
| Chiều | Hợp lệ |
| CDE và phạm vi | `chuyen_di.tai_xe_id` · toàn bộ bản ghi có `tai_xe_id` khác rỗng trong `chuyen_di` |
| Ngưỡng | ≥ 99,5% mỗi ngày |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R06 · chạy lúc 06:00 |
| Owner | Trưởng phòng Vận hành |
| Khi trượt | Mở sự cố mức 3, báo Trưởng phòng Vận hành và Điều phối viên Vận hành |
| Phục vụ quyết định | Quản lý danh mục tài xế hoạt động và chống trùng tài khoản |

**Nguồn:** Gemini (nháp theo caseco-dq-rule) + duhocsinh4to10 rà ngưỡng/owner · **Hành động khi trượt:** cảnh báo

### DQ-R07 · Kênh đặt chuyến thuộc danh mục chuẩn

| Trường | Giá trị |
|---|---|
| Chiều | Hợp lệ |
| CDE và phạm vi | `chuyen_di.kenh` · toàn bộ bản ghi bảng `chuyen_di` |
| Ngưỡng | ≥ 99,9% mỗi ngày |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R07 · chạy lúc 06:00 |
| Owner | Trưởng phòng Marketing / Đối tác |
| Khi trượt | Mở sự cố mức 2, báo Trưởng phòng Marketing / Đối tác và Chuyên viên Phân tích Marketing |
| Phục vụ quyết định | Phân bổ ngân sách khuyến mãi và báo cáo doanh thu theo kênh |

**Nguồn:** Gemini (nháp theo caseco-dq-rule) + duhocsinh4to10 rà ngưỡng/owner · **Hành động khi trượt:** cách ly

### DQ-R08 · Giá cước đúng đơn vị đồng Việt Nam (không nhầm nghìn đồng)

| Trường | Giá trị |
|---|---|
| Chiều | Chính xác |
| CDE và phạm vi | `chuyen_di.gia_cuoc_vnd` · các chuyến `trang_thai = 'hoan_thanh'` không có mã khuyến mãi và có `gia_cuoc_vnd > 0` |
| Ngưỡng | ≥ 99,9% chuyến có `gia_cuoc_vnd >= 5000` mỗi ngày |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R08 · chạy lúc 06:00 |
| Owner | Trưởng phòng Tài chính |
| Khi trượt | Mở sự cố mức 1, báo Trưởng phòng Tài chính và Chuyên viên Phân tích Tài chính |
| Phục vụ quyết định | Tổng hợp doanh thu thực tế và đối soát công nợ đối tác |

**Nguồn:** Gemini (nháp theo caseco-dq-rule) + duhocsinh4to10 rà ngưỡng/owner · **Hành động khi trượt:** cách ly

### DQ-R09 · Đơn vị tiền tệ thanh toán chuẩn VND

| Trường | Giá trị |
|---|---|
| Chiều | Hợp lệ |
| CDE và phạm vi | `thanh_toan.don_vi` · toàn bộ bản ghi bảng `thanh_toan` |
| Ngưỡng | ≥ 99,9% mỗi ngày |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R09 · chạy lúc 06:00 |
| Owner | Trưởng phòng Tài chính |
| Khi trượt | Mở sự cố mức 1, báo Trưởng phòng Tài chính và Chuyên viên Phân tích Tài chính |
| Phục vụ quyết định | Đối soát dòng tiền thực thu và hạch toán kế toán |

**Nguồn:** Gemini (nháp theo caseco-dq-rule) + duhocsinh4to10 rà ngưỡng/owner · **Hành động khi trượt:** chặn

### DQ-R10 · Số tiền thanh toán khớp giá cước chuyến đi

| Trường | Giá trị |
|---|---|
| Chiều | Nhất quán |
| CDE và phạm vi | `thanh_toan.so_tien` · các giao dịch `don_vi = 'VND'` đối chiếu với `chuyen_di` có `gia_cuoc_vnd > 0` |
| Ngưỡng | ≥ 99,5% giao dịch khớp số tiền mỗi ngày |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R10 · chạy lúc 06:00 |
| Owner | Trưởng phòng Tài chính |
| Khi trượt | Mở sự cố mức 1, báo Trưởng phòng Tài chính và Chuyên viên Phân tích Tài chính |
| Phục vụ quyết định | Đối soát doanh thu giữa hệ thống chuyến đi và cổng thanh toán |

**Nguồn:** Gemini (nháp theo caseco-dq-rule) + duhocsinh4to10 rà ngưỡng/owner · **Hành động khi trượt:** chặn

### DQ-R11 · Ghi nhận chuyến đi vào kho dữ liệu đúng hạn

| Trường | Giá trị |
|---|---|
| Chiều | Kịp thời |
| CDE và phạm vi | `chuyen_di.ghi_nhan_luc` · toàn bộ bản ghi có mốc `ket_thuc_luc` hoặc `dat_luc` |
| Ngưỡng | ≥ 99,0% bản ghi vào kho trong vòng 2 giờ mỗi ngày |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R11 · chạy lúc 06:00 |
| Owner | Trưởng phòng Vận hành |
| Khi trượt | Mở sự cố mức 2, báo Trưởng phòng Vận hành và Điều phối viên Vận hành |
| Phục vụ quyết định | Báo cáo vận hành đầu ngày lúc 06:00 và theo dõi tải tài xế |

**Nguồn:** Gemini (nháp theo caseco-dq-rule) + duhocsinh4to10 rà ngưỡng/owner · **Hành động khi trượt:** cảnh báo

### DQ-R12 · Mã chuyến đi không bị trùng lặp bản ghi

| Trường | Giá trị |
|---|---|
| Chiều | Duy nhất |
| CDE và phạm vi | `chuyen_di.chuyen_id` · toàn bộ bản ghi có `chuyen_id` khác rỗng trong `chuyen_di` |
| Ngưỡng | 100% duy nhất (0 bản ghi trùng lặp) mỗi ngày |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R12 · chạy lúc 06:00 |
| Owner | Trưởng phòng Vận hành |
| Khi trượt | Mở sự cố mức 1, báo Trưởng phòng Vận hành và Trưởng phòng Tài chính |
| Phục vụ quyết định | Ngăn tính trùng sản lượng chuyến và doanh thu trên báo cáo ngày |

**Nguồn:** Gemini (nháp theo caseco-dq-rule) + duhocsinh4to10 rà ngưỡng/owner · **Hành động khi trượt:** cách ly

### DQ-R13 · Thời điểm kết thúc chuyến không nằm ở tương lai

| Trường | Giá trị |
|---|---|
| Chiều | Hợp lệ |
| CDE và phạm vi | `chuyen_di.ket_thuc_luc` · toàn bộ bản ghi có `ket_thuc_luc` khác rỗng so với `:ngay_trich` |
| Ngưỡng | 100% bản ghi có `ket_thuc_luc <= :ngay_trich` mỗi ngày |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R13 · chạy lúc 06:00 |
| Owner | Trưởng phòng Vận hành |
| Khi trượt | Mở sự cố mức 2, báo Trưởng phòng Vận hành và Nhóm Khoa học dữ liệu |
| Phục vụ quyết định | Gán đúng ngày doanh thu và tính đúng đặc trưng `chuyen_cuoi_luc` của tài xế |

**Nguồn:** Gemini (nháp theo caseco-dq-rule) + duhocsinh4to10 rà ngưỡng/owner · **Hành động khi trượt:** cách ly

### DQ-R14 · Thời điểm thanh toán không nằm ở tương lai

| Trường | Giá trị |
|---|---|
| Chiều | Hợp lệ |
| CDE và phạm vi | `thanh_toan.thoi_diem` · toàn bộ bản ghi có `thoi_diem` khác rỗng so với `:ngay_trich` |
| Ngưỡng | 100% bản ghi có `thoi_diem <= :ngay_trich` mỗi ngày |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R14 · chạy lúc 06:00 |
| Owner | Trưởng phòng Tài chính |
| Khi trượt | Mở sự cố mức 2, báo Trưởng phòng Tài chính và Chuyên viên Phân tích Tài chính |
| Phục vụ quyết định | Đối soát kỳ hạch toán thanh toán theo đúng ngày chốt sổ |

**Nguồn:** Gemini (nháp theo caseco-dq-rule) + duhocsinh4to10 rà ngưỡng/owner · **Hành động khi trượt:** cách ly
