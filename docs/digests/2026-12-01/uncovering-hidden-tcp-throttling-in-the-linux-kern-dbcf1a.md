# Uncovering Hidden TCP Throttling in the Linux Kernel

!!! info "Nguồn"
    Nguồn gốc: <https://www.cdn77.com/blog/debugging-nginx-linux-contribution>

    Chất lượng phân tích: fulltext

Hệ thống CDN gặp tình trạng sụt giảm băng thông TCP bí ẩn trên nginx do cơ chế tính toán áp lực bộ nhớ trong cgroup của Linux kernel tự động bóp nghẹt socket.
Sự cố bắt nguồn từ việc đánh giá hiệu quả giải phóng bộ nhớ trên khung 2MB dù máy chủ còn nhiều RAM trống, và nhóm kỹ sư đã tạm xử lý bằng cách chuyển tiến trình về cgroup gốc.

## Vấn đề

Khách hàng phản ánh tốc độ tải từ máy chủ biên (edge server) bị sụt giảm nghiêm trọng nhưng không hề xuất hiện mã lỗi và lưu lượng mạng chỉ giảm cục bộ. Hiện tượng này diễn ra ngẫu nhiên, tự biến mất và khó tái hiện; theo nguồn, có trường hợp tốc độ sụt giảm ngay trước 3 giờ sáng, giữ mức thấp trong 5 giờ và tự trở lại bình thường lúc 8 giờ sáng.

Đội ngũ kỹ thuật đã loại trừ các khả năng như nhà mạng (ISP), mạng trung chuyển, cấu hình sysctl TCP (`tcp_rmem`, `tcp_wmem`, `tcp_mem`), proxy buffering của nginx, thắt nút cổ chai ổ đĩa, cạn kiệt CPU hoặc RAM. Đáng chú ý, hiện tượng này chỉ xảy ra khi gặp HTTP cache miss trên các tiến trình nginx chạy trên hệ thống CDN; trong khi đó, lệnh curl chạy trực tiếp trên máy chủ cùng thời điểm vẫn đạt tốc độ bình thường và việc khởi động lại máy chủ chỉ tạm thời giải quyết được một thời gian.

Sau khi kiểm tra các lệnh gọi hệ thống (read, epoll) và xác nhận phía userspace không gây ra độ trễ hay đọc thiếu dữ liệu, nhóm điều tra chuyển hướng vào nhân Linux (kernel).

## Cách hoạt động

Sử dụng bpftrace gắn kprobe vào hàm `tcp_rcv_established`, nhóm phát hiện trường `rcv_ssthresh` trong `struct tcp_sock` bị co lại rất nhỏ: theo nguồn, giá trị này bằng đúng 4 lần kích thước segment tối đa được quảng bá (advertised MSS). Giá trị này bị giảm bởi hàm `tcp_adjust_rcv_ssthresh()` khi hàm `tcp_grow_window()` ghi nhận `tcp_under_memory_pressure()` trả về giá trị true.

Mặc dù các bộ đếm SNMP hiển thị áp lực bộ nhớ TCP toàn cục bằng 0, hàm kiểm tra của TCP vẫn trả về true vì nó kiểm tra thêm áp lực bộ nhớ từ cgroup của socket (`memcg`). Do nginx được chạy dưới dạng dịch vụ systemd, nó tự động nằm trong một cgroup riêng có kích hoạt bộ điều khiển bộ nhớ (memory controller).

Áp lực này được kích hoạt thông qua hàm `vmpressure()`. Khi tiến trình thu hồi bộ nhớ (reclaim) quét qua một lượng trang nhất định (theo nguồn là khung cố định khoảng 2MB, tương ứng 512 trang), nếu tỷ lệ thu hồi thành công đạt dưới khoảng 40% lượng trang đã duyệt, kernel sẽ coi đó là tình trạng áp lực bộ nhớ. Khi mức áp lực vượt qua `VMPRESSURE_LOW`, cờ `socket_pressure` của cgroup bị gán giá trị thời gian `jiffies + HZ`, khiến mọi socket thuộc cgroup đó bị bóp nghẹt (throttle) bộ đệm trong ít nhất 1 giây. Cơ chế này không hề tính đến tổng dung lượng RAM còn trống của toàn hệ thống, khiến máy chủ dù còn hàng trăm gigabyte RAM trống (theo nguồn) vẫn bị bóp băng thông liên tục nếu việc duyệt cache không giải phóng đủ trang.

## Trade-off và hạn chế

Giải pháp xử lý tức thời được áp dụng là chuyển toàn bộ tiến trình nginx sang cgroup gốc (root cgroup), bởi vì theo mã nguồn kernel, hàm `vmpressure()` sẽ lập tức bỏ qua nếu cgroup đang xét là root cgroup. Nhờ vậy, hiện tượng bóp socket bị triệt tiêu hoàn toàn mà không xảy ra tình trạng tiến trình bị hủy do thiếu bộ nhớ (OOM kill).

Tuy nhiên, giải pháp này mang tính đánh đổi: việc đưa tiến trình ra root cgroup làm mất đi khả năng cô lập tài nguyên, giám sát và giới hạn dịch vụ riêng biệt vốn là mục đích thiết kế của cgroup trong systemd. 

Về mặt hạn chế của kernel, việc cố định cửa sổ đánh giá ở mức 2MB (có sẵn ghi chú TODO trong mã nguồn yêu cầu điều chỉnh theo quy mô máy chủ nhưng chưa triển khai) khiến các hệ thống có dung lượng bộ nhớ lớn và lưu lượng truy cập cache dày đặc rất dễ bị kích hoạt cờ áp lực sai lệch. Đối với giải pháp dài hạn căn cơ hơn từ phía mã nguồn kernel, thông tin chi tiết hiện vẫn chưa rõ do bài viết chỉ mới đề cập sẽ công bố sau.

## Điểm đáng chú ý

- Cơ chế bóp nghẹt TCP này hoạt động ngầm định ngay khi cgroup memory controller được nạp, kể cả khi quản trị viên hoàn toàn không thiết lập bất kỳ giới hạn bộ nhớ nào (như `memory.high` hay `memory.max`).
- Cờ áp lực bộ nhớ được áp dụng ở phạm vi toàn bộ cgroup chứ không riêng từng socket, do đó một kết nối gặp thiếu hụt thu hồi trang có thể kéo tụt băng thông của mọi kết nối khác thuộc cùng cgroup.
- Trước thời điểm phát hiện, kernel hoàn toàn không cung cấp bất kỳ bộ đếm hay công cụ quan sát nào cho hiện tượng bóp nghẹt TCP do cgroup này. Nhóm tác giả đã đóng góp bản vá ngược lại cho Linux kernel và theo nguồn, kể từ phiên bản Linux 6.19, chỉ số `sock_throttled` đã được bổ sung vào tệp `memory.events` để hỗ trợ giám sát.
