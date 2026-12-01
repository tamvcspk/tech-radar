# Roc version 0.1.0, eight years in the making

!!! info "Nguồn"
    Nguồn gốc: <https://rtfeldman.com/roc-0.1.0>

    Chất lượng phân tích: fulltext

Roc chính thức phát hành phiên bản 0.1.0 sau tám năm phát triển nhằm mang phong cách lập trình hàm từ Elm tới nhiều bài toán ứng dụng đa dạng hơn.
Ngôn ngữ chú trọng tốc độ phản hồi biên dịch và hiệu năng tiệm cận Rust hoặc C++ thông qua quản lý bộ nhớ tự động, tối ưu biến đổi tại chỗ và phân biệt chặt chẽ tác vụ phụ.

## Vấn đề

Roc được bắt đầu thiết kế từ năm 2018 với mục tiêu mở rộng trải nghiệm lập trình hàm lấy cảm hứng từ Elm ra nhiều lĩnh vực khác nhau, thay vì chỉ giới hạn ở giao diện người dùng như Elm thời điểm đó. Thách thức lớn của Roc là tạo ra một ngôn ngữ lập trình hàm thuần túy, an toàn bộ nhớ nhưng vẫn đạt hiệu năng vận hành ở mức cạnh tranh với các ngôn ngữ hệ thống như Rust và C++, đồng thời loại bỏ độ trễ lớn trong chu kỳ phản hồi biên dịch của lập trình viên.

## Cách hoạt động

- Tách biệt tác vụ phụ (effects) minh bạch: Hệ thống kiểu phân định rõ hàm thuần túy và hàm có tác vụ phụ. Trình biên dịch yêu cầu tên các hàm gây tác vụ phụ phải kết thúc bằng dấu `!` (ví dụ `File.exists!`) và chỉ cho phép gọi chúng từ bên trong một hàm có tác vụ phụ khác.
- Đánh giá tại thời điểm biên dịch: Trình biên dịch tự động thực thi các hàm thuần túy khi dữ liệu đầu vào không phụ thuộc thời gian chạy (runtime). Quá trình này diễn ra trước bước kiểm tra vét cạn dữ liệu (exhaustiveness checking). Chẳng hạn, biểu thức `Regex.compile` chứa cú pháp sai sẽ trả về lỗi ngay khi chạy lệnh kiểm tra kiểu `roc check`.
- Tối ưu bộ nhớ: Mọi giá trị trong Roc đều mang ngữ nghĩa bất biến (immutable), tuy nhiên bộ tối ưu hóa sẽ tự động thực hiện đột biến tại chỗ (opportunistic mutation) ngầm bên dưới nếu việc thay đổi đó không làm sai lệch ngữ nghĩa quan sát được. Ngôn ngữ cũng triển khai các closure/lambda không phân bổ bộ nhớ heap (zero-allocation lambdas).
- Kiến trúc phân tầng (Platforms): Roc tách biệt phần logic nghiệp vụ với phần nền tảng thực thi I/O bên dưới (thường được viết bằng Rust, Zig hoặc Odin). Các công cụ đi kèm gồm `roc check` để kiểm tra kiểu và đánh giá biên dịch, `roc build --opt=dev` để xuất file thực thi môi trường phát triển, và `roc test` để chạy kiểm thử.

## Trade-off và hạn chế

- Hiệu năng không thể vượt qua ngôn ngữ hệ thống: Roc chủ động đặt mục tiêu tiệm cận chứ không đánh bại hoàn toàn Rust hay C++. Việc áp dụng quản lý bộ nhớ tự động và duy trì mức độ an toàn bộ nhớ khắt khe hơn Rust đòi hỏi sự đánh đổi về chi phí tài nguyên runtime. Theo nguồn, trong 144 bài đo nén dữ liệu, thư viện `roc-deflate` có độ trễ trung vị chậm hơn `libdeflate` của C là 2.6% trên M1 MacBook Pro và 8.9% trên Ryzen 3900X.
- Hiện tượng suy giảm biên dịch ở trường hợp biên (edge cases): Trình biên dịch bản 0.1.0 xuất hiện điểm nghẽn với các literal có kích thước quá lớn. Điển hình theo nguồn, ví dụ village của Rocco ghi nhận thời gian chạy trung vị ở lượt build nguội trên M5 MacBook Pro lên tới 1 giây cho `roc check`, 3.5 giây cho `roc build --opt=dev`, và 7.5 giây cho `roc test`.
- Chưa tối ưu hoàn chỉnh cho bản dựng xuất xưởng: Ưu tiên lớn nhất của phiên bản 0.1.0 là tối thiểu hóa thời gian build lại khi lập trình (rebuild), do đó hiệu năng của các lượt build nguội (cold build) và build tối ưu hóa cao vẫn cần được tiếp tục hoàn thiện.
- Thiếu vắng hạ tầng xử lý đồng thời: Các cơ chế đồng thời (concurrency primitives) chưa có mặt trong thư viện chuẩn ở bản này mà phải chờ nghiên cứu từ sau năm 2027. Trình gỡ lỗi tích hợp sẵn (built-in debugger) cũng chưa có, hiện mới chỉ hỗ trợ xuất thông tin DWARF cho các trình gỡ lỗi bên thứ ba.

## Điểm đáng chú ý

- Nền tảng học thuật và công nghệ: Thiết kế của Roc kế thừa kết quả nghiên cứu từ các ngôn ngữ như Koka và Morphic để duy trì hiệu năng so với ngôn ngữ mệnh lệnh. Trình biên dịch gốc của Roc được xây dựng bằng Rust.
- Hệ sinh thái ứng dụng thực tế phong phú: Ngôn ngữ đã được ứng dụng trong các dự án thực tế như Joy (framework web full-stack chạy WebAssembly đã dùng 2 năm trong môi trường thương mại có trả phí, theo nguồn), engine game 3D phối hợp với Odin, ứng dụng chat phối hợp nền tảng Zig, và phần mềm viết kịch bản thương mại phối hợp nền tảng Rust.
- Kế hoạch phát hành: Phiên bản vá lỗi và cải thiện hiệu năng 0.1.1 dự kiến ra mắt vào khoảng tháng 12 năm 2026 (theo nguồn) chứ không mất thêm 8 năm như bản đầu tiên. Người dùng có thể kiểm tra các tính năng mới qua bản dựng nightly phát hành hằng ngày.
