# Bản tin 2026-12-01

6 mục được chọn tự động.

1. [Nvdriver is a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs](nvdriver-is-a-clean-room-open-source-rust-linux-ke-bb62c5.md)  
   nvdriver là driver nhân Linux mã nguồn mở viết bằng Rust thay thế trực tiếp driver độc quyền của NVIDIA nhằm gỡ bỏ nhiều giới hạn phần mềm của hãng. Bài phân tích này dựa trên thông tin công bố từ README của dự án, làm rõ thiết kế kiến trúc, tính năng mở khóa xung nhịp cũng như những hạn chế thử nghiệm phần cứng hiện hành.  
   [Nguồn gốc](https://github.com/QuixiAI/nvdriver)

2. [Initial Assessment of Anthropic's Findings on Lattice Cryptography](initial-assessment-of-anthropic-s-findings-on-latt-4debd8.md)  
   Anthropic công bố thuật toán lượng tử thời gian gần đa thức nhắm vào một số bài toán lưới có cấu trúc như Ring-LWE và Module-LWE. Dù mang ý nghĩa tiệm cận lý thuyết, thuật toán đòi hỏi tài nguyên lượng tử khổng lồ và hiện chưa đe dọa các chuẩn mật mã thực tế của NIST.  
   [Nguồn gốc](https://cirg.org/statements/1/)

3. [Roc version 0.1.0, eight years in the making](roc-version-0-1-0-eight-years-in-the-making-eba37f.md)  
   Roc chính thức phát hành phiên bản 0.1.0 sau tám năm phát triển nhằm mang phong cách lập trình hàm từ Elm tới nhiều bài toán ứng dụng đa dạng hơn. Ngôn ngữ chú trọng tốc độ phản hồi biên dịch và hiệu năng tiệm cận Rust hoặc C++ thông qua quản lý bộ nhớ tự động, tối ưu biến đổi tại chỗ và phân biệt chặt chẽ tác vụ phụ.  
   [Nguồn gốc](https://rtfeldman.com/roc-0.1.0)

4. [Uncovering Hidden TCP Throttling in the Linux Kernel](uncovering-hidden-tcp-throttling-in-the-linux-kern-dbcf1a.md)  
   Hệ thống CDN gặp tình trạng sụt giảm băng thông TCP bí ẩn trên nginx do cơ chế tính toán áp lực bộ nhớ trong cgroup của Linux kernel tự động bóp nghẹt socket. Sự cố bắt nguồn từ việc đánh giá hiệu quả giải phóng bộ nhớ trên khung 2MB dù máy chủ còn nhiều RAM trống, và nhóm kỹ sư đã tạm xử lý bằng cách chuyển tiến trình về cgroup gốc.  
   [Nguồn gốc](https://www.cdn77.com/blog/debugging-nginx-linux-contribution)

5. [Cryptanalytic result from Anthropic: paper title leaked](cryptanalytic-result-from-anthropic-paper-title-le-a03494.md)  
   Thông tin rò rỉ cho thấy Anthropic chuẩn bị công bố nghiên cứu giải mã liên quan đến thuật toán lượng tử gần đa thức cho các cấu trúc lưới. Chi tiết kỹ thuật cụ thể hiện chưa rõ do người nắm giữ tài liệu quyết định chờ bài báo chính thức được phát hành trong tuần.  
   [Nguồn gốc](https://twitter.com/justalexoki/status/2127397764250456277)

6. [nodejs/node 2026-11-30, Version 24.23.0 'Krypton' (LTS), @aduh95](nodejs-node-2026-11-30-version-24-23-0-krypton-lts-ad324d.md)  
   Node.js phát hành phiên bản 24.23.0 Krypton LTS mang đến hàng loạt cải tiến hiệu năng cho HTTP, Buffer, Crypto và hoàn thiện nhiều API tiến trình. Bản cập nhật cũng chính thức nâng hạng hỗ trợ Alpine Linux lên Tier 2 cùng nhiều tối ưu hóa cho test runner và hệ thống nạp module.  
   [Nguồn gốc](https://github.com/nodejs/node/releases/tag/v24.23.0)
