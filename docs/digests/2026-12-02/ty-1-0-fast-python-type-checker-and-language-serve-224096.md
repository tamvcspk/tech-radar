# Ty 1.0: Fast Python type checker and language server

!!! info "Nguồn"
    Nguồn gốc: <https://astral.sh/blog/ty-1.0>

    Chất lượng phân tích: fulltext

Astral phát hành ty 1.0, công cụ kiểm tra kiểu dữ liệu và language server cho Python viết bằng Rust với kiến trúc cập nhật tăng dần.
Công cụ tập trung vào hiệu năng thực thi cao, giảm mức tiêu thụ bộ nhớ và áp dụng hệ thống kiểu tập hợp kết hợp kiểu dần dần.

## Vấn đề

Các công cụ kiểm tra kiểu dữ liệu truyền thống trong hệ sinh thái Python thường gặp hạn chế về hiệu năng xử lý và tiêu tốn nhiều bộ nhớ khi làm việc với các dự án lớn. Khả năng phản hồi tức thời trong trình soạn thảo đôi khi chưa đủ nhanh để duy trì trải nghiệm liền mạch. Bên cạnh đó, việc giải quyết các trường hợp suy luận kiểu phức tạp như generic, hàm không khai báo kiểu trả về hoặc các biểu thức kết hợp nhiều điều kiện kiểm tra thường dẫn đến cảnh báo sai hoặc bỏ sót lỗi thời gian chạy. Việc kiểm tra kiểu cho các tệp script đơn lẻ có yêu cầu phiên bản hoặc phụ thuộc xung đột cũng gặp nhiều khó khăn.

## Cách hoạt động

ty được viết bằng ngôn ngữ Rust và thiết kế xoay quanh kiến trúc tăng dần (incrementality), giúp xử lý nhanh các bản cập nhật trực tiếp trong trình soạn thảo và các tiến trình chạy nền. Nền tảng phân tích kiểu của ty kết hợp giữa kiểu dần dần (gradual typing) và kiểu tập hợp (set-theoretic typing), bổ sung bộ giải generic và cơ chế suy luận hai chiều (bidirectional inference). Công cụ cung cấp tính năng tùy chọn (opt-in) để suy luận kiểu trả về cho các hàm thiếu chú thích kiểu.

Nhờ tích hợp với uv, ty hỗ trợ đọc thông số nội tuyến theo PEP 723 của các script độc lập, tự động thiết lập môi trường cách ly cho từng tệp để kiểm tra mà không gây xung đột phụ thuộc. Hệ thống chẩn đoán của ty có khả năng liên kết cảnh báo với nguyên nhân gốc qua nhiều tệp, hỗ trợ tự động sửa lỗi bằng lệnh `ty check --fix`, sinh chú thích bỏ qua cảnh báo bằng `--add-ignore`, hoặc ghi nhận lỗi hiện tại vào tệp cơ sở thông qua `--update-baseline` để hỗ trợ quy trình CI.

## Trade-off và hạn chế

Để mã nguồn Python phổ biến ít phải dùng ép kiểu hoặc khai báo thủ công, ty mặc định nới lỏng một số quy tắc thu hẹp kiểu sau các câu lệnh kiểm tra (như `isinstance`), dẫn đến việc phải đánh đổi tính đúng đắn chặt chẽ (soundness) lấy tính tiện dụng; người dùng cần kích hoạt tùy chọn riêng nếu muốn thu hẹp kiểu generic nghiêm ngặt. Tính năng tự suy luận kiểu trả về cho hàm không chú thích cũng không được bật mặc định mà phụ thuộc vào cấu hình của người dùng. 

Tính năng tích hợp với uv để quản lý script hiện chỉ dừng ở giai đoạn xem trước (preview). Mặc dù tỷ lệ lỗi kiểm tra theo bộ thử nghiệm tuân thủ kiểu của Python đã giảm, ty vẫn tồn tại 14 cảnh báo sai và 13 lỗi bị bỏ sót (theo nguồn, bộ kiểm thử này cũng không đại diện hoàn hảo cho môi trường thực tế). Về hiệu năng, theo nguồn, ty không phải là công cụ dẫn đầu tuyệt đối ở mọi trường hợp, khi vẫn đứng sau đối thủ trên 2/18 dự án trong benchmark kiểm tra kiểu và 3/17 dự án trong benchmark trình soạn thảo.

## Điểm đáng chú ý

Theo nguồn, việc chuyển đổi sang ty tại OpenAI cho nhiều triệu dòng mã đã giúp tăng tốc độ trung vị lên 24 lần và giảm 73% lượng bộ nhớ đỉnh sử dụng. Kết quả đánh giá hiệu năng của Astral chỉ ra ty nhanh hơn Pyrefly 1,46 lần và nhanh hơn Zuban 3,56 lần theo trung bình nhân khi kiểm tra kiểu, đồng thời nhanh hơn lần lượt 7,73 lần và 3,22 lần khi làm nhiệm vụ language server.

Theo nguồn từ đợt kiểm tra tháng 11 trên 25.000 gói PyPI được tải nhiều nhất, ty chiếm 11,6% số kho lưu trữ có dùng type checker (đứng thứ ba sau mypy và Pyright), và đạt 22,6% trong nhóm dự án được tạo mới trong năm gần nhất. Công cụ cũng đã được đưa vào sử dụng tại các dự án như FastAPI và tox, với định hướng trong tương lai sẽ mở rộng sang phân tích mã thừa, linting nhận biết kiểu và chọn lọc ca kiểm thử theo kiểu dữ liệu.
