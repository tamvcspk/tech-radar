# Unkernel: Real Linux kernel, compiled to WebAssembly

!!! info "Nguồn"
    Nguồn gốc: <https://unkernel.dev>

    Chất lượng phân tích: fulltext

Dự án Unkernel triển khai việc khởi động nhân Linux được biên dịch sang WebAssembly trên nền web.
Trang web bắt buộc người dùng phải bật JavaScript trong trình duyệt để có thể khởi chạy hệ thống.

## Vấn đề
Nguồn thông tin không nêu rõ bối cảnh hay bài toán kỹ thuật chi tiết mà dự án cần giải quyết, ngoài việc hướng tới vận hành một nhân Linux thông qua WebAssembly. Chi tiết cụ thể về vấn đề chưa rõ.

## Cách hoạt động
Theo nội dung nguồn, trang web thực hiện nạp và khởi động một nhân Linux (Linux kernel) đã được biên dịch sang WebAssembly. Quá trình này yêu cầu môi trường trình duyệt phải kích hoạt JavaScript để xử lý và chạy mã nguồn. Các cơ chế biên dịch hay tương tác phần cứng chi tiết chưa rõ.

## Trade-off và hạn chế
Hạn chế được thể hiện trực tiếp từ nguồn là sự phụ thuộc bắt buộc vào JavaScript; nếu tắt JavaScript, trang web sẽ không thể khởi động được nhân Linux. Các trade-off khác liên quan đến hiệu năng, tài nguyên hay mức độ tương thích hệ thống chưa rõ.

## Điểm đáng chú ý
Điểm đáng chú ý duy nhất được ghi nhận là khả năng đưa nhân Linux thực tế chạy trên trình duyệt thông qua WebAssembly. Các tính năng và triển khai sâu hơn chưa rõ do nguồn cung cấp rất ít thông tin.
