# Lab 6 · Ghi kết quả · Nhóm Đào Thị Thu Phương

> Ghi đúng kết quả máy in ra. Mỗi "…" phải được thay trước khi chạy `python3 -m labkit`.

## Chu trình 1 · Cơ sở pháp lý

- Việc nhóm cãi nhau lâu nhất (mã H7), và kết luận sau khi chữa: H7 là việc khó nhất. Số đã gộp không còn là dữ liệu cá nhân nên không cần cơ sở, nhưng bước gộp vẫn chạy trên dữ liệu từng người. Kết luận: được, bước gộp dựa trên thỏa thuận dịch vụ, và phải ẩn ô quá ít chuyến. Chưa đối chiếu với phần chữa trên lớp.
- Một việc cùng dữ liệu nhưng khác mục đích thì khác kết luận (nêu cặp mã): H4 và H5. Cùng là hành trình của khách: giao một chuyến cho cơ quan điều tra theo văn bản thì được, bán cho công ty bảo hiểm thì không. H1 và H2 cũng vậy (tính cước và tiếp thị).
- Màn hình đồng ý duy nhất hợp lệ, và điều kiện hỏng của màn hình C: B hợp lệ. C hỏng ở tự nguyện: bấm "Để sau" là không nhận được cuốc nào.

## Chu trình 2 · Yêu cầu của chủ thể

| Yêu cầu | Hạn thực hiện máy tính | Tình trạng máy in | Nhóm có đồng ý không |
|---|---|---|---|
| Y02 (xóa) | 05/12 (30 ngày) | phản hồi trễ 3 ngày | Đồng ý là phản hồi trễ. Chưa đồng ý là đã xong ngày 04/12: chưa có bằng chứng file Excel ở đối tác bảo hiểm và bản sao lưu đã được xóa |
| Y05 (phản đối dùng để huấn luyện) | 12/12 (15 ngày) | phản hồi trễ 1 ngày; CHƯA XONG · còn 4 ngày | Đồng ý. Phải lọc ở cả kho_phan_tich, nếu không ảnh chụp quý sau lại đưa khách này vào |
| Y06 (rút đồng ý tiếp thị) | 23/12 (20 ngày) | CHƯA PHẢN HỒI · TRỄ; CHƯA XONG · còn 15 ngày | Đồng ý. Máy xét tại 08/12; hạn phản hồi là hết 07/12. Nên ngừng gửi SMS ngay, không chờ đủ 20 ngày |
| Y08 (xóa) | 30/12 (30 ngày) | CHƯA XONG · còn 22 ngày | Đồng ý. Hạn là 30 ngày vì có bên xử lý và bên thứ ba cùng xóa; gửi lệnh cho họ ngay tuần này |

- Bản sao mà lineage cho thấy nhưng bản đồ ban đầu không có: `file_excel_doi_tac`, file Excel một nhân viên xuất từ kho phân tích gửi đối tác bảo hiểm tháng 9/2026. Không có cơ sở pháp lý.
- Khách Y02 đòi xóa, hệ thống nào phải giữ lại và vì sao: chỉ `he_thong_ke_toan`. Luật Kế toán 88/2015 Điều 41 và Nghị định 174/2016 Điều 13 buộc giữ chứng từ ghi sổ tối thiểu 10 năm. Chỉ giữ phần trên chứng từ, không dùng cho việc khác, và nói rõ điều này với khách. Chín nơi còn lại phải xóa, kể cả bản sao lưu và file Excel.

## Chu trình 3 · k-ẩn danh

- Quy tắc khái quát cho bảng 12 dòng, k và l máy in: tuổi theo khoảng 10 năm, giữ quận và giới tính. Máy in k = 3, l = 1, 4 nhóm, bỏ 0 dòng.
- Nhóm nào vẫn lộ dù đã 3-ẩn danh, vì sao: nhóm 30–39 tuổi, Quận 3, Nữ. Cả ba người đều tới Bệnh viện Ung bướu (l = 1), nên biết ai thuộc nhóm này là biết nơi họ đến, không cần biết dòng nào là của họ.
- (Mở rộng, nếu làm) quy tắc cho tập 300 chuyến, k, l, tỷ lệ dòng bị bỏ: tuổi theo khoảng 10 năm và gộp 40+, quận thành vùng, bỏ giới tính, bỏ nhóm nhỏ hơn 5. Máy in k = 6, l = 4, bỏ 13 dòng (4,3%). Nếu giữ giới tính với tuổi theo khoảng 10 năm thì phải bỏ 16,3%. `khai-quat.json` vẫn để cấu hình bảng 12 dòng.

## Lab 6 · DPIA

- Số chặng ra nước ngoài máy tìm được: 4 dòng, gồm 2 chặng chắc chắn (API FaceCheck, sao lưu), 1 chặng SDK chưa rõ nơi lưu và 1 dòng FaceCheck dùng lại ảnh tại Singapore · số trường thu thừa: 2 (`danh_ba_dien_thoai`, `danh_sach_ung_dung`)
- Rủi ro còn lại cao nhất sau biện pháp: 4 (R2, R3, R5, R9) · kết luận trong `dpia.md`: CHAP_NHAN_CO_DIEU_KIEN
- Câu hỏi nhóm muốn gửi Pháp chế:
  1. Luật 91 Điều 31.3.a chỉ cho theo dõi định vị khi có đồng ý, yêu cầu của cơ quan có thẩm quyền hoặc luật khác quy định. Ghi GPS trong chuyến để chấm điểm có dựa được vào thỏa thuận (Điều 19.1.d) không?
  2. Tài xế là người lao động hay đối tác? Câu trả lời quyết định có áp dụng Điều 25 và miễn trừ ở Điều 20.6.b không.
  3. Sao lưu sang Singapore bắt đầu ngày nào, đã có hồ sơ chưa, có quá hạn 60 ngày không?

## Câu hỏi debrief

1. **FaceCheck là startup nên được miễn DPIA: sai.** Nghị định 356 Điều 41 loại trừ doanh nghiệp kinh doanh dịch vụ xử lý dữ liệu cá nhân hoặc trực tiếp xử lý dữ liệu nhạy cảm; FaceCheck thuộc cả hai. Nghĩa vụ lập DPIA cũng nằm ở CaseCo, và Điều 41 không miễn hồ sơ chuyển ra nước ngoài.
2. **Phát hiện lộ lúc 22h thứ Sáu:** báo tài xế trước 22h thứ Hai. 72 giờ tính liên tục, không trừ cuối tuần.
3. **DPIA đạt chưa đủ theo Luật Trí tuệ nhân tạo 134/2025.** DPIA xét dữ liệu cá nhân; luật AI là nghĩa vụ riêng, cần phân loại rủi ro của hệ thống nhận diện khuôn mặt và chấm điểm. Nhóm chưa đọc văn bản gốc của luật này nên cần Pháp chế xác nhận mức rủi ro và thủ tục.

## Nguồn và việc dùng trợ lý AI

- Đề bài và handout 16: mã, thời hạn, mẫu hồ sơ. Luật Kế toán và Nghị định 174/2016: theo handout Ngày 5 và hiểu biết chung, chưa đọc văn bản gốc.
- Luật 91/2025 (Điều 4, 9, 10, 17, 19, 20, 21, 25, 28, 30, 31, 38): [bản đăng lại](https://ketoananpha.vn/luat-bao-ve-du-lieu-ca-nhan-nam-2025). Nghị định 356/2025 (Điều 5, 6, 17, 28, 29, 41): [bản đăng lại](https://ketoananpha.vn/nghi-dinh-356-2025-nd-cp). Đây không phải Công báo; đối chiếu bản chính thức trước khi trích dẫn.

**Kết luận:** CaseCo chưa được chạy đặc tả 0.9. FaceCheck và SafeScore chỉ chạy bản thu hẹp khi đủ điều kiện trong `dpia.md` mục 6; bốn mục đích không có cơ sở (P4–P7) và SDK thu thừa phải dừng.
