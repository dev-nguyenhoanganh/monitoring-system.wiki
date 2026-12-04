# Offline Sync idempotent (FR-08)

> Phía server (mock) đã làm xong và có test. Phía client (app mobile UniApp, sync queue SQLite) **chưa làm**. Trang này giải thích luật mà client sẽ phải theo.

## Bài toán

Operator thao tác Job trên điện thoại ở xưởng, nơi Wi-Fi chập chờn. App lưu thao tác vào hàng đợi cục bộ (`sync_queue`) rồi gửi lên server khi có mạng. Ba rủi ro:

1. **Gửi trùng**: request đã tới server nhưng response bị mất → client tưởng thất bại và gửi lại.
2. **Sai thứ tự**: START và PAUSE của cùng Job tới server theo thứ tự ngược.
3. **Xung đột**: trong lúc offline, người khác đã đổi trạng thái Job.

## Hai khoá giải quyết

| Khoá | Ai sinh | Giải quyết |
|---|---|---|
| `eventId` (UUID) | Thiết bị, lúc thao tác | **Idempotency**: server đã xử lý `eventId` này thì trả lại kết quả cũ, không áp lần hai |
| `sequence` | Thiết bị, tăng dần theo stream `(deviceId, jobId)`, bắt đầu từ 1 | **Thứ tự**: server áp event đúng thứ tự trong stream |

> **Idempotent**: gọi một lần hay nhiều lần cho cùng kết quả. `GET`, `PUT` vốn idempotent; `POST /jobs/:id/start` thì không, nên cần `eventId` để biến nó thành idempotent.

## Luật xử lý batch trên server

`POST /sync/events` nhận nhiều event. Kết quả trả **theo đúng vị trí** event trong request, mỗi event một trong ba trạng thái:

| Tình huống | Kết quả | Client làm gì |
|---|---|---|
| Event mới, đúng thứ tự, hợp lệ | `SYNCED` | Xoá khỏi hàng đợi |
| `eventId` đã xử lý, cùng Job và thao tác | `SYNCED`, `duplicate: true` | Xoá khỏi hàng đợi (retry an toàn) |
| `eventId` đã dùng cho Job/thao tác khác | `CONFLICT` | Báo người dùng, không bỏ qua im lặng |
| `sequence` đã dùng nhưng `eventId` mới | `CONFLICT` | Client sinh trùng sequence, cần người xem |
| Thiếu sequence (nhảy từ 3 lên 5) | `FAILED`, `retryable: true` | Gửi lại đủ event còn thiếu |
| Event trước trong cùng stream FAILED | `FAILED`, `retryable: true` | Retry theo thứ tự |
| Vi phạm nghiệp vụ (START một Job đã COMPLETED) | `CONFLICT` + `serverJobStatus` | Hiển thị trạng thái thật, để người dùng quyết định |
| Sai dữ liệu / sai quyền | `FAILED`, `retryable: false` | Không retry, báo lỗi |

Điểm mấu chốt: **event FAILED chặn mọi event sau nó trong cùng stream**. Server không được xử lý vượt thứ tự, vì PAUSE áp trước START sẽ sai.

Batch có thể **thành công một phần**: 3 event SYNCED, 1 CONFLICT, 2 FAILED trong cùng response là bình thường.

## Online và offline dùng chung `sequence`

Operator có thể bấm Start lúc có mạng (REST) rồi Pause lúc mất mạng (sync). Nếu thao tác online không đẩy bộ đếm lên, event offline tiếp theo sẽ bị coi là "thiếu sequence". Vì vậy client vừa online vừa offline nên gửi `sequence` trong body và header `X-Device-Id` khi gọi `POST /jobs/:id/<action>`; server gọi `advanceSyncStream` để cập nhật bộ đếm.

## Liên hệ với web

Web không có hàng đợi offline. Mỗi lần bấm nút là một ý định mới nên sinh `eventId` mới; retry là người dùng bấm lại. Idempotency theo `eventId` quan trọng nhất cho luồng mobile, nơi retry tự động là chuyện thường xuyên.

Nguồn: [`packages/contracts/src/sync.ts`](https://github.com/dev-nguyenhoanganh/monitoring-system/blob/main/packages/contracts/src/sync.ts), `mock-server/src/domain/sync-service.ts`, SRS FR-08.
