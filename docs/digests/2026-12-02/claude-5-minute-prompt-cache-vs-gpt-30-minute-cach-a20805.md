# Claude 5-minute prompt cache vs GPT 30-minute cache: the cost of pauses

!!! info "Nguồn"
    Nguồn gốc: <https://www.requesty.ai/blog/claude-5-minute-prompt-cache>

    Chất lượng phân tích: fulltext

Khoảng thời gian sống bộ nhớ đệm 5 phút của Claude khiến 23,1% chi phí lập trình bị lãng phí vào việc ghi lại cache khi nhà phát triển tạm dừng, cao hơn nhiều mức 9,3% của GPT có TTL 30 phút.
Các khoảng nghỉ ngắn từ 5 đến 30 phút là nguyên nhân chính dẫn đến sự chênh lệch chi phí này, dù cả hai dịch vụ đều áp dụng cùng mức đơn giá nhân cho thao tác đọc và ghi cache.

## Vấn đề

Trong các phiên làm việc của tác vụ lập trình (coding agent), độ dài ngữ cảnh tăng dần sau mỗi lượt do tích lũy mã nguồn, công cụ và diff. Cả Claude (Opus 5.5, Sonnet 5.5) và GPT (GPT-6.1 Sol) đều áp dụng chung công thức tính giá cache: đọc ở mức 0,05x giá input và ghi mặc định ở mức 1,25x giá input. Tuy nhiên, sự khác biệt nằm ở thời gian tồn tại (TTL) mặc định của cache: Claude đặt mặc định là 5 phút, trong khi GPT đặt tối thiểu 30 phút.

Theo nguồn phân tích từ 30 ngày lưu lượng coding agent (từ ngày 24/10 đến 22/11/2026) trên các công cụ như Claude Code, OpenCode, Codex, Pi và Kilo, có tới 23,1% tổng hóa đơn Claude phát sinh do phải ghi lại cache bị hết hạn khi lập trình viên rời màn hình, trong khi con số này ở GPT chỉ là 9,3%. 

Quan niệm phổ biến cho rằng chi phí mất cache chủ yếu đến từ việc tắt máy qua đêm là không chính xác. Thực tế, các khoảng nghỉ từ 5 đến 30 phút chiếm tới 15,2% hóa đơn của Claude (so với 0,8% ở GPT). Cụ thể, một lần dừng 8 phút trong phiên Opus 5.5 với prompt 210.000 token biến một lượt đọc giá 0,04 USD thành lượt ghi giá 1,05 USD theo nguồn niêm yết của Anthropic, và tình trạng này xảy ra ở 81% các khoảng dừng Opus 5.5 trong khung thời gian đo lường.

## Cách hoạt động

Khi agent tự động vận hành liên tục (chạy kiểm thử, sửa file), các yêu cầu gửi đến cách nhau vài giây. Mỗi thao tác đọc cache thành công sẽ làm mới lại bộ đếm thời gian (TTL) trên cả hai hệ thống, giữ cho ngữ cảnh luôn ấm ở mức phí 0,05x.

Sự cố phát sinh khi agent dừng lại để đợi con người kiểm tra mã hoặc nghỉ giải lao:
- **Anthropic API và Vertex:** Tỷ lệ đọc cache đầy đủ (trên 90%) giữ ở mức 98,4% trong khoảng 4:45 đến 5:00, nhưng tụt dốc xuống còn 6,5% ở mốc 5:15 đến 5:30 (Vertex giảm từ 92,2% xuống 5,0%). Đáng lưu ý, Anthropic và Vertex kích hoạt đồng hồ đếm ngược ngay khi yêu cầu bắt đầu xử lý. Do đó, các lượt suy luận kéo dài sẽ trừ trực tiếp vào khung 5 phút, và những lượt xử lý vượt quá 5 phút sẽ tự làm hết hạn cache của chính mình (chiếm 0,19% chi phí input theo nguồn).
- **AWS Bedrock:** Cùng áp dụng TTL 5 phút nhưng tính giờ từ lúc kết thúc phản hồi trước đến khi bắt đầu yêu cầu tiếp theo, hit rate giảm từ 91,3% (ở mốc 4:45 - 5:00) xuống 2,5% (ở mốc 5:00 - 5:15).
- **GPT trên Azure:** Giữ tỷ lệ hit rate 95,8% kéo dài đến khoảng 27 đến 29 phút, đạt 52,5% ở phút 29 đến 31, và rơi xuống 1,9% ở phút 31 đến 33, khớp với mốc sàn 30 phút được ghi nhận.

Theo nguồn, tần suất tạm dừng trên 5 phút của lập trình viên là tương đương nhau giữa hai họ mô hình (ví dụ: phiên 1-4 giờ đều có trung bình 3,3 lần dừng). Do đó, khoảng cách hóa đơn hoàn toàn do cơ chế bộ đếm thời gian quy định.

## Trade-off và hạn chế

Nguồn đã thử nghiệm các phương án xử lý trên Claude nhưng đều đi kèm các đánh đổi kỹ thuật:

- **Tùy chọn cache 1 giờ (phí ghi 2,0x):**
  - Nếu bật mặc định từ lượt đầu tiên, chi phí ghi bị đội thêm 0,75x trên mỗi token, khiến 87% đến 89% số phiên phải trả nhiều tiền hơn, đẩy hóa đơn chung tăng từ 1% đến 10% tùy mô hình.
  - Nếu chuyển đổi giữa chừng từ cache 5 phút ấm sang cache 1 giờ trên Anthropic API và Vertex, hệ thống không tận dụng được cache sẵn có mà đọc 0 token và ghi lại toàn bộ prompt ở mức phí 2,0x (theo thử nghiệm thực tế của nguồn, Bedrock là ngoại lệ chưa công bố khi vẫn đọc được tiền tố 5 phút).
  - Giải pháp khả thi với tùy chọn 1 giờ là chuyển đổi nguội (cold switch) ngay sau lần hết hạn đầu tiên ở lượt thứ 10 trở đi (tiết kiệm ròng khoảng 5% đến 7%), hoặc cố định system prompt/tool ở 1 giờ và message ở 5 phút từ đầu (nhưng thẻ 1 giờ buộc phải đặt trước 5 phút để tránh lỗi HTTP 400).

- **Phương pháp Adaptive keep-alive ping (`max_tokens: 0`):**
  - Gửi lại chính xác body yêu cầu trước đó với `max_tokens: 0` sau 4,5 phút nhàn rỗi giúp tiết kiệm ròng 8% đến 9% (tổng giảm 12% đến 14%).
  - Hạn chế: Cơ chế này bị từ chối nếu request sử dụng `thinking.type: "enabled"`, structured outputs (`output_config.format`), forced `tool_choice`, hoặc Message Batches. Ngoài ra, việc thay đổi cấu hình thinking sẽ làm đổi cache key, buộc phải dùng phương án khác.
  - Hệ thống điều phối phải lưu toàn bộ body của request gần nhất trong bộ nhớ tối đa khoảng 30 phút.
  - Lãng phí ping cuối phiên: Khi người dùng rời hẳn không quay lại, các ping duy trì sẽ vô nghĩa. Theo nguồn tính toán, có 43% đến 52% số phiên dài tốn chi phí ping nhiều hơn số tiền tiết kiệm được của riêng phiên đó, dù trên toàn bộ hệ thống vẫn ghi nhận mức tiết kiệm ròng.

## Điểm đáng chú ý

- **Chênh lệch 34 lần chi phí cho cùng bảng giá:** Cả Claude Sonnet 5.5 và GPT-6.1 Sol đều có giá niêm yết 2 USD/triệu token input và 10 USD/triệu token output, cùng phí ghi 1,25x và đọc 0,05x. Tuy nhiên, khi xảy ra khoảng nghỉ 5 đến 30 phút, tỷ lệ miss cache của Sonnet 5.5 là 81,2% trong khi GPT-6.1 Sol chỉ là 2,3%. Điều này khiến chi phí kỳ vọng cho mỗi lần tạm dừng của Sonnet 5.5 là 0,28 USD, so với 0,008 USD của GPT-6.1 Sol (chênh lệch tới 34 lần theo nguồn).
- **Quy mô thiệt hại nhân sự:** Với giả định một lập trình viên nghỉ 4 lần (từ 5 đến 30 phút) mỗi ngày, chi phí phát sinh hàng tháng trên mỗi người dùng là khoảng 23 USD đối với Sonnet 5.5 (so với 0,66 USD trên GPT-6.1 Sol). Nếu dùng Opus 5.5, chi phí phát sinh là khoảng 69 USD/tháng cho mỗi nhân sự, tương đương khoảng 1.380 USD/tháng cho một nhóm 20 kỹ sư theo tính toán của nguồn.
- **Tối ưu hóa theo chiều sâu hội thoại:** Xác suất người dùng gửi tiếp yêu cầu tăng dần theo số lượt tương tác (từ 2,7% ở các lượt 1-5 lên 10,7% ở lượt 6-10, 19,5% ở lượt 21-40 và 30,8% sau lượt 100). Do đó, chiến lược ping hiệu quả nhất là không ping ở các lượt đầu ngắn và áp dụng 2 đến 6 ping ở các lượt sâu hơn, giúp thu hẹp hơn một nửa khoảng cách chênh lệch chi phí so với GPT.
