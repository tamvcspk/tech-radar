# nodejs/node 2026-11-30, Version 24.23.0 'Krypton' (LTS), @aduh95

!!! info "Nguồn"
    Nguồn gốc: <https://github.com/nodejs/node/releases/tag/v24.23.0>

    Chất lượng phân tích: fulltext

Node.js phát hành phiên bản 24.23.0 Krypton LTS mang đến hàng loạt cải tiến hiệu năng cho HTTP, Buffer, Crypto và hoàn thiện nhiều API tiến trình.
Bản cập nhật cũng chính thức nâng hạng hỗ trợ Alpine Linux lên Tier 2 cùng nhiều tối ưu hóa cho test runner và hệ thống nạp module.

## Vấn đề

Trong các phiên bản trước, runtime Node.js tồn tại một số điểm nghẽn hiệu năng và lỗi xử lý biên:
- Tốn chi phí cấp phát bộ nhớ (allocation) và xử lý chuỗi trên các đường dẫn nóng (hot path), chẳng hạn việc cấp phát khóa bộ nhớ đệm cho mỗi lệnh `require()`, xử lý tên header thô trong HTTP, hoặc gọi hàm `toLowerCase` trên server.
- Khóa đồng bộ (locking/mutex) gây cản trở hiệu năng ở các tác vụ crypto như xuất khóa (key export), KEM, thiết lập xác minh và mã hóa RSA-OAEP.
- Một số lỗi vận hành nghiêm trọng: lệnh `fs.mkdir` đệ quy bị lặp vô tận khi gặp lỗi `ENOENT`, lỗi sập ứng dụng (crash) do bộ mô tả tệp số không âm (`negative zero file descriptor`), rò rỉ tham chiếu khi lồng `AbortSignal.any()`, và thiếu cơ chế xác thực chặt chẽ khi nhập dữ liệu CBOR cho histogram.

## Cách hoạt động

Bản phát hành giải quyết các vấn đề trên thông qua nhiều điều chỉnh nội bộ và API mới:
- **Xử lý chuỗi và bộ đệm**: Thêm API `Buffer.stringLength()` và phương thức kiểm tra `isLatin1`. Tích hợp hai tiện ích kiểm tra tính hợp lệ của HTTP header là `isValidHeaderName()` và `isValidHeaderValue()`. 
- **Tối ưu hóa máy chủ HTTP**: Loại bỏ việc chuyển đối tượng phản hồi sang dạng dictionary-mode, tái sử dụng các hàm gọi lại của bộ phân tích cú pháp (cache parser callbacks), và tránh gọi `toLowerCase` trên đường dẫn xử lý chính của server.
- **Tối ưu Crypto và Module**: Loại bỏ việc cấp phát mutex cho secret key và gỡ bỏ cơ chế locking khi xuất/đọc metadata của khóa; tối ưu hàm sinh số ngẫu nhiên đồng bộ. Loại bỏ việc cấp phát chuỗi cache key trong mỗi lần gọi `require()`, đồng thời giữ nguyên bộ nhớ đệm biên dịch (compile cache) khả chuyển mà không chia tách theo `uid`.
- **Đo kiểm và chẩn đoán**: Cung cấp thêm API `histogram.diff()` và `histogram.snapshot()` trong module `perf_hooks`, thắt chặt kiểm tra tính hợp lệ đối với CBOR import, và bổ sung thuộc tính `performanceNodeTiming.uvMetricsInfoBigInt`.
- **Tiến trình và Kiểm thử**: Thư viện `test_runner` chuyển từ `async_hooks` sang sử dụng `AsyncLocalStorage`; bổ sung cờ `--test-coverage-include-all`. API `process.finalization` trả về hàm hủy đăng ký (`unregister fn`).

## Trade-off và hạn chế

- **Chưa rõ số liệu hiệu năng định lượng**: Mặc dù danh sách thay đổi ghi nhận việc tối ưu hóa per-request allocation ở HTTP, tốc độ kiểm tra của `BlockList.check` hay tốc độ tạo số ngẫu nhiên, nguồn không cung cấp số liệu phần trăm tăng tốc hoặc độ trễ cụ thể.
- **Thay đổi hành vi mạng an toàn hơn nhưng chặt hơn**: Đối với module `net`, hệ thống sẽ xử lý theo cơ chế chặn mặc định (fail closed) khi không lấy được địa chỉ IP máy ngang hàng (peer address) của `BlockList`, điều này có thể từ chối các kết nối thiếu định danh IP thay vì bỏ qua.
- **Độ ổn định của hệ thống phụ thuộc**: Việc `test_runner` chuyển kiến trúc nền tảng sang `AsyncLocalStorage` có thể làm thay đổi cách thức quản lý vòng đời bất đồng bộ ở các kịch bản kiểm thử phức tạp nếu phụ thuộc sâu vào hành vi của `async_hooks` cũ.

## Điểm đáng chú ý

- **Tốt nghiệp tính năng thử nghiệm**: Các API `process.ref()` và `process.unref()` chính thức rời khỏi trạng thái thử nghiệm (graduated from experimental).
- **Hỗ trợ nền tảng**: Nền tảng Alpine Linux chính thức được nâng hạng hỗ trợ lên Tier 2 theo tài liệu cập nhật.
- **Các phụ thuộc cốt lõi được nâng cấp**: Tích hợp các phiên bản mới của npm (11.21.3), nghttp2 (1.71.0), nghttp3 (1.19.0), ngtcp2 (1.26.0), simdjson (lên phiên bản 5.1.1), zlib, acorn (8.19.0) và hỗ trợ công cụ xây dựng trên Python 3.15.
