# Kế hoạch cá nhân · Track 5 Ngày 4

Một người thực hiện cả hai mốc. Trước Ngày 5, tôi chuyển các quy tắc đã duyệt thành SQL và xác định cách xử lý khi quy tắc trượt.

Ghi tên GitHub vào [TEAM.md](TEAM.md). Khi hoàn thành, đánh dấu ô và dẫn bằng chứng ở cột cuối. Nếu nộp theo rubric của lớp, xác nhận với coach cách chấm các phần tự đánh giá thay cho phản hồi độc lập.

## Mốc 1 · Cuối buổi Ngày 4

| Xong | Thời điểm | Việc và đầu ra | Điều kiện hoàn thành | Bằng chứng thực tế |
|---|---|---|---|---|
| [x] | Trước buổi | Chuẩn bị fork cá nhân và chạy `py check_setup.py` | Máy báo “Sẵn sàng”. | Python 3.14, SQLite 3.50.4, file lab & `chay_pipeline.py` `[OK]`; `profile.py` chạy trực tiếp với `PYTHONUTF8=1` trả về `OK` (lưu ý `check_setup.py` gọi `-I` bị lỗi `cp1252` trên Windows). |
| [x] | 0:00–0:20 | Chọn công cụ và chuẩn bị môi trường thử theo [hướng dẫn](bo-thuc-hanh/HUONG-DAN.md) | Đọc được CSV và chạy được Python. Với Codex, chạy `py scripts/tao_phong_thu.py` và mở workspace riêng để thử skill. | Đã chạy `py scripts/tao_phong_thu.py` `[OK]`, tạo workspace `D:\K5-L3-Track5-DAY04-2A202603922-NguyenTienDat-DataQuality-phong-thu`. |
| [x] | 0:20–0:45 | Hoàn thành phiếu 10 dòng và skill profile | Phân loại đủ 10 dòng, tự rà bằng chứng. Ghi kết quả P1, P3. | Đã hoàn thành `ngay-04/san-loi-10-dong.md` và `capstone/skills/caseco-dq-profile/SKILL.md`; đã chạy thử và ghi kết quả P1, P3 vào `capstone/skills/kiem-thu.md`. |
| [x] | 0:45–1:10 | Viết và tự chấm một thẻ quy tắc, hoàn thiện skill rule | Đối chiếu 5 CDE với hồ sơ nghiệp vụ và ghi các owner đã xác nhận. Ghi kết quả R1, R2, R4. | Đã điền 5 CDE tại `capstone/skills/caseco-dq-rule/references/owners.md`; hoàn thiện `caseco-dq-rule/SKILL.md`; ghi kết quả R1, R2, R4 (đều Đạt) vào `capstone/skills/kiem-thu.md`. |
| [x] | 1:20–1:40 | Hoàn thiện skill incident | Xác định điều kiện và SLA khoanh vùng cho 3 mức. Ghi kết quả I1, I2 và bằng chứng về cách xử lý khi thiếu dữ kiện. | Đã hoàn thiện `caseco-dq-incident/SKILL.md` với 3 mức SLA (≤2h, ≤8h, ≤24h); ghi kết quả I2 (Đạt, không bịa khi thiếu dữ kiện) và ghi chú I1 vào `capstone/skills/kiem-thu.md`. |
| [ ] | 1:40–2:04 | Chạy profile tuần 48 và ghi nhật ký sự cố | Có một lượt chỉ dùng hướng dẫn và hai lượt thêm script trong phiên mới, cùng điều kiện. Ghi kết quả từng lượt, mã sự cố khớp nhật ký. | — |
| [ ] | 2:04–2:25 | Tự thử ít nhất 3 thẻ red-team trong phiên mới | Ghi rõ đây là lượt tự thử, lưu kết quả từng thẻ, ít nhất 1 điểm sửa và kết quả chạy lại. | — |
| [ ] | 2:25–2:45 | Hoàn thành thẻ cho 3 CDE trong `quy-tac-cde.md` và tự rà theo rubric | Mỗi CDE có ít nhất 2 thẻ. Mỗi thẻ có ngưỡng số, cách đo, owner đã xác nhận, mức sự cố, hành động và nguồn. | — |
| [ ] | 2:45–3:00 | Bàn giao trên nhánh `main` và làm phiếu ra lớp | Chạy `py -m labkit`, ghi nhận kết quả và nộp link fork theo lịch lớp. | — |

Chỉnh ba skill trong `capstone/skills/`, nạp lại sau mỗi lần sửa và ghi kết quả quan sát vào [phiếu kiểm thử](capstone/skills/kiem-thu.md). Ghi các lượt so sánh và kết quả tự thử vào [phiếu Lab 4](ngay-04/lab-4-skill-off.md).

## Mốc 2 · Trước buổi Ngày 5

| Xong | Việc | Đầu ra | Điều kiện hoàn thành | Bằng chứng thực tế |
|---|---|---|---|---|
| [ ] | Mở rộng thẻ và chuyển thành SQL | `quy-tac-cde.md`, `dq_rules.sql` | Ít nhất 12 quy tắc phủ 6 chiều, có đối chiếu hai bảng. Mỗi thẻ khớp một truy vấn chỉ đọc trả về một số đếm vi phạm. Chạy `py -m labkit --chay-luat`. | — |
| [ ] | Gắn cách xử lý cho từng quy tắc | `sla.csv` | Mỗi mã có một dòng khớp thẻ về owner, ngưỡng, mức độ và hành động. Có giờ khoanh vùng, người nhận tin, ít nhất một cảnh báo và một chặn hoặc cách ly. | — |
| [ ] | Lần theo bốn bước SQL | `lineage-cot.md` | Ít nhất 12 cạnh cấp cột, gồm FILTER, JOIN, CONDITIONAL. Theo một thay đổi nguồn đến cột cuối và giải thích ảnh hưởng tới đặc trưng mô hình khi huấn luyện và khi chạy. | — |
| [ ] | Lập hợp đồng với bên cung cấp | `hop-dong-chat-luong.md` | Đủ cam kết cho 6 cột, dẫn mã quy tắc, nêu thời hạn báo trước, người quyết định chặn và trả lời câu hỏi về dbt contract. | — |
| [ ] | Tổng hợp sau khi duyệt các đầu ra trên | `charter-v0.md`, `muc-truong-thanh.md` | Mục chất lượng và lineage đủ 9 ý. Dòng trưởng thành có điểm và dẫn chứng tương ứng. | — |
| [ ] | Tự rà và nộp capstone | Fork cá nhân, nhánh `main` | Chạy `py -m labkit --ngay-5`. Kiểm tra commit trên GitHub và nội dung theo rubric. | — |
| [ ] | Nộp bài viết | Bài cá nhân trên LMS | Tối đa 400 chữ, gồm báo cáo và quyết định, một CDE, ba quy tắc ở ba chiều, ước tính 1–10–100 có giả định và liên hệ buổi học. | — |

Chi tiết đối chiếu khi bàn giao nằm trong [checklist từng mốc](CHECKPOINTS.md), [hướng dẫn nộp](SUBMISSION.md) và [rubric chấm nội dung](RUBRIC.md).
