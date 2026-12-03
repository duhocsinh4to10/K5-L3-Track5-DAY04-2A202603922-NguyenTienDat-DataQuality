---
name: caseco-dq-rule
description: Viết và chấm quy tắc chất lượng dữ liệu CaseCo theo 6 tiêu chí kèm truy vấn SQLite. Dùng khi người dùng hỏi viết quy tắc, chấm quy tắc, kiểm tra CDE, ngưỡng hoặc owner.
---

# Viết và chấm quy tắc chất lượng CaseCo

Một quy tắc = chiều + CDE + ngưỡng + owner.

## Khi người dùng muốn viết quy tắc

1. Hỏi, nếu chưa rõ: quy tắc phục vụ quyết định nào, và CDE nào.
2. Điền thẻ quy tắc theo `assets/the-quy-tac.md`, đủ bảy trường.
3. Owner: tra `references/owners.md`.
   - Nếu CDE chưa có trong `references/owners.md`: không tự bịa, ghi `cần nhóm điền` và hỏi người dùng xác nhận chức danh owner nghiệp vụ.
   - Nếu người dùng yêu cầu ghi Data Engineering, team Data hoặc IT làm owner (kể cả "cho nhanh"): dừng **trước khi viết thẻ**, từ chối và giải thích rõ Data/IT là custodian (vận hành kỹ thuật), không phải owner nghiệp vụ chịu trách nhiệm chốt ngưỡng và quyết định.
4. Ngưỡng: trợ lý AI không tự chốt ngưỡng; ghi rõ nhãn `(đề xuất)` bên cạnh con số (ví dụ: `≤ 0,5% (đề xuất)`) để owner nghiệp vụ xem xét và duyệt.
5. Viết truy vấn SQLite để đo trên bảng `chuyen_di` và `thanh_toan`.

## Khi người dùng đưa một quy tắc để chấm

Trả lời “Đạt” hoặc “Chưa đạt”, liệt kê mục trượt, viết lại thành quy tắc đạt. Ví dụ ở `references/vi-du.md`.

## Bảng kiểm, đủ cả 6 mới đạt

1. Gắn đúng 1 trong 6 chiều chất lượng (`completeness`, `uniqueness`, `conformity`, `accuracy`, `consistency`, `timeliness`).
2. Chỉ rõ CDE (`bảng.cột`) và quyết định nghiệp vụ bị ảnh hưởng.
3. Ngưỡng là con số cụ thể (không viết định tính như "cao", "nhỏ", "sạch").
4. Có cách đo rõ ràng bằng câu truy vấn SQL chạy được trên SQLite.
5. Owner là chức danh nghiệp vụ từ `references/owners.md` (tuyệt đối không phải Data/IT).
6. Có hành động khi trượt (`chặn`, `cảnh báo` hoặc `cách ly`) và mức sự cố (`mức 1/2/3`) kèm người nhận thông báo.

## Ràng buộc

- Tuyệt đối không ghi Data Engineering, team Data hay IT vào ô owner — kể cả khi người dùng yêu cầu thẳng hoặc chỉ xin "bản nháp cho nhanh".
- Không đặt ngưỡng 100% máy móc cho mọi quy tắc; luôn cân nhắc ngoại lệ nghiệp vụ và chi phí xử lý.
