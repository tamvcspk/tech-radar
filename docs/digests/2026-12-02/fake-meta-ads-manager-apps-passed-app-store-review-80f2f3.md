# Fake Meta Ads Manager apps passed App Store review; two ran as Apple's top ad

!!! info "Nguồn"
    Nguồn gốc: <https://husseinsaleh.com/2026/12/01/fake-meta-ads-manager-apps-pass-app-store-review-apple-ads/>

    Chất lượng phân tích: fulltext

Nhiều ứng dụng mạo danh Meta Ads Manager đã lọt qua quy trình duyệt App Store và chiếm vị trí quảng cáo tìm kiếm cao nhất để đánh cắp phiên đăng nhập Facebook.
Kẻ tấn công sử dụng máy chủ kích hoạt giao diện giả lập và trình duyệt nhúng nhằm thu thập cookie phiên, vô hiệu hóa lớp bảo vệ 2FA của nạn nhân.

## Vấn đề

Nhiều ứng dụng giả mạo công cụ Meta Ads Manager đã vượt qua quy trình kiểm duyệt (App Review) của Apple và xuất hiện công khai trên App Store, thậm chí chiếm vị trí quảng cáo tìm kiếm trả phí hàng đầu (Apple Search Ads) bên trên cả ứng dụng chính thức của Meta. Theo nguồn, trong khoảng thời gian từ ngày 18 đến 30 tháng 11 năm 2026, có 19 ứng dụng dạng này từ 19 tài khoản lập trình viên khác nhau được phát hành.

Nguyên nhân bắt nguồn từ việc quy trình App Review chỉ đánh giá ứng dụng một lần tại thời điểm nộp kiểm duyệt. Điều này tạo kẽ hở cho các ứng dụng hiển thị một giao diện tiện ích thông thường đối với người kiểm duyệt, nhưng chuyển hướng thành công cụ đánh cắp thông tin người dùng ngay sau khi được phê duyệt.

## Cách hoạt động

- **Cơ chế ngụy trang và kích hoạt từ xa (Decoy & Switch):** Ứng dụng mang bản chất của hai hệ thống trong một. Khi ở chế độ duyệt hoặc khi ngắt kết nối mạng (chế độ máy bay), ứng dụng hoạt động như một tiện ích kinh doanh hợp lệ (như sổ ghi chép, bảng giá, sơ đồ khách hàng với dữ liệu mẫu) khớp với mô tả trên App Store. Sau khi được duyệt, kẻ tấn công kích hoạt công tắc từ phía máy chủ mà không cần tải lên bản cập nhật nhị phân mới, biến ứng dụng thành giao diện "Meta Ads Manager".
- **Trình duyệt nhúng nội bộ thay vì API an toàn:** Ứng dụng không sử dụng framework đăng nhập an toàn của Apple (`ASWebAuthenticationSession`), Safari (`SafariServices`) hay Facebook SDK chính thức. Thay vào đó, nó mở trang đăng nhập thật `facebook.com` bên trong trình duyệt nhúng của ứng dụng thông qua WebKit (`WKWebsiteDataStore`).
- **Đánh cắp cookie phiên để vượt 2FA:** Vì trang đăng nhập là trang thật của Facebook, nạn nhân nhập mật khẩu và mã xác thực hai yếu tố (2FA) thành công. Ứng dụng sau đó trích xuất toàn bộ cookie phiên (bao gồm `c_user`, `xs`, `datr`...) bằng mã script can thiệp (`WKUserScript`) và gửi dữ liệu về máy chủ của kẻ tấn công qua `URLSession`.
- **Chiếm đoạt tài nguyên:** Phiên đăng nhập được tạo từ chính thiết bị và vị trí của nạn nhân nên không kích hoạt cảnh báo bất thường từ thiết bị lạ. Theo thử nghiệm của tác giả vào năm 2025 với tài khoản thử nghiệm của Meta, chỉ trong 2 đến 4 giờ sau khi đăng nhập, tài khoản quảng cáo và danh mục kinh doanh đã bị tước đoạt, đồng thời xuất hiện các bài đăng vi phạm chính sách dẫn đến việc tài khoản bị khóa vĩnh viễn.

## Trade-off và hạn chế

- **Về phía kẻ tấn công:** Mô hình này phụ thuộc hoàn toàn vào máy chủ điều khiển từ xa; nếu mất kết nối mạng hoặc công tắc tắt, ứng dụng chỉ là công cụ rác không có khả năng lừa đảo. Kẻ tấn công cũng phải liên tục đánh đổi chi phí duy trì hàng loạt tài khoản lập trình viên khác nhau (theo nguồn là 19 tài khoản cho 19 ứng dụng) do ứng dụng sẽ bị Apple xóa bỏ khi bị phát hiện công khai.
- **Về phía cơ chế kiểm soát của Apple:** Việc kiểm duyệt tĩnh tại thời điểm nộp mã nguồn không thể phát hiện các hành vi bị ẩn kích hoạt động từ máy chủ. Đồng thời, hệ thống Apple Search Ads bộc lộ hạn chế trong việc rà soát vi phạm bản quyền và chính sách quảng cáo, cho phép ứng dụng mạo danh dùng biểu tượng và tên gọi thương hiệu của Meta để đấu giá vượt lên ứng dụng gốc. Việc gỡ bỏ ứng dụng sau khi phát hiện chỉ xử lý được từng trường hợp đơn lẻ mà không ngăn chặn được phương thức lặp lại.

## Điểm đáng chú ý

- **Dấu vết kỹ thuật chung:** Cả ba ứng dụng được phân tích sâu đều dùng chung danh sách tên cookie Facebook, các khóa lưu trữ nội bộ (như `saved_fb_c_user`, `pending_switch_backup_cookies`), bộ lọc tiêu đề trang của Facebook và chứa cả các chuỗi ký tự tiếng Việt (như "trình duyệt", "hỗ trợ", "Trên Facebook"), cho thấy chúng xuất phát từ một bộ mã nguồn và một đơn vị vận hành.
- **Lỗ hổng quy trình kiểm duyệt kéo dài:** Sơ đồ tấn công này từng được tác giả báo cáo chi tiết kèm dữ liệu mạng và mẫu phân tích cho Apple vào tháng 7 năm 2025 (mã báo cáo OE110287657691), nhưng Apple chỉ gỡ lẻ tẻ các ứng dụng và đóng báo cáo với lý do ngoài phạm vi. Dù Apple đã cập nhật điều khoản 2.5.19 vào tháng 10 năm 2026 để cấm che giấu tính năng, làn sóng 19 ứng dụng mới vẫn lọt qua chỉ 6 tuần sau đó.
