# Mức trưởng thành governance của CaseCo · Cá nhân (duhocsinh4to10)

> Chép điểm nhóm đã chấm ở Ngày 2 rồi cập nhật dòng **Chất lượng dữ liệu** theo [handout 10](../../docs/handouts/10-lineage-va-quy-tac-sql.md). Điểm 1–5. Mọi điểm từ 2 trở lên phải có bằng chứng là **đường dẫn tới một file trong repo** ("cho tôi xem"). Ngày 4 kiểm bằng chứng của dòng Chất lượng dữ liệu trong repo này (mốc --ngay-5); các dòng khác ghi đường dẫn ở repo Ngày 2 hoặc Ngày 3.

| Chiều | Điểm (1–5) | Bằng chứng (đường dẫn file) | Bước tiếp theo |
|---|---|---|---|
| Vai trò | 2 | `capstone/skills/caseco-dq-rule/references/owners.md` (kế thừa RACI Ngày 2 phân tách Owner nghiệp vụ, Steward, Custodian) | Đưa đầy đủ ma trận RACI toàn doanh nghiệp vào `capstone/van-hanh/charter-v0.md` ở Ngày 12 |
| Cơ quan và quyết định | 2 | `capstone/van-hanh/charter-v0.md` (quy định quyền chốt ngưỡng, chặn pipeline của Owner nghiệp vụ) | Thiết lập lịch họp Hội đồng Quản trị Dữ liệu định kỳ và quy trình xử lý ngoại lệ liên phòng ban |
| Chính sách và tiêu chuẩn | 3 | `capstone/chat-luong/hop-dong-chat-luong.md` và `capstone/chat-luong/sla.csv` | Bổ sung chính sách bảo vệ dữ liệu cá nhân (Ngày 6) và lưu giữ vòng đời dữ liệu (Ngày 8) |
| Metadata và glossary | 3 | `capstone/chat-luong/lineage-cot.md` (lineage cấp cột OpenLineage) và catalog/glossary Ngày 3 | Đồng bộ danh mục CDE từ Ngày 3 vào `charter-v0.md` và tự động hóa kiểm tra độ phủ metadata |
| Chất lượng dữ liệu | 4 | `capstone/chat-luong/quy-tac-cde.md`, `capstone/chat-luong/dq_rules.sql`, `capstone/chat-luong/sla.csv`, `ngay-04/nhat-ky-su-co.md`, `capstone/chat-luong/lineage-cot.md`, `capstone/chat-luong/hop-dong-chat-luong.md` | Tích hợp `dq_rules.sql` chạy tự động trước lịch 06:00 hằng ngày và theo dõi xu hướng giảm sự cố theo tháng để tiến lên mức 5 |
| Bảo vệ dữ liệu cá nhân | 1 | Chưa có tài liệu kiểm soát PII chính thức trong kho dữ liệu | Phân loại cột chứa dữ liệu cá nhân và thiết lập quy tắc che giấu/phân quyền ở Ngày 6 |

Chiều nhóm muốn nâng trước khi hết khóa, và vì sao: Muốn nâng **Bảo vệ dữ liệu cá nhân** từ mức 1 lên mức 3 và duy trì **Chất lượng dữ liệu** hướng tới mức 5 (vận hành tự động), vì dữ liệu chuyến đi và thanh toán của CaseCo gắn trực tiếp với hành khách, tài xế và đối tác tài chính — vừa cần chặn sớm sai lệch số liệu đầu ngày vừa phải kiểm soát chặt rủi ro lộ lọt thông tin định danh.
