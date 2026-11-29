# Audible removes download option for purchased audiobooks

!!! info "Nguồn"
    Nguồn gốc: <https://consumerrights.wiki/w/Audible_removes_download_option_for_purchased_audiobooks>

    Chất lượng phân tích: fulltext

Audible đã loại bỏ tùy chọn tải tệp trực tiếp từ trang web tại thị trường Mỹ, chuyển sang cơ chế nghe trực tuyến và giới hạn ứng dụng phát.
Động thái này thu hẹp quyền lưu trữ ngoại tuyến của người dùng, làm gia tăng sự phụ thuộc vào các công cụ bên thứ ba mô phỏng thiết bị.

## Vấn đề

Theo nguồn tin từ Good e-Reader vào tháng 8/2026, nền tảng sách nói Audible (thuộc Amazon) đã gỡ bỏ nút tải trực tiếp tệp sách nói đã mua trên giao diện thư viện web tại Mỹ. Các tài liệu hướng dẫn của Audible cho thấy bước tải tệp qua trang web tồn tại vào tháng 4/2026 nhưng đã bị xóa bỏ trong bản cập nhật tháng 7/2026.

Động thái này diễn ra sau khi Amazon lần lượt khai tử ứng dụng Windows cũ (ngừng hỗ trợ hoàn toàn vào tháng 7/2022) và chấm dứt hỗ trợ ứng dụng Android trên Windows 11. Do đó, người dùng máy tính bàn bị mất phương thức chính thức để tải về và lưu trữ các tệp sách nói nguyên bản phục vụ mục đích ngoại tuyến cá nhân. Về mặt pháp lý, Điều khoản dịch vụ của Audible xác định việc mua sách thực chất là mua một giấy phép sử dụng có giới hạn, không độc quyền và không thể chuyển nhượng, đồng thời nghiêm cấm mọi hành vi can thiệp hay vượt qua hệ thống quản lý bản quyền kỹ thuật số (DRM).

## Cách hoạt động

Sau khi nút tải trực tiếp bị vô hiệu hóa, hệ thống phân phối nội dung trên máy tính của Audible hoạt động theo các luồng sau:

- **Trình duyệt web:** Chỉ hỗ trợ phát trực tuyến (streaming) qua Cloud Player. Theo tài liệu của Audible, tính năng này bắt buộc thiết bị phải duy trì kết nối Internet liên tục.
- **Kênh máy tính chính thức:** Trên Windows 10 và 11, nền tảng chuyển hướng người dùng sang công cụ AudibleSync. Ứng dụng này chỉ cho phép tải nội dung nếu đã mua bằng thẻ tín dụng hoặc điểm Audible credit, và các bản tải này chỉ dùng để chuyển tiếp sang máy nghe nhạc MP3 tương thích hoặc thiết bị hỗ trợ tiếp cận. Đối với macOS, người dùng phải cài đặt ứng dụng Audible riêng từ App Store.
- **Cơ chế của các công cụ bên thứ ba:** Để lấy tệp lưu trữ, các công cụ cộng đồng như Libation, OpenAudible hay audible-cli hoạt động bằng cách can thiệp vào tầng giao tiếp thiết bị. Cụ thể, OpenAudible và Libation mô phỏng ứng dụng chính thức bằng cách đăng ký một thiết bị ảo (chẳng hạn định danh là thiết bị Android) với hệ thống của Amazon để gửi yêu cầu cấp phép và tải luồng dữ liệu về giải mã thành tệp MP3 hoặc M4B.

## Trade-off và hạn chế

- **Hạn chế đối với người dùng cuối:** Người dùng mất khả năng lưu trữ tệp cục bộ tự do. Theo tài liệu trợ giúp của Audible, phần mềm AudibleSync không hỗ trợ tính năng tải hàng loạt (bulk download). Ngoài ra, các điều khoản cập nhật vào tháng 11/2026 đã loại bỏ câu khuyến khích tải sớm và không còn đề cập việc bảo đảm cho phép tải lại nội dung trong tương lai.
- **Rủi ro kỹ thuật từ phía client bên thứ ba:** Việc giả lập thiết bị đối mặt với cơ chế kiểm soát liên tục từ máy chủ Amazon. Theo tài liệu của OpenAudible, Audible đã thay đổi chính sách phê duyệt và từ chối cấp phép đối với các thiết bị đăng ký từ phiên bản OpenAudible 5.0.2 trở về trước. Hệ thống cũng kích hoạt cơ chế giới hạn tần suất (rate-limiting), trả về lỗi từ chối cấp phép hoặc hạn chế tài khoản ("CustomerThrottled"), buộc người dùng công cụ ngoài phải chờ từ 24 đến 48 giờ theo ghi nhận từ nhà phát triển Libation.
- **Rào cản pháp lý:** Việc sử dụng công cụ bẻ khóa hoặc gỡ bỏ DRM vi phạm trực tiếp Điều khoản sử dụng của Audible và bị coi là bất hợp pháp tại Mỹ theo Đạo luật Bản quyền Thiên niên kỷ Kỹ thuật số (DMCA), dù theo nguồn phản ánh có thể hợp pháp ở một số khu vực tài phán khác.

## Điểm đáng chú ý

- **Đồng bộ chiến lược trong hệ sinh thái Amazon:** Việc loại bỏ tùy chọn tải tệp trên Audible có nét tương đồng với thay đổi trên nền tảng Kindle. Theo The Verge, Amazon cũng đã loại bỏ tính năng "Download & Transfer via USB" đối với sách điện tử Kindle từ ngày 26/02/2025, qua đó dần đóng kín khả năng truy cập tệp dữ liệu trực tiếp của người dùng qua trình duyệt.
- **Mâu thuẫn giữa truyền thông và điều khoản:** Dù trang chủ Audible quảng bá thông điệp người dùng được "giữ mãi mãi" các tựa sách mua bằng credit, các điều khoản cấp phép thực tế lại giới hạn quyền sở hữu thực sự đối với tệp dữ liệu.
- **Phân mảnh theo khu vực:** Theo Good e-Reader, việc gỡ bỏ tính năng tải tệp ban đầu được áp dụng trên trang web Audible tại thị trường Mỹ, trong khi các thị trường quốc tế (như Canada) tại thời điểm ghi nhận vẫn giữ lại nút tải này.
