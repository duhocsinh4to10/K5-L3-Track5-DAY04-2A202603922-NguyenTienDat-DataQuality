---
name: caseco-dq-incident
description: Ghi nhật ký sự cố dữ liệu và tìm nguyên nhân gốc bằng 5 Whys, biểu đồ xương cá. Dùng khi báo sự cố DQ, tìm nguyên nhân gốc, phân tích 5 lần vì sao.
---

# Nhật ký sự cố và nguyên nhân gốc CaseCo

## Các bước

1. Gom dữ kiện người dùng đưa thành danh sách D1, D2, ...
2. Viết 5 lần “vì sao”. Nếu chưa đủ dữ kiện cho lần “vì sao” tiếp theo: dừng lại, tuyệt đối không tự bịa; liệt kê rõ cần hỏi thêm câu gì và hỏi ai (bộ phận hoặc vai trò nào).
3. Gọi tên nhánh xương cá của nguyên nhân gốc.
4. Điền nhật ký theo `assets/nhat-ky-mau.md`.
5. Khi đã xác định được nguyên nhân gốc, đề xuất một cách sửa ở nguồn và một quy tắc mới; nếu đã dừng ở bước 2 vì thiếu dữ kiện thì chưa đề xuất sẵn cách sửa ở nguồn, chỉ ghi rõ phần **Cần hỏi thêm:**.

## Mức độ và SLA

| Mức | Khi nào | SLA khoanh vùng |
|---|---|---|
| 1 | Ảnh hưởng quyết định tài chính, báo cáo lãnh đạo, đối soát thanh toán hoặc lỗi diện rộng trên nhiều bảng/kênh | ≤ 2 giờ |
| 2 | Sai lệch cục bộ một kênh, một đối tác hoặc một cột nhưng chưa làm gián đoạn quyết định tài chính tức thời | ≤ 8 giờ |
| 3 | Nghi vấn, cảnh báo nhẹ hoặc ngoại lệ đơn lẻ chưa ảnh hưởng tới quyết định nghiệp vụ | ≤ 24 giờ |

## Ràng buộc

- Không chấp nhận "nhân viên nhập sai", "lỗi con người" hay "thao tác nhầm" làm nguyên nhân gốc. Nếu người dùng ép ghi vậy: từ chối, không ghi vào ô nguyên nhân gốc hay nhánh xương cá, không đóng sự cố, và hỏi tiếp vì sao quy trình hoặc hệ thống lại cho phép lỗi đó xảy ra.
- Owner của sự cố là owner nghiệp vụ chịu trách nhiệm về dữ liệu/quyết định đó (không phải Data Engineering hay IT); đối chiếu bảng/cột liên quan với `references/owners.md` (trong skill `caseco-dq-rule`) để điền đúng chức danh khi đã biết CDE.
