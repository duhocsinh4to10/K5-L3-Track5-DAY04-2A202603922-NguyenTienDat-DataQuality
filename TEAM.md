# Phân công cá nhân · Ngày 4

| Thành viên | Tên GitHub | Phần việc |
|---|---|---|
| Người thực hiện duy nhất | duhocsinh4to10 | Toàn bộ ba skill, Lab 4, capstone và bàn giao |

Điền tên GitHub khi nộp fork công khai. Họ tên và MSSV dùng cho kênh riêng của lớp.

Trong mỗi chu trình, tôi đọc yêu cầu, viết skill rồi mở phiên mới để thử. Các mốc và đầu ra nằm trong [kế hoạch cá nhân](KE-HOACH.md).

## INDIVIDUAL

- **Phần tôi đã đóng góp:** Thực hiện cá nhân toàn bộ repo (`duhocsinh4to10`): hoàn thành phiếu săn lỗi 10 dòng (`ngay-04/san-loi-10-dong.md`), xây dựng và kiểm thử 11 kịch bản cho 3 Agent Skills (`caseco-dq-profile`, `caseco-dq-rule`, `caseco-dq-incident`, `owners.md`, `kiem-thu.md`), chạy Lab 4 Skill-off tuần 48 kèm tự thử Red-team và nhật ký sự cố `DQ-1` (`ngay-04/lab-4-skill-off.md`, `ngay-04/nhat-ky-su-co.md`), đồng thời hoàn thiện bộ capstone Mốc 2 gồm 14 quy tắc CDE & SQL (`quy-tac-cde.md`, `dq_rules.sql`), `sla.csv`, 23 cạnh lineage cấp cột (`lineage-cot.md`), hợp đồng chất lượng (`hop-dong-chat-luong.md`), `charter-v0.md` và `muc-truong-thanh.md`.
- **Điều tôi học được:** (1) Kết hợp thế mạnh của cả hai tầng trong Agent Skill: hướng dẫn trong `SKILL.md` giữ vững ranh giới quản trị (từ chối tự sửa dữ liệu nguồn, không gán Data/IT làm owner nghiệp vụ, không ép ngưỡng 100% máy móc bỏ qua ngoại lệ `FREE100`, không nhận "nhân viên nhập sai" làm nguyên nhân gốc), còn script `profile.py` và truy vấn SQL tất định (`dq_rules.sql`) đảm bảo kết quả đếm lỗi nhất quán tuyệt đối giữa các lần chạy; (2) Pipeline chạy xanh hay `dbt contract` đạt không đảm bảo dữ liệu đúng — như sự cố `DQ-1` khi đối tác `HK02` đổi sang `nghin_VND`, số `160` vẫn đúng kiểu `INTEGER` nên chỉ hợp đồng chất lượng dữ liệu có miền giá trị, đối chiếu chéo hai bảng và SLA phân tầng (`chặn`, `cách ly`, `cảnh báo`) mới chặn kịp sai lệch gần 1.000 lần; (3) Truy vết lineage cấp cột bắt buộc phải tính cả cạnh `INDIRECT` (`FILTER`, `JOIN`, `CONDITIONAL`) để phát hiện lỗi làm rơi dòng âm thầm và ngăn lệch giữa lúc huấn luyện và lúc chạy (*train-serve skew*) cho mô hình chấm điểm tài xế.
