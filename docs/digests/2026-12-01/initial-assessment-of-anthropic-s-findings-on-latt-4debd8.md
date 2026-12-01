# Initial Assessment of Anthropic's Findings on Lattice Cryptography

!!! info "Nguồn"
    Nguồn gốc: <https://cirg.org/statements/1/>

    Chất lượng phân tích: fulltext

Anthropic công bố thuật toán lượng tử thời gian gần đa thức nhắm vào một số bài toán lưới có cấu trúc như Ring-LWE và Module-LWE.
Dù mang ý nghĩa tiệm cận lý thuyết, thuật toán đòi hỏi tài nguyên lượng tử khổng lồ và hiện chưa đe dọa các chuẩn mật mã thực tế của NIST.

## Vấn đề
Nghiên cứu tập trung đánh giá kết quả toán học mới từ Anthropic đối với mật mã mạng tinh thể (lattice cryptography) – nền tảng cốt lõi của mật mã hậu lượng tử (PQC) nhằm chống lại các cuộc tấn công từ máy tính lượng tử trong tương lai. Trọng tâm xem xét là liệu các chuẩn PQC của NIST hiện nay gồm ML-KEM và ML-DSA, vốn dựa trên họ lưới có cấu trúc (module lattices), có bị đe dọa thực tế bởi các thuật toán tấn công lượng tử mới hay không.

## Cách hoạt động
Anthropic công bố một thuật toán lượng tử chạy trong thời gian gần đa thức (quasi-polynomial-time) để giải quyết một số bài toán module-lattice, bao gồm một số biến thể của Ring-LWE và Module-LWE. Theo nguồn, khi bỏ qua các thừa số đa thức của độ dài đầu vào, thời gian chạy tiệm cận của thuật toán là n^{poly(k) log(n)} đối với lưới module hạng k trên vành cyclotomic bậc lũy thừa của 2 có bậc n; đối với hạng k cố định, con số này là n^{O(log n)}. Kỹ thuật này khai thác trực tiếp dạng cấu trúc đại số được ứng dụng trong các chuẩn mã hóa có cấu trúc. Ngược lại, Anthropic không tìm thấy cải tiến nào đối với các đòn tấn công cổ điển (phi lượng tử) trên các hệ thống lưới chính thống, cũng như không có tiến triển trong tấn công lượng tử đối với lưới không cấu trúc.

## Trade-off và hạn chế
- Chi phí tính toán phi thực tế: Khi áp dụng vào các chuẩn ML-KEM và ML-DSA, thuật toán của Anthropic đòi hỏi lượng tính toán lượng tử ở quy mô cực lớn ("galactic"). Theo nguồn, ngay cả mức 2^1000 phép toán lượng tử vẫn thấp hơn nhiều so với chi phí cần thiết để phá vỡ các bộ tham số nhỏ nhất (ML-KEM-512 và ML-DSA-44), ngay cả dưới những giả định thuận lợi nhất cho kẻ tấn công.
- Lệch pha cơ chế mở rộng: Tốc độ cải thiện tiệm cận chỉ xảy ra khi bậc n của từng thành phần cấu trúc tăng lên. Trong khi đó, ML-KEM và ML-DSA lại nâng cao mức an toàn bằng cách tăng số lượng thành phần (hạng k) và giữ cố định n = 256.
- Đánh đổi an toàn và hiệu năng: Lưới không cấu trúc kém hiệu quả hơn nhưng ít có kẽ hở tấn công hơn, trong khi lưới có cấu trúc tối ưu về hiệu năng nhưng cấu trúc đại số của chúng lại là mục tiêu bị khai thác về mặt lý thuyết.

## Điểm đáng chú ý
- Củng cố lý thuyết cho lưới không cấu trúc: Các kết luận trong báo cáo củng cố nền tảng lý thuyết và là bằng chứng có ý nghĩa cho độ an toàn hậu lượng tử của các hệ thống dựa trên lưới không cấu trúc.
- Độc lập với các nghiên cứu khác: Kết quả của Anthropic tách biệt với các tấn công cổ điển thời gian gần dưới hàm mũ gần đây trên lưới có cấu trúc sử dụng phản biện Giả thuyết Thời gian Hàm mũ (ETH) từ OpenAI.
- Khuyến nghị triển khai: Các chuyên gia khuyến nghị không nên trì hoãn quá trình chuyển dịch sang PQC; nên chọn mức an toàn cao nhất mà ứng dụng hỗ trợ, kết hợp các cơ chế lai ghép (hybrid), và thiết kế hệ thống có tính linh hoạt mật mã (cryptographic agility) để sẵn sàng thay thế thuật toán khi cần.
