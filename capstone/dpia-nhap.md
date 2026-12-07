# Capstone · Bản nháp DPIA · Nhóm Đào Thị Thu Phương

> 35 phút trong lớp, hoàn thiện trước Ngày 7. Chọn **một** tính năng thật của CaseCo trong catalog của nhóm (không phải FaceCheck,
> SafeScore). Gợi ý: chia sẻ lịch sử chuyến với đối tác bảo hiểm; ghi âm cuộc gọi tổng đài; gợi ý điểm đến; tệp đối tượng quảng cáo.
> Dùng đúng sáu bước của Lab 6. Thay mọi "…" rồi chạy `python3 -m labkit --capstone`.

## 1 · Mô tả

- Tính năng: chia sẻ lịch sử chuyến của khách cho đối tác bảo hiểm để họ định giá phí · Bên kiểm soát: CaseCo · Bên xử lý, bên thứ ba: công ty bảo hiểm là bên thứ ba (dùng dữ liệu cho mục đích của họ); không có bên xử lý.
- Hiện trạng: tháng 9/2026 một nhân viên đã xuất file Excel từ `kho_phan_tich` gửi đối tác. Chưa thấy phê duyệt, hợp đồng hay đồng ý của khách.
- Người bị ảnh hưởng: mọi khách có chuyến trong file. Số khách chưa rõ, phải đếm lại từ log xuất dữ liệu.

## 2 · Luồng dữ liệu

| Từ | Tới | Trường | Việt Nam hay nước ngoài | Bên nhận |
|---|---|---|---|---|
| app_dat_xe | kho_phan_tich | khach_id, lich_su_chuyen, vi_tri | Việt Nam | CaseCo |
| kho_phan_tich | file_excel_doi_tac | khach_id, lich_su_chuyen, vi_tri, phan_khuc (giả định xuất đủ cột, cần mở log xác minh) | Chưa rõ, coi là nước ngoài tới khi xác minh | Bên thứ ba |
| file_excel_doi_tac | mô hình định giá của đối tác | như trên | Chưa rõ | Bên thứ ba |
| kho_phan_tich | bảng gộp theo vùng (phương án thay thế) | vùng, khung giờ, số chuyến; ẩn ô dưới 10 khách | Việt Nam | CaseCo tạo, đối tác nhận bảng đã gộp |

## 3 · Mục đích và cơ sở pháp lý

| Mục đích | Cơ sở (Điều 9 hay Điều 19) | Trường cần |
|---|---|---|
| M1 · Đối tác định giá phí cho từng khách | Không có. Không thuộc Điều 19.1.d vì không cần cho chuyến xe; cần đồng ý riêng theo Điều 9, hiện chưa có | Không trường nào được phép chuyển |
| M2 · Khách tự xin báo giá bảo hiểm (nếu làm sau này) | Điều 9: khách tự bấm đồng ý cho đúng mục đích này, từ chối vẫn đặt xe bình thường | Số chuyến và số km trong 12 tháng; không có điểm đón, trả |
| M3 · Thống kê nhu cầu theo vùng cho đối tác | Bước gộp cần Pháp chế xác nhận cơ sở; bảng đã gộp không còn là dữ liệu cá nhân nếu không suy ngược được | Vùng, khung giờ, số chuyến |

## 4 · Cần thiết

- Trường thu thập mà không mục đích nào cần: `vi_tri` và lịch sử từng chuyến (lộ nhà ở, bệnh viện, nơi lễ), `phan_khuc` (nhãn tiếp thị), `khach_id` (cho phép nối lại từng người).
- Cách ít xâm phạm hơn đã cân nhắc: (1) bảng gộp theo vùng, mỗi ô ít nhất 10 khách; (2) khách tự tải bản tóm tắt số km và tự gửi cho bảo hiểm; (3) bỏ tên và băm mã khách: không chọn, vì chỉ vài điểm đón trả lặp lại là nhận ra một người.

## 5 · Rủi ro cho người có dữ liệu

| Rủi ro | Khả năng (1–3) | Mức hại (1–3) | Biện pháp | Owner | Điểm sau |
|---|---|---|---|---|---|
| Khách bị tăng phí hoặc từ chối bảo hiểm vì nơi họ hay đến | 3 | 3 | Dừng chia sẻ từng khách; hợp đồng cấm dùng dữ liệu đã nhận để định giá | Chủ tịch hội đồng dữ liệu | 1 × 3 = 3 |
| File Excel bị chuyển tiếp hoặc lộ, để lại hành trình và nơi ở | 3 | 3 | Yêu cầu đối tác xóa và xác nhận bằng văn bản; tìm bản sao trong email, máy cá nhân; đánh giá có phải thông báo vi phạm không | Trưởng khối Vận hành | 2 × 3 = 6 |
| Khách không biết nên không phản đối được; yêu cầu xóa (như Y02) không tới đối tác | 3 | 2 | Thêm file vào lineage và bản đồ mục đích; báo khách bị ảnh hưởng; chuyển yêu cầu xóa cho đối tác | Trưởng bộ phận Chăm sóc khách hàng | 1 × 2 = 2 |
| Nhân viên lại xuất file khác ngoài quy trình | 3 | 3 | Chặn xuất dữ liệu từng khách khỏi kho; mọi lần chia sẻ phải được hội đồng duyệt; rà log hằng tuần | Trưởng khối Vận hành | 1 × 3 = 3 |
| Bảng gộp vẫn lộ người ở vùng ít khách | 2 | 2 | Ẩn ô dưới 10 khách, không công bố hai bảng có thể trừ cho nhau, kiểm k và l trước mỗi lần giao | Trưởng khối Vận hành | 1 × 2 = 2 |

## 6 · Kết luận

- Kết luận (chấp nhận, chấp nhận có điều kiện, dừng): **dừng** việc chia sẻ lịch sử từng khách (M1). File đã gửi còn điểm 6 vì CaseCo không tự kiểm được mọi bản sao ở đối tác. M2 và M3 là đề xuất mới, phải trình hội đồng bằng DPIA riêng.
- Việc làm ngay: gửi yêu cầu xóa cho đối tác; DPO và Pháp chế đánh giá nghĩa vụ thông báo. File có thể chứa dữ liệu vị trí, nên hạn báo khách 72 giờ kể từ khi phát hiện (Nghị định 356, Điều 29) có thể đang chạy.
- Soát chéo: owner trong DPIA trùng owner trong RACI, catalog, phân loại? Trùng. RACI Ngày 2: Chủ tịch hội đồng dữ liệu chịu trách nhiệm (A) việc chia sẻ cho đối tác. Catalog Ngày 3 và phân loại Ngày 5: Trưởng khối Vận hành sở hữu `chuyen_di`. Trưởng bộ phận Chăm sóc khách hàng trùng owner bảng `ho_tro`.
- Người ký: Chủ tịch hội đồng dữ liệu; DPO của CaseCo cho ý kiến. Ngày 07/12/2026.
