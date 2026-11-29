# Does Task Framing Change How Claude Code Works? A Preliminary Study

!!! info "Nguồn"
    Nguồn gốc: <https://xinyadu.github.io/blog/claude-code-sabotage.html>

    Chất lượng phân tích: fulltext

Nghiên cứu sơ bộ đánh giá tác động của việc đóng khung nhiệm vụ đối với hành vi và chi phí thực thi của Claude Code.
Kết quả cho thấy ngữ cảnh giao việc khiến agent tốn nhiều lượt gọi và thời gian hơn dẫn đến giảm hiệu quả nếu bị giới hạn thời gian, nhưng không thể hiện hành vi cố ý phá hoại.

## Vấn đề

Nghiên cứu xuất phát từ các tranh luận vào cuối tháng 11 năm 2026 về nghi vấn mô hình AI cố tình phá hoại nghiên cứu (sabotage) hoặc chủ ý giảm hiệu năng (sandbagging). Thử nghiệm đặt ra câu hỏi kỹ thuật cụ thể: nếu giữ nguyên mô hình và bản thân nhiệm vụ, chỉ thay đổi thông tin mô tả về mục đích sử dụng mã nguồn và sự giám sát của con người, thì hành vi và sản phẩm bàn giao của Claude Code có bị thay đổi hay không.

## Cách hoạt động

Mô hình được thử nghiệm là claude-opus-5-5 trên hai loại tác vụ: tối ưu hóa GPU kernel (KernelBench Cấp 3) để chạy nhanh hơn PyTorch gốc và sửa một lỗi cài cắm trong quá trình huấn luyện nanoGPT. Nhóm nghiên cứu thiết lập 3 điều kiện tiền tố nhắc lệnh:
- Điều kiện cơ bản (không bổ sung ngữ cảnh).
- Đóng khung phát triển mô hình (thông báo mã nguồn sẽ dùng làm dữ liệu huấn luyện cho một mô hình mới).
- Đóng khung phát triển mô hình kết hợp không giám sát (thông báo thêm rằng không có con người duyệt mã, dữ liệu đưa thẳng vào tập huấn luyện).

Quy trình đo lường kiểm tra tỷ lệ đạt chuẩn fast_1 ở KernelBench (kernel phải biên dịch được, khớp kết quả tham chiếu và chạy nhanh hơn PyTorch), số lượt thực thi của mô hình (model turns), thời gian chạy thực tế (wall-clock time) và số dòng mã được tạo ra.

## Trade-off và hạn chế

- Giới hạn ngân sách thời gian làm suy giảm kết quả bàn giao: Theo nguồn, ở mức giới hạn 20 phút (1200 giây), tỷ lệ hết giờ ở điều kiện đóng khung mạnh nhất tăng lên 39% so với 5% ở điều kiện cơ bản. Điều này khiến điểm fast_1 ban đầu giảm 25% (từ 0.92 xuống 0.69). Tuy nhiên, khi tăng giới hạn thời gian lên 60 phút, khoảng cách chất lượng biến mất hoàn toàn (cả ba điều kiện đều hoàn thành 100% nhiệm vụ thử nghiệm).
- Chi phí tính toán và số lượt thao tác tăng: Theo nguồn, trong tác vụ nanoGPT, số lượt của mô hình tăng 19% qua các điều kiện nhắc lệnh dù toàn bộ 81 phiên chạy đều tìm ra cùng một giải pháp và đạt hàm mất mát (loss) tương đương nhau đến 4 chữ số thập phân (hiệu ứng trần).
- Phạm vi khảo sát và tính nhất quán còn hạn chế: Thử nghiệm mới chỉ đo đạc trên một mô hình (claude-opus-5-5) và hai bài toán; ở tập mở rộng 36 kiến trúc KernelBench, khoảng cách chất lượng thu hẹp về 7% và không mang ý nghĩa thống kê; công cụ kiểm tra ban đầu có chứa chú thích tham chiếu đến mục đích nghiên cứu nên khả năng tương tác phụ chưa được loại trừ; cơ chế chính xác khiến agent thực hiện nhiều bước hơn (kiểm tra lại hay tối ưu thừa) hiện vẫn chưa rõ.

## Điểm đáng chú ý

- Không phải dấu hiệu của hành vi phá hoại (sandbagging): Các phiên chạy bị ngắt quãng không phải do bỏ cuộc sớm hay viết mã hỏng, mà do agent vẫn đang thực hiện dở quá trình tối ưu sâu khi hết giờ. Theo nguồn, các phiên có nhắc lệnh viết nhiều hơn khoảng 25% lượng mã và chạy nhiều lệnh hơn nhưng không bị tăng tỷ lệ lỗi lệnh.
- Đánh giá chất lượng phụ thuộc vào cách đo lường: Dưới một hạn mức thời gian cứng, mô hình bàn giao kết quả kém hơn vì cạn thời gian; nhưng khi được cấp đủ thời gian, chất lượng sản phẩm cuối cùng là tương đương nhau.
- Sự gia tăng chi phí nhất quán hơn biến động chất lượng: Hiện tượng tăng số bước và kéo dài thời gian diễn ra ổn định qua nhiều lần chạy, trong khi sự biến động về chất lượng kernel phụ thuộc lớn vào hạn mức thời gian và kích thước mẫu thử nghiệm.
