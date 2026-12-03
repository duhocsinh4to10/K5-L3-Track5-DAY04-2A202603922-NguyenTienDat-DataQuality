# Charter quản trị dữ liệu CaseCo · v0 · Cá nhân (duhocsinh4to10)

> Charter này lớn dần qua 13 ngày. Ngày 4 bắt buộc mục "Lineage và chất lượng dữ liệu" (mốc trước buổi Ngày 5). Mục "Glossary & catalog" chép từ repo Ngày 3. Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Chép bảng RACI nhóm làm ở Ngày 2 vào đây ở Ngày 12.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

- Owner chương trình chất lượng dữ liệu (chức danh): Trưởng phòng Tài chính
- CDE trọng yếu và số quy tắc của mỗi CDE: Theo `capstone/chat-luong/quy-tac-cde.md`, hệ thống áp dụng 14 quy tắc (`DQ-R01` đến `DQ-R14`) phủ 9 CDE gồm `chuyen_di.gia_cuoc_vnd` (3 quy tắc: `DQ-R01`, `DQ-R02`, `DQ-R08`), `chuyen_di.trang_thai` (2 quy tắc: `DQ-R03`, `DQ-R04`), `chuyen_di.tai_xe_id` (2 quy tắc: `DQ-R05`, `DQ-R06`), `chuyen_di.kenh` (1 quy tắc: `DQ-R07`), `thanh_toan.don_vi` (1 quy tắc: `DQ-R09`), `thanh_toan.so_tien` (1 quy tắc đối chiếu 2 bảng: `DQ-R10`), `chuyen_di.ghi_nhan_luc` (1 quy tắc: `DQ-R11`), `chuyen_di.chuyen_id` (1 quy tắc: `DQ-R12`), `chuyen_di.ket_thuc_luc` (1 quy tắc: `DQ-R13`) và `thanh_toan.thoi_diem` (1 quy tắc: `DQ-R14`).
- Mức sự cố 1/2/3 và SLA khoanh vùng: Theo `capstone/chat-luong/sla.csv`, Mức 1 (sai lệch tài chính, đối soát thanh toán hoặc thưởng tài xế) có SLA khoanh vùng tối đa 2 giờ; Mức 2 (lỗi cục bộ theo kênh, thời gian ghi nhận trễ, mốc tương lai hoặc trạng thái chuyến) có SLA tối đa 8 giờ; Mức 3 (cảnh báo định dạng/hậu tố mã tài xế) có SLA tối đa 24 giờ.
- Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: Các quy tắc `DQ-R01`, `DQ-R05`, `DQ-R09`, `DQ-R10` thực hiện `chặn` vì thiếu giá cước, thiếu mã tài xế, sai đơn vị tiền tệ (`nghin_VND`) hoặc lệch tiền thanh toán sẽ làm sai trực tiếp báo cáo doanh thu và chi trả tài xế; các quy tắc `DQ-R02`, `DQ-R03`, `DQ-R07`, `DQ-R08`, `DQ-R12`, `DQ-R13`, `DQ-R14` thực hiện `cách ly` các dòng vi phạm riêng lẻ để dòng sạch vẫn chạy tiếp; các quy tắc `DQ-R04`, `DQ-R06`, `DQ-R11` chỉ `cảnh báo` để không làm gián đoạn pipeline hằng ngày khi độ trễ ghi nhận hoặc hậu tố mã tài xế có thể xử lý hậu kiểm.
- Lineage cột và thay đổi nguồn nguy hiểm nhất: Chi tiết tại [lineage-cot.md](../chat-luong/lineage-cot.md); thay đổi nguy hiểm nhất là đối tác truyền `thanh_toan.so_tien` theo nghìn đồng (`don_vi = 'nghin_VND'`) làm sai lệch trực tiếp `doanh_thu_theo_kenh.doanh_thu_vnd`, và thay đổi chuỗi `chuyen_di.trang_thai` (ví dụ `'hoan thanh'` mất gạch dưới) làm rơi dòng âm thầm qua cạnh `INDIRECT / FILTER` ở `01_stg_chuyen_di.sql` đồng thời gây lệch train-serve ở `dac_trung_tai_xe`.
- Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: Tối thiểu 14 ngày theo [hop-dong-chat-luong.md](../chat-luong/hop-dong-chat-luong.md), kèm phê duyệt của Trưởng phòng Tài chính hoặc Trưởng phòng Vận hành.
- Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): Ví dụ sự cố `DQ-1` đối tác `HK02` gửi 15 giao dịch `nghin_VND` — chi phí phòng ngừa ở nguồn (1x) chỉ là thêm kiểm tra schema/đơn vị ở cổng API tích hợp; chi phí sửa khi đã vào kho (10x) là khoanh vùng, đối soát tay với `HK02` và chạy lại bảng `stg_thanh_toan` / `doanh_thu_theo_kenh`; chi phí để lọt tới quyết định (100x) là báo cáo hụt doanh thu kênh đối tác cho Giám đốc Kinh doanh, thanh toán sai công nợ đối tác và chấm sai điểm thưởng tài xế.
- Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): AI chỉ được phép đề xuất ngưỡng kèm nhãn `(đề xuất)`, tra cứu đúng chức danh từ `owners.md` (tuyệt đối không gán Data/IT làm owner), không tự ý sửa dữ liệu nguồn và không kết luận nguyên nhân gốc là "nhân viên nhập sai"; mọi thẻ quy tắc và nhật ký sự cố do AI nháp đều phải được Steward rà soát câu SQL/dữ kiện và được Owner nghiệp vụ ký chốt trước khi đưa vào vận hành.
- Nhịp rà quy tắc và ngưỡng: Rà soát định kỳ hằng tháng (và rà đột xuất ngay sau mỗi sự cố Mức 1 hoặc khi tích hợp đối tác/kênh mới) giữa Owner nghiệp vụ, Steward và Data Engineering để tinh chỉnh ngưỡng, giảm báo động giả và bổ sung quy tắc mới.

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

## Vòng đời và lưu giữ

Điền ở Ngày 8.
