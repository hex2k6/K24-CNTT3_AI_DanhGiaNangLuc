# Bài làm Applied AI

Họ tên:
Mã sinh viên:
Lớp:
Repository:
Công cụ AI đã dùng (ví dụ ChatGPT, Gemini, Claude, Copilot):

## 1. Nhật ký dùng AI (Mục 4.4 – tối thiểu 5 dòng, mỗi dòng đủ 4 cột)

| # | Bạn hỏi / giao việc gì cho AI | AI trả lời / sinh ra gì (tóm tắt) | Bạn giữ, sửa hay bỏ – vì sao | Bạn kiểm chứng bằng cách nào (lệnh, test, kết quả) |
|---|---|---|---|---|
| 1 | Nhờ AI lần theo API danh sách để tìm lý do ticket cũ đứng trước. | AI chỉ ra `TicketService.search` đang sort `createdAt` và `id` tăng dần. | Giữ chẩn đoán; đổi cả hai khóa sang giảm dần theo đặc tả. | Đã thêm kiểm tra `latestFirstAndStatusTransitionsMaintainResolvedAt`; chưa chạy được vì Gradle Wrapper không tải được distribution trong môi trường này. |
| 2 | Nhờ AI đối chiếu luồng đổi trạng thái với các bước chuyển được phép và `resolvedAt`. | AI chỉ ra OPEN đang cho phép CLOSED và thời điểm resolve đang được gán lúc CLOSED. | Sửa OPEN chỉ sang IN_PROGRESS; gán thời điểm khi RESOLVED, xóa khi mở lại. | Test mới có kiểm tra OPEN→CLOSED trả 409, RESOLVED có thời điểm và mở lại trả null; lệnh test bị chặn khi tải Gradle. |
| 3 | Giao AI triển khai phân công, SLA và thống kê theo Mục 4.2. | AI thêm endpoint, DTO và phép tính giờ trễ/thống kê đủ khóa. | Giữ mã sau khi đối chiếu trạng thái hợp lệ, quy tắc SLA và email chữ thường trong đề. | `TicketFeaturesTest` có kiểm tra phân công, lỗi đầu vào/trạng thái, danh sách SLA và các khóa thống kê; chưa xác nhận chạy xanh do Gradle chưa tải được. |
| 4 | Nhờ AI viết test kiểm tra mở lại ticket và phân công. | Bản nháp ban đầu kiểm tra `resolvedAt` không tồn tại trong JSON. | Sửa vì Jackson có thể trả khóa với giá trị `null`; test hiện kiểm tra giá trị null trực tiếp. | Đối chiếu `TicketResponse` và cấu hình Jackson; toàn bộ test vẫn cần chạy khi tải được Gradle. |
| 5 | Nhờ AI xem lại các trường hợp biên khi sắp xếp và tính SLA. | AI dùng `id` tăng dần để phá hòa mức trễ và `Duration.toHours()` để lấy giờ tròn. | Giữ theo yêu cầu đề; không dùng ID hay số lượng dữ liệu mẫu trong logic. | Đã rà soát code trong `TicketService` và test trên dữ liệu `data.sql`; lệnh `gradlew test` dừng trước khi build do lỗi mạng tải Gradle. |

## 2. Lỗi đã sửa (Mục 4.1)

| Lỗi | Nguyên nhân (tệp, dòng) | Cách sửa | Test chứng minh |
|---|---|---|---|
| B1 | `TicketService.java`, dòng 42: `createdAt` và `id` dùng `ascending()`. | Đổi cả hai trường sang `descending()`, giữ tie-break id giảm dần. | Test `latestFirstAndStatusTransitionsMaintainResolvedAt` kiểm tra ticket mới nhất trước; chưa chạy được do Gradle distribution không tải được. |
| B2 | `TicketService.java`, dòng 26: danh sách chuyển từ OPEN có CLOSED. | Bỏ CLOSED khỏi các trạng thái tiếp theo của OPEN; dịch vụ trả `409 INVALID_TRANSITION`. | Test `latestFirstAndStatusTransitionsMaintainResolvedAt` gửi OPEN→CLOSED và mong 409; chưa chạy được do lỗi tải Gradle. |
| B3 | `TicketService.java`, dòng 70–73: gán `resolvedAt` khi CLOSED, thiếu khi RESOLVED. | Gán lúc RESOLVED và xóa khi chuyển về IN_PROGRESS. | Cùng test kiểm tra có thời điểm khi RESOLVED và giá trị null khi mở lại; chưa chạy được do lỗi tải Gradle. |

## 3. Tính năng AI POST /api/ai/triage (Mục 4.3)

### Prompt hệ thống bạn dùng (dán nguyên văn)

### Bạn xử lý thế nào khi mô hình trả sai định dạng, bịa dữ liệu, hoặc dịch vụ lỗi

### Một lần AI (trợ lý lập trình) gợi ý sai và bạn phát hiện ra

Trong bản nháp test mở lại ticket, AI dùng `doesNotExist()` cho `resolvedAt`. Tôi nhận ra response record vẫn có trường này và Jackson có thể serialize thành `null`, nên đổi assertion sang kiểm tra giá trị null.

## 4. Tính năng Fresher (Mục 4.2)

- `POST /api/tickets/{id}/assign`: xác thực email, lưu chữ thường, chuyển OPEN sang IN_PROGRESS và trả `INVALID_STATE` nếu ticket đã kết thúc.
- `GET /api/tickets/sla-breaches`: chỉ xét OPEN/IN_PROGRESS, lấy số giờ tròn, áp dụng SLA theo priority và sắp theo giờ trễ giảm dần rồi id tăng dần.
- `GET /api/tickets/stats`: đếm tổng ticket, trạng thái và mức ưu tiên, bao gồm khóa có giá trị 0.
- Test bổ sung nằm trong `TicketFeaturesTest.java`; đã viết nhưng chưa chạy thành công vì môi trường không tải được Gradle 8.14.3.
