# BIM nhà xe Bách Khoa — bản HTML độc lập

**Mở mô hình:** https://ductai06-dev.github.io/nha-xe-dhbk-rev2/bim-rebar/

Tải `index.html` rồi bấm đúp để xem offline bằng Chrome hoặc Edge. Tệp chứa sẵn mô hình, Three.js và 17 ảnh bản vẽ nguồn; không cần Python, tài khoản hay tải thư viện từ Internet.

## Các tab

| Tab | Nội dung |
|---|---|
| BIM toàn bộ | BTCT, kiến trúc, kết cấu thép, MEP & đèn trong cùng khung 3D; bật/tắt bộ môn, làm mờ mái/bê tông, phóng khối mới |
| BTCT & cốt thép | 23 cấu kiện, 924 thanh; xem chi tiết, bung lớp thép, lọc Ø và nguồn bản vẽ |
| Kiến trúc BIM | 17 đối tượng thuộc khối xây mới |
| Kết cấu thép BIM | 5 khung K1 mới, K2 hiện hữu, 10 cột, 14 tuyến xà gồ và giằng |
| MEP & đèn BIM | 331 bóng / 83 máng theo nét toàn khu; thoát nước, điện, 8 camera và PCCC |
| Thống kê thép | 78 dòng thống kê BTCT; tải CSV |

Chuột trái để xoay, chuột phải để di chuyển, cuộn để phóng. Bấm **Xem tờ nguồn** để mở bản vẽ đã nhúng. Bấm **PNG** để lưu góc nhìn hoặc **Tải index.html** để giữ một bản đầy đủ trên máy.

Mở trực tiếp tab tổng hợp: **https://ductai06-dev.github.io/nha-xe-dhbk-rev2/bim-rebar/#all**. Có 799 đối tượng cấp cấu kiện và 924 thanh BTCT trong mô hình tổng hợp; các bộ môn dùng cùng lưới trục mm.

## Hồ sơ và phạm vi cần duyệt

Nguồn: `261126 Nha xe.pdf` (34 trang) và `ket cau nha xe.pdf` (8 trang).

- Các mô hình đang ở trạng thái **nháp, chưa duyệt**. Đường cong và nút kèo là hình nội suy, chưa dùng gia công.
- E101 ghi 96 bóng / 24 máng trong bảng chú thích; các tuyến vector toàn khu cho 331 bóng / 83 máng. Cần xác nhận phạm vi của bảng chú thích.
- Một số vị trí/cao độ thiết bị, tuyến thoát nước và sơ đồ giằng chỉ là tham chiếu; ghi chú nằm trong thuộc tính và **Các điểm cần xác nhận**.
- Tab toàn bộ quy X BTCT về lưới chung theo X = 30.000 − X gốc. BTCT có móng/cổ cột ở trục 6–10, K1 mới ở trục 5–9: khác biệt phạm vi tại trục 5/10 cần đối chiếu, không tự bổ sung/di chuyển cấu kiện nguồn.
- Chỉnh sửa dữ liệu, nhận dạng PDF mới, dựng lại thép và xuất IFC/Excel dùng ứng dụng Python trên máy. Bản HTML phục vụ xem và chia sẻ dữ liệu đã đóng gói.

## Kiểm tra

114 kiểm tra Python đạt. Trình duyệt đã kiểm tra mở HTML offline, bốn mô hình và tab tổng hợp, ảnh nguồn, bung lớp thép, bật/tắt bộ môn/lớp, xuất CSV, tải HTML và mở lại khi mất mạng, màn hình điện thoại 390 px.

`build.json` ghi mã SHA-256, kích thước tệp và số đối tượng. Bản HTML sử dụng Three.js theo giấy phép MIT, xem `THIRD_PARTY_NOTICES.txt`.
