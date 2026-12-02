# Amazon Ergo: A fast, cost-effective open-weights model

!!! info "Nguồn"
    Nguồn gốc: <https://www.aboutamazon.com/amazon-ergo>

    Chất lượng phân tích: fulltext

Amazon ra mắt Ergo, mô hình lý luận dạng agent mở trọng số được thiết kế cho tác vụ kỹ thuật phần mềm với kiến trúc Mixture-of-Experts đạt 1,1 nghìn tỷ tham số.
Mô hình chú trọng tối ưu chi phí và tốc độ suy luận trên phần cứng Trainium, hỗ trợ tự vận hành hoặc tích hợp qua đám mây với chính sách bảo mật dữ liệu.

## Vấn đề

Các mô hình AI phục vụ tác vụ agent doanh nghiệp và phát triển phần mềm thường đòi hỏi khả năng xử lý các chuỗi tác vụ phức tạp, tự kiểm tra và vận hành tự chủ mà không cần con người can thiệp liên tục. Tuy nhiên, việc triển khai thực tế gặp trở ngại lớn về chi phí suy luận, độ trễ xử lý và sự phụ thuộc vào các mô hình đóng thiếu khả năng tùy biến. Thêm vào đó, việc cấp quyền cho agent thao tác trực tiếp với hệ thống làm tăng nguy cơ an toàn thông tin, chẳng hạn như vô tình xóa tệp, để lộ thông tin xác thực hoặc bị tấn công qua chỉ thị độc hại ẩn trong nội dung đọc.

## Cách hoạt động

- Kiến trúc Mixture-of-Experts (MoE): Mô hình sở hữu tổng cộng 1,1 nghìn tỷ tham số, nhưng theo nguồn, chỉ kích hoạt 55 tỷ tham số cho mỗi token trong quá trình xử lý, giúp tiết kiệm tài nguyên tính toán.
- Quy trình huấn luyện: Hệ thống được tiền huấn luyện trên cụm GPU lớn của AWS với hạ tầng chịu lỗi và tất định theo bit (bitwise deterministic), đạt tỷ lệ goodput 96% theo nguồn. Giai đoạn hậu huấn luyện sử dụng kết hợp nhiều bộ tăng tốc, bao gồm AWS Trainium. Đội ngũ phát triển sử dụng thang quy luật tỷ lệ (scaling ladder) để ngoại suy chính xác hiệu năng và loại bỏ hiện tượng đột biến tổn thất (loss spikes).
- Vận hành tác vụ agent: Ergo tiếp nhận yêu cầu, tự tìm hiểu vấn đề, thực thi từng bước, đối chiếu kiểm tra công việc và tự động dừng khi tác vụ hoàn thành mà không cần con người can thiệp giữa chừng.
- Tối ưu hóa suy luận: Khi chạy trên AWS Trainium3 thông qua Amazon Bedrock, mô hình đạt tốc độ hơn 400 token đầu ra mỗi giây theo nguồn. Chế độ Turbo mode kết hợp Trainium3 với chip Trainium3SR (dựa trên SRAM chuyên biệt cho pha sinh token) cho phép nâng tốc độ xử lý lên 2.200 token đầu ra mỗi giây theo nguồn.

## Trade-off và hạn chế

- Trách nhiệm bảo mật khi tự host: Dù cung cấp trọng số mở, người dùng tự triển khai trên phần cứng riêng phải tự chịu hoàn toàn trách nhiệm đánh giá an toàn, kiểm soát môi trường thực thi và bảo vệ dữ liệu runtime mà không có sẵn các lớp bảo vệ tự động như hệ thống AWS Nitro.
- Hạ tầng lưu trữ mô hình lớn: Tổng dung lượng tham số lên tới 1,1 nghìn tỷ, đòi hỏi năng lực phần cứng lưu trữ và nạp mô hình đáng kể dù lượng tham số kích hoạt mỗi token là 55 tỷ.
- Tình trạng phát hành của chế độ Turbo: Tính năng Turbo mode (2.200 token/giây) hiện mới chỉ ở dạng xem trước giới hạn (limited preview) và mức giá cụ thể theo nguồn vẫn chưa rõ.
- Hiệu năng trên văn bản: Dù base model vượt trội về mã nguồn, điểm tổn thất (loss) của mô hình trên tập tài liệu held-out vẫn xếp sau Kimi K3 một khoảng 0,0002 NPB (nats per byte) theo nguồn.

## Điểm đáng chú ý

- Mô hình phát hành theo giấy phép Amazon Ergo Open-Weights License: Cho phép người dùng chạy, tinh chỉnh (fine-tune), sửa đổi, phân phối lại và tích hợp vào các sản phẩm thương mại miễn phí, tuân theo chính sách sử dụng chấp nhận được.
- Hiệu quả tính toán huấn luyện: Theo nguồn, mô hình base của Ergo đạt hiệu quả tính toán gấp 19,6 lần Kimi K2 Base trên tập dữ liệu mã nguồn và gấp 5,9 lần trên tập văn bản (tính theo tỷ lệ điện toán cần thiết để đạt mức tổn thất NPB cố định).
- Chi phí suy luận công bố: Dịch vụ trên Amazon Bedrock có giá 1 USD cho mỗi triệu token đầu vào và 3 USD cho mỗi triệu token đầu ra. Trên benchmark AI SWE, mô hình mất trung bình 14,3 phút và 1,41 USD cho mỗi tác vụ (theo nguồn, nhanh hơn 50% và rẻ hơn 10% so với Kimi K3.1 Pro).
- Kiểm soát an toàn agent: Mô hình được huấn luyện để dừng lại và hỏi người dùng trước khi tiến hành các thao tác nguy hiểm, có cơ chế kháng chỉ thị độc hại và cam kết không lưu trữ dữ liệu (zero data retention) trên Bedrock.
