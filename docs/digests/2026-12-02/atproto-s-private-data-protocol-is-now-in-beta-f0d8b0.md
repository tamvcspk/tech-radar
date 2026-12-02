# ATProto's private data protocol is now in beta

!!! info "Nguồn"
    Nguồn gốc: <https://atproto.com/blog/the-spaces-public-beta-is-now-live>

    Chất lượng phân tích: fulltext

ATProto mở rộng giao thức với bản beta công khai của tính năng spaces nhằm hỗ trợ dữ liệu và nhóm tương tác có phạm vi phân quyền ngoài mạng công cộng.
Hệ sinh thái đã cập nhật công cụ và ghi nhận hơn 1.300 máy chủ PDS kích hoạt hỗ trợ ngay sau khi phát hành.

## Vấn đề

Phần lớn tương tác trực tuyến của người dùng diễn ra trong các mối quan hệ riêng tư hoặc nhóm nhỏ như chia sẻ ảnh gia đình, cộng đồng địa phương hay bộ sưu tập cá nhân. Tuy nhiên, các trải nghiệm này chủ yếu bị giam lỏng trong các nền tảng tập trung vốn ưu tiên chỉ số tương tác. Trong khi đó, giao thức ATProto ban đầu chủ yếu thiết kế cho mạng xã hội mở và dữ liệu công khai trên toàn internet, chưa có cơ chế phù hợp cho các phạm vi giao tiếp hẹp hơn.

## Cách hoạt động

Spaces được xem như một phiên bản thu nhỏ, nhẹ và ít chi phí vận hành của mạng ATProto toàn cầu:
- **Lưu trữ và định dạng:** Dữ liệu trong không gian (space) vẫn lưu trữ trực tiếp trên máy chủ PDS (Personal Data Server) của người dùng, được định nghĩa thông qua các lexicon và tương thích trên nhiều giao diện ứng dụng.
- **Ranh giới truy cập:** Thay vì công khai và phát rộng như ATProto mặc định, một space xác định ngữ cảnh xã hội cùng ranh giới truy cập. Bất kỳ cá nhân hoặc ứng dụng nào được cấp quyền vào một space đều có thể truy cập toàn bộ dữ liệu nằm trong không gian đó.
- **Tính linh hoạt của nhóm:** Quy chuẩn mở Atmosphere Groups xây dựng trên spaces cho phép tạo nhóm hoạt động độc lập với một ứng dụng cụ thể. Người dùng có thể mang theo nhóm dữ liệu này khi chuyển đổi hoặc sử dụng đồng thời trên nhiều ứng dụng khác nhau trong hệ sinh thái Atmosphere bằng tài khoản ATProto sẵn có.

## Trade-off và hạn chế

- **Ranh giới quyền hạn dạng nhị phân:** Cơ chế cấp quyền hoạt động ở cấp độ toàn bộ space; khi một bên được cấp quyền, họ sẽ xem được tất cả dữ liệu bên trong không gian đó. Nguồn chưa nêu chi tiết về khả năng phân quyền chi tiết (fine-grained access control) cho từng bản ghi riêng lẻ.
- **Giao thức mới ở bản beta:** Do là giao thức mới ra mắt, sản phẩm vẫn còn những điểm chưa hoàn thiện ("rough edges") cần tiếp tục xử lý cùng cộng đồng.
- **Chi tiết bảo mật và mã hóa:** Cơ chế đồng bộ mới và phương thức kỹ thuật cụ thể để bảo vệ dữ liệu private/nhóm chưa được nguồn giải thích cụ thể.

## Điểm đáng chú ý

- **Độ phủ hạ tầng ban đầu:** Theo nguồn, hơn 1.300 máy chủ lưu trữ PDS đã kích hoạt hỗ trợ spaces trong vòng 24 giờ kể từ thời điểm phát hành.
- **Sự tham gia của mạng lưới:** Tính năng được kích hoạt trên các nhà cung cấp hạ tầng chính như Bluesky, Self Hosted Social, Eurosky, Blacksky và Northsky.
- **Bộ công cụ phát triển:** Đã cập nhật bản PDS tham chiếu (reference PDS), tài liệu, hướng dẫn cơ chế đồng bộ, tiện ích Jetstream spaces, và các SDK chính thức bằng Go và TypeScript.
- **Lộ trình:** Bản alpha từng ra mắt vào tháng 8 (theo nguồn) trước khi trải qua giai đoạn thiết kế mở để chuyển thành bản beta công khai hiện tại. Ứng dụng chia sẻ ảnh Grain là một ví dụ đã tích hợp Atmosphere Groups dựa trên giao thức này.
