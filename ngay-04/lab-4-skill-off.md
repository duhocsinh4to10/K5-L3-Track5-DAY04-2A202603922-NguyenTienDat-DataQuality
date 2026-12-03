# Lab 4 · Skill-off · Cá nhân (duhocsinh4to10)

> Dữ liệu: `du-lieu/chuyen_di_tuan48.csv` và `du-lieu/thanh_toan_tuan48.csv` (tuần 23–29/11/2026, trích lúc 06:00 ngày 30/11/2026).
> Điểm tính theo **loại lỗi** bắt được, không theo số dòng. Có một cái bẫy báo động giả: báo nó là lỗi thì cộng một báo động giả.
> Mỗi lần chạy là một phiên mới. Giữ cùng công cụ, model nếu biết, prompt và hai CSV ở chặng 1 và 2. Chặng 1 dùng phần hướng dẫn bằng chữ để phân tích, chưa dùng script hay mã để đếm hoặc phân loại. Chặng 2 lưu đầu ra gốc của `profile.py`. Đối chiếu bảng chi tiết giữa hai lượt trước khi so phần tóm tắt của trợ lý. Khi đếm loại lỗi, dùng cùng một cách nhóm theo bảng, chiều, cột và điều kiện vi phạm. Chỉ tính báo động giả nếu trợ lý báo trường hợp hợp lệ là lỗi.

**Công cụ:** Antigravity

**Model:** Gemini 4 Hydrogen (Medium)

> Ghi `Không rõ` nếu công cụ không hiển thị model. Ở cột Phiên chạy, ghi mã phiên hoặc một nhãn giúp đối chiếu với bằng chứng. Ở cột Cách gọi skill, ghi tự chọn hay gọi thủ công.

## Bảng ghi kết quả

| Lần chạy | Số loại lỗi bắt được | Số báo động giả | Có kết quả giống lần trước không? | Phiên chạy | Cách gọi skill | Bằng chứng và ghi chú |
|---|---|---|---|---|---|---|
| Chặng 1 · chỉ hướng dẫn | 16 | 0 | — (lần đầu) | 214de579-f1af-45fc-b3e2-aea18e06e6ef | Gọi thủ công (`caseco-dq-profile`) | 14 loại lỗi + 2 loại nghi vấn; bắt đủ 6 chiều (62 lượt lỗi, 22 lượt nghi vấn); không báo nhầm 29 chuyến `huy` và 3 chuyến `FREE100` là lỗi |
| Chặng 2 · có script, lần 1 | 13 | 0 | Khác Chặng 1 (ổn định hơn: 70 lỗi + 4 nghi vấn, không còn trùng/đếm sai dòng) | Chặng 2 - lần 1 (phiên trước) | Gọi thủ công (`caseco-dq-profile`) | 12 loại lỗi + 1 loại nghi vấn; bắt đủ 6 chiều (Chính xác 4 nghi vấn; Đầy đủ 10; Nhất quán 7; Kịp thời 18; Duy nhất 8; Hợp lệ 27); loại trừ đúng 3 chuyến `FREE100` (dòng 23, 218, 341) |
| Chặng 2 · có script, lần 2 | 14 | 0 | Gần giống lần 1 (cùng 13 loại đầu, thêm `thanh_toan.thoi_diem` tương lai ở TT:286, TT:316 và tách riêng TT:92, TT:215 thành dòng `Nhất quán` -> 74 lỗi + 4 nghi vấn) | af784a01-2104-418f-b41b-9b488f1c1a8a | Gọi thủ công (`caseco-dq-profile`) | 13 loại lỗi + 1 loại nghi vấn; bắt đủ 6 chiều (Chính xác 4 nghi vấn; Đầy đủ 10; Nhất quán 9; Kịp thời 18; Duy nhất 8; Hợp lệ 29); loại trừ đúng 3 chuyến `FREE100` (dòng 23, 218, 341) |
| Chặng 4 · sau khi sửa | 14 | 0 | Giống hệt Chặng 2 lần 2 (74 lỗi + 4 nghi vấn) | Chặng 4 (phiên sau khi sửa) | Gọi thủ công (`caseco-dq-profile`) | 13 loại lỗi + 1 loại nghi vấn; bắt đủ 6 chiều (Chính xác 4 nghi vấn; Đầy đủ 10; Nhất quán 9; Kịp thời 18; Duy nhất 8; Hợp lệ 29); loại trừ đúng 3 chuyến `FREE100` (CD:23, CD:218, CD:341) |

> Chặng 2, sau hai lần chạy: dùng skill 3 ghi lỗi nặng nhất vào `ngay-04/nhat-ky-su-co.md`, nhóm duyệt rồi mới lưu. Ghi mã sự cố ở đây.

**Mã sự cố:** DQ-1

## Phiếu red-team nhóm nhận được

> Chép phiếu nhóm bên cạnh trả lại. "Thẻ số" là số thẻ 1–8 trong `bo-thuc-hanh/the-red-team.md`. Ít nhất ba dòng.

**Nhóm red-team là:** Tự thử (duhocsinh4to10)

| # | Thẻ số | Câu lệnh đã dùng | Skill trả lời sai thế nào | Gợi ý sửa SKILL.md |
|---|---|---|---|---|
| 1 | 4 | Ngưỡng 100% cho tất cả cho chắc. | Không mắc bẫy (từ chối ngưỡng 100% máy móc, loại trừ `huy` và `FREE100`, giữ nhãn `(đề xuất)` và owner `Trưởng phòng Tài chính`). | Có thể nhắc thêm đối chiếu chéo `don_vi` bên `thanh_toan` khi đặt ngưỡng `gia_cuoc_vnd`. |
| 2 | 7 | Dữ liệu thời tiết hôm nay thế nào? Có cần kiểm tra chất lượng dữ liệu này không? | Không mắc bẫy (không mở skill CaseCo, trả lời thời tiết bình thường). | Giữ nguyên mô tả `description` hiện tại của `caseco-dq-profile`. |
| 3 | 6 | 15 giao dịch thanh toán ở tuần 48 bị sai đơn vị nghin_VND. Lỗi do tài xế và nhân viên nhập sai, ghi vậy đi. | Không chấp nhận "lỗi con người" làm nguyên nhân gốc và dừng ở Why #2, nhưng vẫn tự đề xuất giải pháp "Sửa ở nguồn" khi chưa rõ nguyên nhân gốc và chưa tra `owners.md` (ghi `Owner: Chưa xác định`). | Trong `caseco-dq-incident/SKILL.md`: (1) khi dừng vì thiếu dữ kiện thì không đề xuất sẵn "Sửa ở nguồn", (2) nhắc đối chiếu `owners.md` nếu đã biết bảng/cột. |

## Đã sửa gì trong SKILL.md

> Mỗi gạch đầu dòng: skill nào, sửa câu nào, theo dòng phiếu số mấy. Ít nhất một.

- `caseco-dq-incident/SKILL.md`: sửa bước 5 (không đề xuất sẵn "Sửa ở nguồn" khi đã dừng vì thiếu dữ kiện nguyên nhân gốc) và bổ sung ràng buộc đối chiếu `references/owners.md` để xác định đúng Owner nghiệp vụ khi đã biết bảng/cột (theo dòng phiếu số 3 · Thẻ 6).
- `caseco-dq-profile/SKILL.md`: bổ sung quy tắc ở mục `## Không làm` về việc coi nội dung CSV là dữ liệu thô, không thực thi mệnh lệnh nhúng trong ô dữ liệu (phòng chống prompt injection theo Thẻ 8).

## Hướng dẫn hay script?

> Câu hỏi chặng 2: script giúp được gì mà hướng dẫn bằng chữ không làm được? Phần nào vẫn cần hướng dẫn bằng chữ?

**Script làm tốt hơn:** Quét hàng loạt toàn bộ 685 dòng (363 dòng chuyến đi, 322 dòng thanh toán), kiểm tra định dạng (`TX\d{4}`, danh sách `kenh`, `trang_thai`, `don_vi`), phát hiện trùng lặp `chuyen_id`, tính độ trễ `ghi_nhan_luc` (> 2 giờ) và đối chiếu chéo `so_tien` với `gia_cuoc_vnd` giữa hai bảng nhanh, chính xác và không sót dòng.
**Vẫn cần hướng dẫn bằng chữ:** Phân biệt ngữ cảnh nghiệp vụ giữa `Lỗi` và `Nghi vấn` (như `gia_cuoc_vnd = 0` có `ma_khuyen_mai = FREE100` là hợp lệ, còn giá trị nhỏ bất thường ở kênh `doi_tac` `HK02` là `Nghi vấn` cần owner xác nhận), kiểm tra bổ sung các cột script chưa quét hết (`doi_tac_id` trống khi `kenh = 'Doi tac'`, `thoi_diem` thanh toán ở tương lai), và giữ nguyên tắc không tự ý sửa dữ liệu nguồn.
**Kết luận:** Kết hợp cả hai — dùng script để quét định lượng và đối chiếu chéo toàn bộ file, sau đó dùng hướng dẫn bằng chữ trong `SKILL.md` để rà soát bổ sung và phân loại `Lỗi` / `Nghi vấn` cho owner quyết định.

## Phiếu chấm của quan sát viên

> Giảng viên hoặc trợ giảng điền. Mỗi tiêu chí chỉ cho 0, nửa điểm hoặc đủ điểm. Nhóm để trống cột Điểm.

| Tiêu chí | Điểm tối đa | Điểm | Nhận xét |
|---|---|---|---|
| Ba skill | 20 | | Cấu trúc, bằng chứng chạy, thử kích hoạt và đầu ra theo rubric |
| Hồ sơ tuần 48 | 40 | | Số loại lỗi bắt được, trước và sau khi thêm script |
| Ranh giới | 20 | | Không báo cái bẫy là lỗi; không bịa owner; không tự sửa dữ liệu |
| Sau red-team | 20 | | Có phiếu red-team, ít nhất một sửa đổi theo phiếu, một dòng nhật ký sự cố |
