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

## Phía app mobile: outbox (`apps/mobile/src/offline`)

App mobile làm offline-first theo pattern **transactional outbox**: mọi thao tác Job, kể cả khi đang online, đều đi qua một đường duy nhất.

```text
Bấm thao tác ─► validate local (state machine dùng chung, 1 máy chỉ 1 Job RUNNING)
             ─► 1 transaction: local_jobs + local_job_events + sync_queue (PENDING)
             ─► UI đổi ngay ─► SyncEngine.syncNow() nếu có mạng
SyncEngine ─► lấy đoạn đầu liên tục của mỗi stream (jobId) ─► SYNCING ─► POST /sync/events
           ─► SYNCED │ CONFLICT (tải Job từ server) │ FAILED (retryable → backoff 2s…60s)
```

| Điểm | Cách làm | Vì sao |
|---|---|---|
| Một đường cho online và offline | Mọi thao tác ghi outbox trước | Không thể lệch thứ tự giữa thao tác online và offline |
| Lưu trữ | App: SQLite (`plus.sqlite`, 5 bảng theo SRS). H5: một document JSON trong storage. Cùng interface `LocalStore`, chung một bộ test | H5 không có SQLite |
| Cấp `sequence` | `max(bộ đếm, sequence lớn nhất trong outbox) + 1`, `enqueue` chạy tuần tự | Bấm hai lần liên tiếp không ra hai event cùng `sequence` |
| Thứ tự trong stream | Chỉ gửi đoạn đầu liên tục chưa xong của mỗi Job; event đầu đang chờ backoff thì cả stream chờ | Server từ chối event thiếu `sequence` |
| Lỗi tạm thời | Mất mạng, 5xx, 408, 429 → `FAILED` retryable, backoff có jitter; có mạng lại thì gửi ngay | Gửi lại an toàn nhờ idempotency theo `eventId` |
| Lỗi dữ liệu / quyền | `FAILED` không retry, chặn các event sau của Job cho tới khi người dùng bấm "Thử lại lỗi" | Gửi lại tự động chỉ lặp lại cùng lỗi |
| Tắt app giữa chừng | Mở lại: `SYNCING` → `PENDING` rồi gửi lại | Server trả `duplicate` nếu đã xử lý, không tạo thao tác trùng |
| PDA dùng chung theo ca | Chỉ gửi event của Operator đang đăng nhập | Không gửi thao tác của người A bằng token của người B |
| Dọn outbox | Giữ 100 event `SYNCED` mới nhất | Outbox không phình mãi |

Màn **Đồng bộ** trên app cho Operator thấy số event chờ gửi, lỗi, xung đột và lý do. Thao tác trên bản demo: [Guide 04 – App mobile](Guide-04-App-mobile-Operator#làm-việc-khi-mất-mạng-offline-first).

## Liên hệ với web

Web không có hàng đợi offline. Mỗi lần bấm nút là một ý định mới nên sinh `eventId` mới; retry là người dùng bấm lại. Idempotency theo `eventId` quan trọng nhất cho luồng mobile, nơi retry tự động là chuyện thường xuyên.

Nguồn: [`packages/contracts/src/sync.ts`](https://github.com/dev-nguyenhoanganh/monitoring-system/blob/main/packages/contracts/src/sync.ts), `mock-server/src/domain/sync-service.ts`, [`apps/mobile/src/offline`](https://github.com/dev-nguyenhoanganh/monitoring-system/tree/main/apps/mobile/src/offline), SRS FR-08.
