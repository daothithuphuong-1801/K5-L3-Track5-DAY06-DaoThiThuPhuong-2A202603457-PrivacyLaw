# DPIA · FaceCheck và SafeScore · Nhóm Đào Thị Thu Phương

> Mẫu cho Lab 6. Thay mọi "…" bằng nội dung thật. Các bảng chi tiết nằm trong `luong-du-lieu.csv`, `muc-dich.csv`, `rui-ro.csv`;
> ở đây chỉ viết phần máy không tính được. Chạy `python3 scripts/kiem_dpia.py` để soát.
>
> Thứ tự các mục bám nội dung báo cáo đánh giá tác động (Mẫu số 10; Nghị định 356/2025, Điều 19 khoản 3):
> thông tin các bên → mô tả mục đích, loại dữ liệu, hoạt động xử lý, sơ đồ luồng → đánh giá tuân thủ → rủi ro, hậu quả
> → biện pháp giảm thiểu → kết luận. Hồ sơ thật gửi cơ quan chuyên trách trong 60 ngày kể từ khi bắt đầu xử lý (Luật 91, Điều 21), kèm Mẫu 02a/02b, hợp đồng xử lý dữ liệu và
> các chính sách liên quan; lab chỉ làm phần báo cáo.

## 1 · Mô tả

- Tính năng làm gì, cho ai, từ khi nào: FaceCheck quét mặt tài xế đầu mỗi ca để chặn tài khoản bị mượn (41 vụ trong quý 3/2026). SafeScore ghi GPS, tốc độ, gia tốc để chấm điểm lái xe hằng tuần (3 khiếu nại lái xe nguy hiểm). Áp dụng cho mọi tài xế nhận chuyến. Đặc tả bản 0.9 chưa có ngày chạy; DPIA này phải xong trước ngày đó.
- Bên kiểm soát dữ liệu: CaseCo · Bên xử lý (nhà cung cấp): FaceCheck Pte. Ltd. (Singapore) và nhà cung cấp đám mây sao lưu (vùng Singapore). Bên SDK phân tích là bên thứ ba, chưa rõ tên và nơi lưu. Nếu FaceCheck dùng ảnh để cải thiện mô hình của mình thì ở phần đó họ không còn là bên xử lý.
- Số tài xế bị ảnh hưởng (ước lượng): toàn bộ tài xế đang hoạt động. Đặc tả không có số này; tạm giả định 5.000 người để hình dung quy mô, Trưởng nhóm Quản lý tài xế phải thay bằng số thật trước khi ký. SDK đọc danh bạ nên còn ảnh hưởng tới người quen của tài xế.

## 2 · Mục đích, loại dữ liệu và luồng

- Bảng mục đích ở `muc-dich.csv`, luồng ở `luong-du-lieu.csv`, sơ đồ máy sinh ở `ket-qua/dpia-tom-tat.md`.
- Dữ liệu cá nhân nhạy cảm trong luồng (chép dòng máy in) và vì sao mỗi loại là nhạy cảm: `anh_cccd`, `anh_khuon_mat`, `danh_sach_ung_dung`, `toa_do_gps`, `vector_khuon_mat`.
  - `anh_khuon_mat`, `vector_khuon_mat`: sinh trắc học dùng để nhận ra một người, lộ rồi không đổi được. Vector không phải dữ liệu ẩn danh.
  - `anh_cccd`: ảnh giấy tờ tùy thân, đủ để mạo danh mở tài khoản.
  - `toa_do_gps`: vị trí qua dịch vụ định vị, cho biết nhà ở, nơi khám bệnh, nơi lễ.
  - `danh_sach_ung_dung`: theo dõi hành vi trên mạng, có thể lộ sức khỏe, tôn giáo, nợ nần.
  - Căn cứ: Nghị định 356/2025, Điều 4 khoản 1.

## 3 · Cần thiết và cân xứng

- Quét mặt mỗi ca có cần không, hay mỗi tuần, hay chỉ khi có dấu hiệu bất thường? Vì sao: không cần mỗi ca. Đề xuất quét một lần ngẫu nhiên mỗi tuần, cộng thêm khi có dấu hiệu lạ (đổi thiết bị, đăng nhập hai nơi, khách báo sai người). Lịch ngẫu nhiên khiến người mượn tài khoản không đoán được, mà số ảnh giảm từ mỗi ca xuống khoảng một ảnh mỗi tuần. Ai không muốn quét được gọi video hoặc xác minh tại văn phòng, không bị mất cuốc trong lúc chờ. Ưu tiên so khớp ngay trên điện thoại; sau 8 tuần so số vụ phát hiện rồi mới xét tăng tần suất.
- Có cần gửi `anh_cccd` sang nhà cung cấp không, hay chỉ lần đầu: chỉ lần đầu, để tạo vector tham chiếu đã đối chiếu giấy tờ. Các lần sau so ảnh mới với vector đó. Tốt hơn nữa là nhân viên đối chiếu căn cước tại Việt Nam, không gửi `anh_cccd` đi.
- GPS mỗi giây kể cả lúc không chở khách có cần không: không. Phanh gấp và quá tốc độ chỉ liên quan tới khách khi đang có chuyến, nên chỉ ghi từ lúc nhận chuyến tới lúc trả khách. Xử lý gia tốc trên điện thoại và chỉ gửi sự kiện (phanh gấp, quá tốc độ); GPS lấy mỗi 5 giây, dày hơn quanh lúc có sự kiện. Ghi lúc không chở khách là theo dõi đời tư và vướng Luật 91, Điều 31.3.a.
- Những trường máy báo "thu thừa", nhóm xử lý thế nào: `danh_ba_dien_thoai` và `danh_sach_ung_dung` không phục vụ mục đích nào. Tắt SDK ở bản app kế tiếp, gỡ quyền đọc danh bạ, yêu cầu bên SDK xóa dữ liệu đã nhận và xác nhận bằng văn bản. Không tạo thêm mục đích để hợp thức hóa hai trường này.
- Điều khoản "nhà cung cấp dùng ảnh để cải thiện mô hình": chấp nhận, đàm phán lại hay từ chối: từ chối. Đây là mục đích riêng của FaceCheck, tài xế không hề thỏa thuận; ảnh khuôn mặt "đã ẩn danh hóa" vẫn có thể nhận ra người. Đàm phán lại hợp đồng: cấm dùng lại ảnh, rút thời gian lưu từ 90 ngày xuống 24 giờ, CaseCo có quyền kiểm tra. FaceCheck không chịu thì đổi nhà cung cấp.

## 4 · Chuyển ra nước ngoài

- Các chặng ra nước ngoài nhóm tìm được:
  1. App gửi `anh_khuon_mat`, `anh_cccd` tới API FaceCheck ở Singapore (phần A mục 2).
  2. Kho tài xế sao lưu hằng đêm sang đám mây vùng Singapore, gồm cả ảnh, vector và GPS (ghi chú vận hành).
  3. SDK phân tích nhận danh bạ và danh sách ứng dụng: **chưa rõ nơi lưu**, coi là nước ngoài tới khi xác minh.
  - Máy đếm thêm dòng A5 (FaceCheck dùng lại ảnh). Đó là việc dùng tiếp ở Singapore, không phải một lần chuyển mới từ Việt Nam.
- Hồ sơ cần lập, gửi ai, hạn bao lâu: hồ sơ đánh giá tác động chuyển dữ liệu xuyên biên giới (báo cáo Mẫu số 09, kèm Mẫu 01a/01b; Nghị định 356, Điều 18), gửi 01 bản chính cho A05, Bộ Công an trong 60 ngày kể từ ngày đầu tiên chuyển (Luật 91, Điều 20.2). Hồ sơ DPIA này cũng gửi A05 trong 60 ngày kể từ ngày đầu xử lý (Điều 21.1). Sao lưu có thể đã chạy từ trước: đội hạ tầng cần xác nhận ngày đầu tiên, vì hạn 60 ngày có thể đã trôi qua. Không dựa vào miễn trừ "dữ liệu người lao động trên đám mây" (Điều 20.6.b) khi chưa rõ tài xế có phải người lao động của CaseCo không.

## 5 · Quyền của tài xế

- Tài xế được biết những gì trước khi bật tính năng: thông báo một trang trong app, tối thiểu 14 ngày trước khi chạy. Nội dung gồm dữ liệu nào được thu và lúc nào, loại nào là nhạy cảm, mục đích, ai nhận và ở nước nào, lưu bao lâu, điểm tính ra sao và ảnh hưởng gì, cách xác minh thay thế, nơi khiếu nại.
- Tài xế khiếu nại điểm an toàn hoặc khóa tài khoản sai ở đâu, ai xem lại: mục "Khiếu nại" trong app, hotline tài xế hoặc văn phòng. Khóa tài khoản: người trực xác minh qua video trong 30 phút, tài khoản chưa khóa khi chưa có người xem. Điểm an toàn: Trưởng nhóm Quản lý tài xế xem lại, trả lời trong 2 ngày làm việc, kết luận trong 10 ngày; mức ưu tiên giữ như cũ trong lúc chờ. Khóa sai thì bù thu nhập theo trung bình giờ của tài xế đó.
- Thời hạn lưu ảnh, vector, GPS và việc khi hết hạn (nhóm đề xuất, chờ Pháp chế duyệt):
  - Ảnh khuôn mặt: xóa trong 24 giờ sau khi có kết quả, ở cả CaseCo và FaceCheck. Ảnh đang có khiếu nại giữ tới khi giải quyết xong.
  - Vector: giữ khi tài xế còn hoạt động, xóa trong 30 ngày sau khi nghỉ.
  - GPS và gia tốc thô: 30 ngày, sau đó chỉ giữ số sự kiện. Điểm tuần: 12 tháng.
  - Xóa xong có biên bản; bản sao lưu hết vòng đời trong 30 ngày và không được khôi phục lại dữ liệu đã xóa.
- Tài xế rút đồng ý hoặc phản đối ở đâu, CaseCo phải phản hồi và thực hiện trong bao lâu (Nghị định 356, Điều 5), và việc phải báo tới FaceCheck: gửi ở Cài đặt › Quyền riêng tư hoặc văn phòng. CaseCo phản hồi trong 2 ngày làm việc, thực hiện trong 15 ngày, hoặc 20 ngày khi FaceCheck phải cùng ngừng (Điều 5.2); gia hạn tối đa một lần, không quá 15 ngày, có nêu lý do. CaseCo chuyển yêu cầu cho FaceCheck trong 1 ngày làm việc và nhận xác nhận đã xóa. Phần dựa trên thỏa thuận (Điều 19.1.d) được luật loại trừ khỏi hạn này, nhưng CaseCo vẫn cam kết theo cùng hạn và đưa cách xác minh thay thế.
- Nếu ảnh, vector hoặc GPS bị lộ: báo tài xế trong bao lâu, báo cơ quan nào theo mẫu nào, lưu hồ sơ vi phạm bao lâu, FaceCheck phải báo CaseCo thế nào (Nghị định 356, Điều 28–29):
  - Báo tài xế không quá **72 giờ** kể từ khi phát hiện, tính cả cuối tuần (Điều 29.1.a): loại dữ liệu bị lộ, rủi ro, cách tự bảo vệ, đầu mối.
  - Báo A05 hoặc Cổng thông tin quốc gia về bảo vệ dữ liệu cá nhân theo Mẫu số 08 (Điều 28). CaseCo gửi cùng lúc với tài xế, không quá 72 giờ.
  - Lưu hồ sơ vi phạm ít nhất 5 năm kể từ khi khắc phục xong (Điều 29.1.c).
  - Hợp đồng buộc FaceCheck báo CaseCo trong 24 giờ, qua đường dây trực 24/7. CaseCo tính 72 giờ từ lúc FaceCheck phát hiện để an toàn.

## 6 · Kết luận

**Kết luận:** CHAP_NHAN_CO_DIEU_KIEN

<!-- Một trong: CHAP_NHAN · CHAP_NHAN_CO_DIEU_KIEN · DUNG -->

- Điều kiện kèm theo (nếu có): đặc tả bản 0.9 **không được chạy nguyên trạng**.
  - **Dừng hẳn:** FaceCheck dùng ảnh để cải thiện mô hình (P6); ghi GPS khi không chở khách (P7); SDK thu danh bạ và danh sách ứng dụng.
  - **Dừng tới khi có thỏa thuận mới với tài xế và DPIA cập nhật:** dùng điểm để xét thưởng (P4) và kỷ luật (P5).
  - **FaceCheck (P1) chỉ chạy khi đủ:** hợp đồng xử lý dữ liệu đã ký (xóa 24 giờ, cấm dùng lại, báo sự cố 24 giờ); phụ lục thỏa thuận với tài xế; quét theo tuần và khi bất thường; có cách xác minh thay thế; người xem trước khi khóa.
  - **SafeScore (P2) chỉ chạy thử 8 tuần, không gắn hậu quả, khi đủ:** Pháp chế xác nhận cơ sở theo dõi vị trí (Điều 31.3.a); chỉ ghi khi có chuyến. Xếp ưu tiên (P3) xét lại sau chạy thử.
  - **Chung:** bản sao lưu về Việt Nam hoặc bỏ ảnh, vector, GPS; hồ sơ Mẫu 09 và Mẫu 10 xong trước ngày chạy; lịch xóa đã hoạt động. Thiếu một điều kiện thì phần liên quan là dừng.
- Rủi ro còn lại cao nhất và vì sao chấp nhận được hoặc không: điểm 4, ở R2 (khóa nhầm), R3 (giảm cuốc theo điểm), R5 (dữ liệu ở Singapore) và R9 (cảm biến sai). Chấp nhận được vì có người xem trước khi tài xế mất thu nhập, sai thì sửa và bù được. Lộ sinh trắc (R1) còn 3 điểm nhưng mức hại vẫn là 3, vì khuôn mặt không đổi được; nhóm chỉ giảm được khả năng xảy ra. Các điểm "sau" chỉ đúng khi biện pháp đã làm thật; hôm nay rủi ro vẫn ở mức trước biện pháp, cao nhất là 9.
- Người ký (owner nghiệp vụ): Trưởng khối Vận hành · Nhân sự bảo vệ dữ liệu: DPO của CaseCo · Ngày: 07/12/2026. Xem lại sau 8 tuần chạy thử hoặc khi đổi nhà cung cấp, mục đích hay trường dữ liệu.
