# Backblaze sending the names of files on B2 to an ad tracker again

!!! info "Nguồn"
    Nguồn gốc: <https://bsky.app/profile/simon.overgrown.garden/post/3n2wkmsxzik2b>

    Chất lượng phân tích: fulltext

Backblaze bị phát hiện gửi tên tập tin của người dùng trên B2 đến trình theo dõi quảng cáo của LinkedIn.
Sự việc này diễn ra sau các tranh cãi về chính sách quyền riêng tư mới và lặp lại sự cố tương tự với Facebook năm 2021.

## Vấn đề
Theo nguồn tin, dịch vụ Backblaze đang chuyển dữ liệu tên tập tin của người dùng trên dịch vụ lưu trữ B2 tới trình theo dõi của LinkedIn. Tình trạng này được phát hiện sau các tranh luận xoay quanh chính sách quyền riêng tư mới của Backblaze, lặp lại sự cố mà công ty từng thừa nhận vào năm 2021 khi chuyển nhầm tên tập tin của người dùng cho Facebook.

## Cách hoạt động
Nguồn tin ghi nhận tác giả đã kiểm tra lại trang web của Backblaze sau các ồn ào về chính sách quyền riêng tư và phát hiện hành vi gửi dữ liệu tên tập tin sang LinkedIn. Tuy nhiên, cơ chế kỹ thuật cụ thể khiến dữ liệu bị gửi đi (như lỗi cấu hình trình theo dõi, mã kịch bản phía giao diện hay lỗ hổng tích hợp) hiện chưa rõ do nguồn không cung cấp chi tiết.

## Trade-off và hạn chế
- Rủi ro quyền riêng tư: Việc tích hợp các công cụ theo dõi tiếp thị trên giao diện quản lý dữ liệu tạo ra nguy cơ rò rỉ siêu dữ liệu (tên tập tin) của người dùng sang các nền tảng quảng cáo bên thứ ba.
- Kiểm soát chất lượng và tuân thủ: Việc sự cố tái diễn với một đối tác quảng cáo khác cho thấy hạn chế trong việc giám sát và cô lập các đoạn mã theo dõi để ngăn chúng thu thập dữ liệu nhạy cảm.
- Thiếu thông tin kỹ thuật: Nguồn hiện tại chưa nêu rõ phạm vi người dùng bị ảnh hưởng, lưu lượng cụ thể bị chia sẻ hay phản hồi chính thức từ Backblaze.

## Điểm đáng chú ý
- Theo nguồn, Backblaze từng thừa nhận vào năm 2021 việc chia sẻ nhầm siêu dữ liệu/tên tập tin với Facebook, và hiện tại dữ liệu lại tiếp tục bị gửi tới LinkedIn.
- Vấn đề chỉ được phát hiện khi người dùng chủ động kiểm tra hệ thống sau các tranh cãi về thay đổi trong chính sách quyền riêng tư của nhà cung cấp.
