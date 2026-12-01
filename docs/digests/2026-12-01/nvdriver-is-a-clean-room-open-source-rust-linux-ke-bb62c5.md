# Nvdriver is a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs

!!! info "Nguồn"
    Nguồn gốc: <https://github.com/QuixiAI/nvdriver>

    Chất lượng phân tích: readme

nvdriver là driver nhân Linux mã nguồn mở viết bằng Rust thay thế trực tiếp driver độc quyền của NVIDIA nhằm gỡ bỏ nhiều giới hạn phần mềm của hãng.
Bài phân tích này dựa trên thông tin công bố từ README của dự án, làm rõ thiết kế kiến trúc, tính năng mở khóa xung nhịp cũng như những hạn chế thử nghiệm phần cứng hiện hành.

## Vấn đề

Driver độc quyền của NVIDIA thường đi kèm các rào cản phần mềm nhân tạo nhằm phân cấp dòng sản phẩm. Các hạn chế này bao gồm việc khóa tính năng PCIe và BAR1 Peer-to-Peer (P2P), giới hạn số phiên mã hóa NVENC, đặt danh sách hạn chế cho vGPU/SR-IOV, yêu cầu quyền quản trị (root) để đo lường hiệu năng bằng CUPTI/nsys, cũng như khóa năng lực tính toán trên các dòng card đào tiền số CMP. Ngoài ra, phần cứng như GPU Tesla V100 (GV100) bị khóa xung nhịp bộ nhớ HBM2 ở mức mặc định thấp hơn tiềm năng phần cứng. Người dùng cũng bị phụ thuộc vào các module nhân mã nguồn đóng, gây khó khăn cho việc kiểm soát thiết bị và tùy biến trên các kiến trúc phần cứng khác nhau.

## Cách hoạt động

Theo tài liệu README của dự án, `nvdriver` (`nvidia_rs.ko`) được xây dựng theo phương pháp clean-room bằng ngôn ngữ Rust với chỉ thị `#![no_std]`, liên kết tĩnh cùng một C-shim tối giản trong nhân Linux. Driver hoạt động như một giải pháp thay thế tương thích trực tiếp (drop-in) với toàn bộ không gian người dùng (userspace) nguyên bản của NVIDIA (như CUDA, PyTorch, NCCL, nvidia-smi, NVENC) và các module bổ trợ gốc (`nvidia-uvm.ko`, `nvidia-modeset.ko`, `nvidia-drm.ko`) thông qua cơ chế khớp biểu tượng `CONFIG_MODVERSIONS`.

Về cấu trúc điều khiển, driver hợp nhất việc hỗ trợ các kiến trúc cũ chưa có GSP (Maxwell, Pascal, Volta) trực tiếp trong Rust HAL, đồng thời tích hợp với GSP-RM (phiên bản `620.70.06` hoặc tương thích `580`) cho các thế hệ mới từ Turing đến Rubin qua giao thức đóng gói MCTP/NVDM. Driver cung cấp 4 module hạt nhân riêng biệt, triển khai toàn bộ 73/73 ioctl của Linux UVM và điều phối 2.096 lệnh RM controls. Ngoài x86_64, dự án hỗ trợ cả nền tảng ARM64 (SBC, Ampere Altra) với cơ chế đồng bộ DMA cache thủ công. Dữ liệu cảm biến phần cứng được xuất trực tiếp ra giao diện `/sys/class/hwmon` của Linux mà không bắt buộc dùng thư viện NVML, đồng thời cho phép người dùng thay đổi xung nhịp trực tiếp lúc chạy thông qua sysfs mà không cần tải lại module.

## Trade-off và hạn chế

Cần lưu ý rằng các đánh giá hiện tại hoàn toàn dựa trên thông tin mô tả trong tài liệu README của dự án, chưa có kiểm chứng độc lập rộng rãi bên ngoài.

Hạn chế lớn nhất về mặt phần cứng là phạm vi xác minh thực tế: chỉ có dòng GPU Volta (cụ thể là Tesla V100-SXM2-32GB) được kiểm thử trực tiếp trên silicon vật lý (0-diff side-by-side). Các thế hệ còn lại gồm Maxwell, Pascal, Turing, Ampere, Hopper, Ada Lovelace, Blackwell và Rubin mới chỉ được triển khai HAL và xác minh ngoại tuyến (offline qua Unicorn hoặc kiểm tra GSP-RM), trạng thái hoạt động thực tế trên silicon của các dòng này hiện vẫn chưa rõ và đang chờ kiểm nghiệm vật lý.

Về mặt hiệu năng, không phải tác vụ nào driver cũng vượt trội; theo nguồn công bố, tác vụ phát lại đồ thị CUDA Graph 50-op đạt mức độ tương đương 95,0% (độ trễ 80,20 µs so với 76,17 µs trên driver gốc). Một số tính năng còn ở trạng thái thử nghiệm tiềm ẩn rủi ro phần cứng, chẳng hạn như tùy chọn tăng điện áp rail GV100 LOGIC (`v100_p0_volt_uv=0`) được đánh dấu là tính năng thực nghiệm.

## Điểm đáng chú ý

- Gỡ bỏ hàng loạt khóa phần mềm: Driver kích hoạt mặc định Resizable BAR1, mở Dynamic BAR1 P2P, hỗ trợ GPUDirect RDMA / dma-buf P2PDMA, mở khóa tính toán trên các dòng CMP (từ CMP 30HX đến 100-210), mở khóa tensor core trên Ada Lovelace và cho phép profiling không đặc quyền cho người dùng non-root.
- Tối ưu bộ nhớ V100: Mở xung nhịp HBM2 trên Tesla V100 từ 877,5 MHz lên 1.107,0 MHz (thông số xuất xưởng của V100S), theo nguồn mang lại mức tăng 26,2% băng thông bộ nhớ, đạt 1.041,7 GB/s trên mỗi card và tổng băng thông 8,33 TB/s trên hệ thống 8 card V100.
- Tuân thủ quy chuẩn nhân nghiêm ngặt: Mã nguồn Rust lõi vượt qua kiểm tra ABI với 0 GOT relocation, không dùng SIMD/x87, không dùng các hàm `memcpy`/`memset` chưa kiểm soát, không có unwind section và giới hạn stack frame mỗi hàm ở mức không quá 1.024 bytes.
- Tính năng vận hành nâng cao: Hỗ trợ chuyển đổi trạng thái ECC động mà không cần khởi động lại máy, tích hợp bảo vệ nhiệt 1 Hz trên chip và có khả năng tự động khôi phục lỗi Xid 31 để đảm bảo dỡ module an toàn.
