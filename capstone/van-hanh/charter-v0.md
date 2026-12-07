# Charter quản trị dữ liệu CaseCo · v0 · Nhóm Đào Thị Thu Phương

> Charter này lớn dần qua 13 ngày. Chép các mục đã nộp ở Checkpoint 1 (Ngày 2–5) từ fork Ngày 5, kể cả phần sửa theo phản hồi. Ngày 6 điền mục "Bảo vệ dữ liệu cá nhân". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

### RACI 5 quyết định

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Đổi hệ số cước theo tuyến |  | I | A | C | C | C |  | R |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu theo kênh |  | I | C | A | C | R |  | R |
| Dùng số điện thoại hành khách cho SMS khuyến mãi | I | A | C |  | R | R | C | R |
| Chia sẻ dữ liệu chuyến đi cho đối tác bên ngoài | I | A | C |  | R | C | C | R |
| Mua công cụ catalog 2 tỷ đồng mỗi năm | A | R | C | C | C | C |  | R |

TGĐ tổng giám đốc · CT HĐ chủ tịch hội đồng dữ liệu · TK VH, TK TC trưởng khối Vận hành, Tài chính · MKT trưởng Marketing · Steward steward của mảng · DE trưởng Data Engineering.

RACI áp dụng cho phạm vi hồ sơ tại phiên họp 01/12/2026. Dòng SMS phản ánh việc hồ sơ hiện đang được Hội đồng trả lại để bổ sung. R ở hai dòng MKT-07 bao gồm việc hoàn thiện hồ sơ, kiểm thử và thực hiện quyết định dừng hoặc chặn xuất dữ liệu; chỉ triển khai sử dụng khi có quyết định cho phép. Hai dòng đầu giả định thay đổi trong phạm vi đã giao cho từng owner; nếu thay đổi tiêu chuẩn chung hoặc phát sinh tranh chấp giữa các owner thì phải xem lại thẩm quyền.

Nguồn: [Lab Hội đồng Ngày 2](https://github.com/iat-123/K5-L3-Track5-DAY02-NhomSoNam-GovernanceCouncil/blob/main/ngay-02/lab-hoi-dong.md).

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): Chủ tịch hội đồng dữ liệu. Steward dữ liệu doanh thu lo việc hằng ngày, từng bảng thì có owner riêng trong catalog.
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ python3 -m labkit): đầu buổi 0/11, cuối buổi 11/11, đo ngày 2026-12-02. Mô tả mới là nhóm tự duyệt, chưa qua steward từng khối.
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): đến 2027-03-02, 100% bảng trong pipeline doanh thu và tài xế đủ cả ba, mô tả do steward khối duyệt. Kèm theo: mỗi tháng lấy ngẫu nhiên 5 mô tả kiểm lại với SQL, phải đúng ít nhất 4/5.
- Quy tắc mô tả do AI viết: chỉ được làm bản nháp, gắn nhãn chưa duyệt và không tính vào độ phủ cho tới khi steward duyệt. Không đưa giá trị thật của cột có dữ liệu cá nhân vào prompt. Cột tiền/đơn vị (so_tien, gia_cuoc_vnd) thì steward phải tự xem dữ liệu trước khi duyệt, vì bảng thanh_toan có cả VND lẫn nghìn đồng.
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): ai cũng đề xuất được -> steward viết đủ sự kiện, thời gian, nguồn, không tính (Nháp) -> lấy ý kiến các khối dùng trong 5 ngày làm việc (Góp ý) -> người duyệt ký (Đã duyệt, có phiên bản + ngày hiệu lực). Một khối dùng thì trưởng khối ký, nhiều khối dùng thì Chủ tịch hội đồng dữ liệu ký. Đổi định nghĩa thì lên phiên bản, bản cũ chuyển Ngừng dùng và ghi chú lên số liệu cũ.
- Nhịp rà lại catalog và glossary: catalog rà hằng tháng và mỗi lần có SQL mới (chạy lại lineage.py --ghi, bảng mới phải vào catalog trong 5 ngày làm việc). Glossary rà mỗi quý, riêng thuật ngữ trên dashboard ban điều hành rà hằng tháng.
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: điền mô tả hàng loạt cho đủ ô (chỉ tính mô tả đã duyệt + kiểm mẫu 4/5); ghi phòng ban hay DE làm owner cho đủ (labkit chặn, steward rà); bỏ bớt bảng khó ra khỏi catalog cho tỷ lệ đẹp (mẫu số lấy từ lineage tự động và danh sách bảng thật, không lấy từ catalog).

Nguồn: [Charter Ngày 3](https://github.com/iat-123/K5-L3-Track5-DAY03-NhomSoNam-MetadataCatalog/blob/main/capstone/van-hanh/charter-v0.md).

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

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

## Phân loại, truy cập và vòng đời

Điền ở Ngày 5.

> Thay dòng "Điền ở Ngày 5." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
> - Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
> - Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
> - Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
> - Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
> - Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
> - Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
> - Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: <link ngay-05/lich-luu-giu.csv>
> - Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: <...>

## Bảo vệ dữ liệu cá nhân

- Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025: ghép xe và tính cước dựa trên thỏa thuận với khách (Điều 19.1.d); tiếp thị theo lịch sử chuyến cần đồng ý riêng (Điều 9); lưu hóa đơn, chứng từ theo luật kế toán (Điều 19.1.đ). Chi tiết: [co-so-phap-ly.csv](../../ngay-06/co-so-phap-ly.csv).
- Cách xin, lưu bằng chứng và cho rút lại sự đồng ý: mỗi mục đích một ô, không tick sẵn, từ chối vẫn dùng được dịch vụ. Lưu mã khách, thời điểm, phiên bản nội dung. Rút bằng chính ô đó. Mẫu chuẩn là màn hình B trong [dong-y.csv](../../ngay-06/dong-y.csv); màn hình A và D phải làm lại. Không dùng đồng ý khi từ chối làm tài xế mất cuốc.
- Quy trình yêu cầu của chủ thể: nhận qua app, email, tổng đài vào một sổ chung; xác minh bằng OTP tới số đã đăng ký, không xin thêm giấy tờ. Trưởng bộ phận Chăm sóc khách hàng chịu hạn. Phản hồi trong 2 ngày làm việc; thực hiện trong 15 ngày (rút đồng ý, hạn chế, phản đối), 10 ngày (xem, sửa, cung cấp), 20 ngày (xóa); có bên ngoài cùng làm thì 20, 15, 30 ngày (Nghị định 356, Điều 5). Nơi phải xử lý lấy từ [ban-do-muc-dich.csv](../../ngay-06/ban-do-muc-dich.csv) và lineage. Tính tới 08/12/2026: Y02, Y05 phản hồi trễ, Y06 chưa phản hồi.
- Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá (chưa thấy hồ sơ nào trong tài liệu được giao):
  - Sao lưu dữ liệu khách, Singapore: đang chạy. Xác minh ngày bắt đầu và lập hồ sơ ngay.
  - Sao lưu kho tài xế, Singapore: đang chạy. Chuyển về Việt Nam hoặc bỏ ảnh, vector, GPS.
  - Tệp đối tượng quảng cáo trên nền tảng nước ngoài: đang chạy hằng tháng. Lập hồ sơ, chỉ gồm khách đã đồng ý.
  - API FaceCheck, Singapore: chưa chạy. Xong hồ sơ trước ngày chạy.
  - SDK phân tích trong app tài xế: chưa rõ nơi lưu. Tắt.
  - File Excel gửi đối tác bảo hiểm: chưa rõ nơi lưu. Yêu cầu xóa.
- DPIA đã làm, kết luận, rủi ro còn lại và người ký:
  - [FaceCheck và SafeScore](../../ngay-06/dpia.md): chấp nhận có điều kiện, rủi ro còn lại cao nhất 4 sau khi làm đủ biện pháp. Người ký: Trưởng khối Vận hành.
  - [Chia sẻ lịch sử chuyến cho bảo hiểm](../dpia-nhap.md): dừng, file đã gửi còn rủi ro 6. Người ký: Chủ tịch hội đồng dữ liệu.
- Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố: k ≥ 5, l ≥ 2, bỏ không quá 5% số dòng; bảng gộp ẩn ô dưới 10 người. Bảng 12 dòng trong [khai-quat.json](../../ngay-06/khai-quat.json) chỉ là bài tập (k = 3, l = 1), chưa đủ để công bố.
- Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: DPO của CaseCo nhận báo cáo qua đường dây trực 24/7 và báo ngay Chủ tịch hội đồng dữ liệu. Lộ dữ liệu vị trí hoặc sinh trắc: báo người bị ảnh hưởng không quá 72 giờ, báo A05 theo Mẫu số 08, lưu hồ sơ ít nhất 5 năm (Nghị định 356, Điều 28–29).
