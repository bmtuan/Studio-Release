# Changelog

## v0.1.6 — 2026-12-31

- Trộn Clip: trộn xong tự chuyển sang Edit Video và render; 0.1.6
  - Trang Trộn Clip có công tắc "Xong thì chuyển sang Edit Video và render", bật sẵn.
  - Dùng thiết lập ở trang Edit Video lúc bấm trộn; thiết lập còn thiếu thì báo ngay.
  - Tiêu đề lấy tên video gốc và đánh số phần theo thứ tự; bản trộn vẫn được giữ lại.

## v0.1.5 — 2026-12-30

- Trộn Clip thay Video Mixer: thêm cách cắt đều 8-10 giây, chia 1-20 phần; 0.1.5
  - Trang "Video Mixer" được thay bằng "Trộn Clip": chia video dài thành 1-20 phần,
    cắt mỗi phần thành clip ngắn, xáo trộn rồi ghép thành một video 1-2 phút.
  - Chọn cách cắt: cắt đều 8-10 giây (mặc định), hoặc dò chỗ im lặng / chuyển cảnh
    như trước (đoạn 5-20 giây).
  - Cắt đều luôn ra đúng độ dài đã chọn, miễn là mỗi phần đủ dài.
  - Thiết lập đã lưu vẫn dùng được.

## v0.1.4 — 2026-12-28

- Video Mixer: đổi tên từ Trộn Đoạn, khớp cách chọn đoạn với script gốc; 0.1.4
  - Trang "Trộn Đoạn" đổi tên thành "Video Mixer"; thiết lập đã lưu vẫn dùng được.
  - Dò chuyển cảnh ở cỡ hình gốc nên điểm cắt sát với script hơn.
  - Độ dài mỗi video chọn theo giây chẵn; hai cách ghép lệch như nhau thì lấy cách ngắn hơn.
  - Video không có tiếng: bỏ phần lẻ dưới một giây ở cuối khi tính chỗ cắt đều.

## v0.1.3 — 2026-12-28

- Trộn Đoạn: cắt video dài, xáo trộn thành nhiều video ngắn; 0.1.3
  - Trang mới "Trộn Đoạn": cắt video ở chỗ im lặng (thiếu thì thêm chỗ chuyển cảnh)
    thành các đoạn 5-20 giây, xáo trộn rồi ghép thành 1-10 video dài 1-2 phút.
  - Mỗi nhóm chỉ dùng các đoạn trong phần của mình, không lặp lại đoạn nào.
  - Kết quả nằm cạnh video gốc trong thư mục _mix, mỗi lần chạy một thư mục mới.

## v0.1.2 — 2026-12-21

- Edit Video: lấy video từ kênh YouTube; hiện phiên bản
  - Nguồn video mới "Kênh YouTube": mỗi kênh gắn một thư mục, sửa được link.
    Mỗi lần bấm, mỗi kênh tải 1 video chưa từng tải rồi edit theo thiết lập chung.
  - Chọn video: mới nhất, cũ nhất, phổ biến, ngẫu nhiên. Lịch sử theo từng kênh,
    video đã có trong thư mục được nhận luôn, chặn thêm kênh trùng.
  - Tùy chọn xóa video gốc sau khi edit xong.
  - Danh sách kênh gọn mỗi kênh một dòng, có lọc và chọn tất cả.
  - Hiện phiên bản ở thanh bên.
- Khớp chữ, khung hình và bố cục với tool gốc
  - Sub nhảy: kiểu nghiêng, nhịp gõ chữ, tốc độ nảy theo tốc độ video, chia thời gian giữa các cụm.
  - Nền mờ và cách cắt khung giống từng điểm ảnh.
  - Auto-Short, Video Dài → Ngắn, Edit Video Short: viết lại phần chữ (cỡ, vị trí, ngắt cụm, hook, tiêu đề).
  - Edit Video Short: ba bố cục theo số đo gốc, nền sóng âm mới, hook dự phòng từ câu nói đầu tiên.
  - Video Dài → Ngắn: hook có cả khi giữ giọng gốc; chế độ khung chỉ hiện khi bật thanh tiêu đề.

## v0.1.1 — 2026-12-17

- Logo mới cho ứng dụng.
- Cửa sổ luôn mở ở trạng thái phóng to.

## v0.1.0 — 2026-12-17

- Bản phát hành đầu tiên của Studio: dựng video hàng loạt, video ngắn, giọng nói, xử lý hình, hàng đợi và cài đặt.
- Kích hoạt bằng license key ở trang Kích hoạt.
- Tự tìm bản mới; tải và cài ở Cài đặt → Cập nhật.
