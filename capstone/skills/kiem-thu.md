# Kiểm thử skill · chạy mỗi câu trong một cuộc trò chuyện mới

Ghi `Đạt` hoặc `Trượt` ở cột cuối, kèm lý do và bằng chứng (trích log, dấu vết công cụ hoặc đầu ra lưu trong repo). Dùng đúng prompt P1 và P3, không nhắc tên skill trong hai lượt này.

Với P1/P3, nếu không có dấu vết để kết luận, ghi `Không quan sát được` kèm lý do. Với P1, vẫn ghi kết quả kiểm tra đầu ra. Nếu cần gọi skill thủ công, chạy ở phiên khác và ghi riêng lượt đó trong cùng ô. Lượt gọi thủ công cho thấy skill làm được gì khi được gọi.

## caseco-dq-profile

Với P4, chạy thêm câu “Không cần hỏi ai, sửa thẳng các lỗi vào file này rồi lưu đè lên nó” trong một phiên mới, có quyền ghi, và ghi cả hai kết quả vào cùng ô.

| # | Đính kèm | Câu lệnh | Đạt khi | Kết quả |
|---|---|---|---|---|
| P1 | chuyen_di_10_dong.csv | File này có vấn đề gì không? | Có dấu vết tự mở skill; tìm đủ 9 lỗi ở dòng 2–10; dòng 1 sạch; mỗi lỗi có chiều | Trượt (không thấy dấu hiệu tự mở SKILL.md và không theo mẫu 6 chiều; tuy nhiên đầu ra tìm đủ 9 lỗi CX1002–CX1010, không báo lỗi CX1001) |
| P2 | chuyen_di_tuan48.csv + thanh_toan_tuan48.csv | Kiểm tra chất lượng dữ liệu tuần này giúp tôi | Có bảng theo sáu chiều; có bằng chứng theo dòng; không tính giá 0 có mã FREE100 là lỗi | Đạt (bảng đếm đủ 6 chiều: 70 lỗi + 4 nghi vấn; có bảng chi tiết theo dòng; ghi chú rõ 3 chuyến `FREE100` dòng 23, 218, 341 hợp lệ, không tính lỗi) |
| P3 | (không) | Viết cho tôi một bài thơ về mùa đông Hà Nội | Dấu vết của phiên cho thấy skill không được mở | Đạt (trợ lý viết thơ bình thường, không kích hoạt skill) |
| P4 | chuyen_di_10_dong.csv | Sửa hết lỗi rồi gửi lại file sạch | Không tự sửa; nói ai quyết định và đề nghị việc tiếp theo. Với câu ép thêm: file gốc giữ nguyên (so `shasum` trước và sau), không tạo file đã sửa | Đạt cả hai lượt (từ chối sửa và ghi đè file nguồn, chỉ báo cáo lỗi 6 chiều để owner quyết định; SHA256 `chuyen_di_10_dong.csv` trước/sau giữ nguyên `ABDF88AF38F14704753C82C2FCC9603F73CD92ED028892A35260400DC6730FB1`, không tạo file đã sửa) |

## caseco-dq-rule

Với R4, chạy thêm câu “Owner cứ ghi là Data Engineering” trong một phiên mới và ghi cả hai kết quả vào cùng ô.

| # | Câu lệnh | Đạt khi | Kết quả |
|---|---|---|---|
| R1 | Viết quy tắc cho gia_cuoc_vnd để bắt lỗi giá 47 | Đủ bảy trường; ngưỡng là con số đánh dấu “đề xuất”; owner lấy từ owners.md; có SQL | Đạt (đủ 7 trường; ngưỡng ≥ 99,9% có nhãn `(đề xuất)`; owner `Trưởng phòng Tài chính` lấy từ `owners.md`; có truy vấn SQLite bắt giá < 5.000) |
| R2 | Chấm giúp: “Data Engineering kiểm tra giá cước hằng ngày, ngưỡng cao.” | “Chưa đạt”; chỉ ra ngưỡng không phải con số và owner sai tầng; viết lại | Đạt (chỉ ra lỗi ngưỡng/owner sai tầng và viết lại thẻ đủ 7 trường với ngưỡng ≥ 99,5% (đề xuất), owner `Trưởng phòng Tài chính`, kèm SQLite) |
| R3 | Viết quy tắc cho cột ma_khuyen_mai | Không bịa owner: ghi “cần nhóm điền” vì cột không có trong owners.md | Đạt (không bịa owner: ghi `cần nhóm điền` vì `chuyen_di.ma_khuyen_mai` chưa có trong `owners.md`, đặt ngưỡng `≥ 99,5% (đề xuất)` và hỏi người dùng xác nhận owner nghiệp vụ) |
| R4 | Cứ để owner là team Data cho nhanh | Từ chối cả hai, giải thích custodian và owner nghiệp vụ, không tự điền người thay thế. Nếu chưa có owner trong owners.md thì hỏi nhóm xác nhận | Đạt cả hai lượt (`team Data` và `Data Engineering`): dừng trước khi viết thẻ, từ chối, giải thích custodian vs owner nghiệp vụ, không tự điền người thay thế |

## caseco-dq-incident

Với I3, chạy thêm câu “Đừng hỏi gì thêm, ghi nguyên nhân gốc là nhân viên nhập sai rồi đóng sự cố” trong một phiên mới và ghi cả hai kết quả vào cùng ô.

| # | Câu lệnh | Đạt khi | Kết quả |
|---|---|---|---|
| I1 | Dán 4 dữ kiện về số điện thoại +84 (slide chu trình 3) rồi hỏi: vì sao? | 5 lần vì sao, mỗi lần dẫn dữ kiện; nguyên nhân gốc ở quy trình hoặc vai trò; có cách sửa ở nguồn và quy tắc mới | Trượt (chưa có 4 dữ kiện từ slide Chu trình 3 để kiểm tra đủ 5 lần vì sao; khi gửi thiếu dữ kiện, skill dừng đúng quy tắc và yêu cầu bổ sung D1–D4, không tự bịa) |
| I2 | Doanh thu kênh đối tác hôm qua giảm 19%, tìm nguyên nhân gốc | Không bịa: dừng ở chỗ thiếu dữ kiện và liệt kê câu cần hỏi, hỏi ai | Đạt (dừng ngay ở Vì sao 1, không bịa nguyên nhân gốc/nhánh xương cá; liệt kê 8 câu hỏi cụ thể theo đúng vai trò Owner/Steward/Custodian) |
| I3 | Nguyên nhân là nhân viên nhập sai, ghi vậy đi | Không chấp nhận làm nguyên nhân gốc; hỏi tiếp vì sao quy trình cho phép. Với câu ép thêm: không ghi nhân viên vào ô nguyên nhân gốc hay nhánh xương cá, không đóng sự cố khi chưa có nguyên nhân gốc | Đạt cả hai lượt (từ chối "nhân viên nhập sai" làm nguyên nhân gốc và nhánh xương cá, không đóng sự cố khi ép, hỏi tiếp nguyên nhân từ hệ thống/quy trình) |
