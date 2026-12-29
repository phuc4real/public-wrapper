# PHIMNGON

Ứng dụng xem phim gọn nhẹ cho **Windows** và **Android** — giao diện tối giản, trình phát mượt mà, nhớ tập đang xem, hỗ trợ Cast ra TV và tự cập nhật ngay trong ứng dụng.

## Tải về

Vào trang **[Releases mới nhất](https://github.com/phuc4real/public-wrapper/releases/latest)** và chọn đúng bản cài cho thiết bị của bạn:

| Nền tảng | Tệp tải về | Yêu cầu hệ thống |
|---|---|---|
| **Windows** | `PHIMNGON_<phiên-bản>_x64-setup.exe` | Windows 10 / 11 (64-bit) |
| **Android** | `PHIMNGON_<phiên-bản>_arm64.apk` | Android 7.0 trở lên (arm64) |

## Tính năng chính

- **Đa nền tảng & Android TV:** Windows, Android và Android TV / Google TV với giao diện tối dịu mắt đạt chuẩn tương phản WCAG AA, tối ưu cho cả chuột/phím tắt, cảm ứng lẫn điều khiển từ xa D-pad.
- **Trình phát tối ưu & Mini-Player:** tua nhanh, nút **`+85s`** bỏ qua mở đầu (phím `S`), đổi tốc độ, tuỳ chỉnh khung hình & tỉ lệ (`Vừa khung`, `Lấp đầy`, `Phóng nhẹ`, `Kéo giãn`; `16:9`, `4:3`, `21:9`), chế độ rạp kèm tab Thông tin, phụ đề tuỳ chỉnh (cỡ chữ, nền, lệch thời gian), cử chỉ vuốt chỉnh độ sáng/âm lượng/tua trên điện thoại (tự tạm dừng khi rút tai nghe), bảng điều khiển bottom sheet gọn gàng trên mobile, trình phát thu nhỏ **Mini-Player** tiếp tục phát khi duyệt trang khác trong app và hình trong hình (Picture-in-Picture).
- **Cast ra TV (Android):** phát trực tiếp lên Chromecast / Android TV / Google TV kèm phụ đề và thanh tua ngay trên điện thoại.
- **Thư viện Yêu thích & Lịch sử dùng chung:** phân loại phim yêu thích theo trạng thái xem (**Đang xem**, **Muốn xem**, **Đã xong**, **Tạm dừng**), bật/tắt báo tập mới riêng từng phim, tự động đưa phim vừa có tập mới lên hàng *Xem tiếp* kèm nhãn `+N tập mới`; lọc theo nguồn, trạng thái & từ khoá, hoàn tác khi xoá nhầm.
- **Nhiều nguồn phim:** dễ dàng chuyển đổi nguồn trong Cài đặt, hiển thị thông báo khi nguồn đang chậm hoặc bảo trì, tìm kiếm có gợi ý trực tiếp và lọc kết hợp nhiều tiêu chí với cuộn vô hạn.
- **Đồng bộ đám mây (tuỳ chọn):** ghép nối giữa Windows và Android chỉ bằng mã 6 số có mã hoá đầu cuối, hoặc dùng máy chủ riêng.
- **Tuỳ chọn mạng & chẩn đoán:** hỗ trợ DNS an toàn (DoH), proxy HTTP/HTTPS, tự xoay domain dự phòng ổn định và công cụ **Chẩn đoán nhanh** kiểm tra đồng thời các nguồn kèm sao chép báo cáo lỗi ẩn danh.
- **Riêng tư & sao lưu:** không cần tài khoản, không thu thập dữ liệu hay analytics; hỗ trợ xuất/nhập dữ liệu JSON.
- **Tự cập nhật:** kiểm tra, tải và cài đặt bản mới (cùng cập nhật nhanh phần giao diện) trực tiếp trong **Cài đặt → Giới thiệu & cập nhật** trên cả Windows và Android.

## Hướng dẫn cài đặt

### Windows
1. Tải tệp `PHIMNGON_x.y.z_x64-setup.exe` từ mục [Releases](https://github.com/phuc4real/public-wrapper/releases/latest).
2. Mở tệp cài đặt. Nếu Windows SmartScreen hiện cảnh báo do ứng dụng phát hành độc lập, chọn **More info → Run anyway**.
3. Từ các phiên bản sau, ứng dụng sẽ tự kiểm tra và cập nhật ngay bên trong.

### Android
1. Tải tệp `PHIMNGON_x.y.z_arm64.apk` về điện thoại.
2. Mở tệp APK để cài đặt; nếu hệ thống yêu cầu, bật **Cho phép cài ứng dụng từ nguồn này**.
3. Từ các phiên bản sau, bạn có thể kiểm tra và tải bản mới ngay trong **Cài đặt → Giới thiệu & cập nhật**.

## Câu hỏi thường gặp

**Ứng dụng có miễn phí không?**
Hoàn toàn miễn phí, không yêu cầu đăng nhập và không thu thập dữ liệu cá nhân.

**Tại sao Windows hoặc Android hiện cảnh báo khi cài đặt?**
Ứng dụng được phát hành độc lập ngoài Microsoft Store và Google Play nên không có chứng chỉ ký trả phí của kho ứng dụng. Hãy luôn tải trực tiếp từ [GitHub Releases](https://github.com/phuc4real/public-wrapper/releases) của repository này.

**Dữ liệu yêu thích và lịch sử được lưu ở đâu?**
Toàn bộ dữ liệu nằm trực tiếp trên thiết bị của bạn. Bạn có thể sao lưu hoặc chuyển máy bất kỳ lúc nào bằng tính năng **Xuất / Nhập dữ liệu (JSON)** trong Cài đặt.

**Gặp lỗi hoặc muốn góp ý thì báo ở đâu?**
Mở một issue mới tại [GitHub Issues](https://github.com/phuc4real/public-wrapper/issues), ghi rõ phiên bản ứng dụng và hệ điều hành đang dùng.

## Tuyên bố miễn trừ

PHIMNGON chỉ là ứng dụng trình duyệt và trình phát giao diện cho các nguồn dữ liệu công khai từ bên thứ ba. Ứng dụng không lưu trữ, tải lên hay phân phối bất kỳ tệp video nào. Mọi nội dung hiển thị thuộc trách nhiệm của nguồn cung cấp tương ứng.
