# Phiếu săn lỗi · 10 dòng · Chu trình 1 · duhocsinh4to10

> File: `du-lieu/chuyen_di_10_dong.csv`. Làm theo cặp trong 8 phút, rồi đổi phiếu với cặp bên cạnh để chấm chéo.
> Mỗi dòng ghi đúng một trong ba chữ: **Lỗi** (chắc chắn sai theo một quy tắc đã biết), **Nghi vấn** (bất thường, cần nghiệp vụ xác nhận), **Sạch**.
> Dòng Lỗi hoặc Nghi vấn ghi một trong sáu chiều: Chính xác, Đầy đủ, Nhất quán, Kịp thời, Duy nhất, Hợp lệ. Bằng chứng là cột và giá trị cụ thể, không viết "trông lạ".
> Cột "Phe thấy đau nhất" ghi Marketing, Tài chính hoặc Data Science: lỗi này làm hỏng quyết định của ai.

| Dòng | Chuyến | Lỗi hay nghi vấn | Chiều     | Bằng chứng                                                                               | Phe thấy đau nhất |
| ---- | ------ | ---------------- | --------- | ---------------------------------------------------------------------------------------- | ----------------- |
| 1    | CX1001 | Sạch             | —         | —                                                                                        |                   |
| 2    | CX1002 | Lỗi              | Đầy đủ    | gia_cuoc_vnd: chuyến hoàn thành thiếu gia_cuoc_vnd                                       | Tài Chính         |
| 3    | CX1003 | Lỗi              | Hợp lệ    | kenh: 'Doi tac' ngoài danh sách ['doanh_nghiep', 'doi_tac', 'ung_dung']                  | Marketing         |
| 4    | CX1004 | Lỗi              | Nhất quán | ket_thuc_luc: kết thúc 2026-11-22 08:05 trước lúc đặt 2026-11-22 08:20                   | Data Science      |
| 5    | CX1005 | Lỗi              | Kịp thời  | ghi_nhan_luc: vào kho trễ 73.2 giờ (ngưỡng 2 giờ)                                        | Data Science      |
| 6    | CX1005 | Lỗi              | Duy nhất  | chuyen_id: CX1005 trùng với dòng 5                                                       | Data Science      |
| 7    | CX1007 | Nghi vấn         | Chính xác | gia_cuoc_vnd: giá 47 quá nhỏ; nhiều khả năng ghi theo nghìn đồng (doi_tac)               | Tài Chính         |
| 8    | CX1008 | Lỗi              | Duy nhất  | tai_xe_id: TX0023-B không đúng mẫu TX + 4 số; hậu tố -B thường là tài xế đăng ký hai lần | Data Science      |
| 9    | CX1009 | Lỗi              | Hợp lệ    | ket_thuc_luc: 2026-12-22 09:05 ở tương lai so với lúc trích                              | Data Science      |
| 10   | CX1010 | Lỗi              | Hợp lệ    | gia_cuoc_vnd: giá cước âm (-45000)                                                       | Tài Chính         |

**Cặp chấm chéo là:** tự đối chiếu
**Một dòng hai cặp ghi khác nhau, và nhóm chốt thế nào:** dòng phân vân nhất là dòng 3 vì không biết là phe đau là Marketing hay Data Science
