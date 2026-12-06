# Thuật ngữ

| Thuật ngữ | Nghĩa | Trong FactoryPulse |
|---|---|---|
| **Andon** | Hệ thống cảnh báo sự cố tại xưởng (gốc từ Toyota) | Cảnh báo máy dừng, mất tín hiệu, nhiệt độ cao; vòng đời OPEN → ACKNOWLEDGED → RESOLVED |
| **OEE** (Overall Equipment Effectiveness) | Hiệu suất thiết bị tổng thể = Availability × Performance × Quality | Thẻ KPI, OEE trend, Production Waterfall |
| **Availability** | Tỉ lệ thời gian máy thực sự chạy so với thời gian kế hoạch | Tổn thất "Dừng máy" |
| **Performance** | Tốc độ thực so với tốc độ lý tưởng | Tổn thất "Chạy chậm" |
| **Quality** | Tỉ lệ sản phẩm đạt | Tổn thất "Sản phẩm lỗi" |
| **Downtime Pareto** | Biểu đồ nguyên nhân dừng máy sắp giảm dần, kèm đường % tích luỹ | Tìm 20% nguyên nhân gây 80% thời gian dừng |
| **Telemetry** | Số liệu thiết bị gửi định kỳ (nhiệt độ, tốc độ, sản lượng) | Mỗi máy 1 bản tin/giây |
| **Contract-first** | Thiết kế API (type, schema) trước, rồi các bên cài đặt theo | `packages/contracts` |
| **Monorepo / workspace** | Nhiều package trong một repo, quản lý dependency chung | pnpm workspace |
| **Phantom dependency** | Dùng thư viện không khai báo, chỉ chạy được nhờ hoist | pnpm chặn |
| **Discriminated union** | Union type có một trường literal chung để TS thu hẹp kiểu | `ServerMessage`, `SyncEventResult` |
| **DTO** (Data Transfer Object) | Object mô tả dữ liệu đi qua API | `Job`, `Machine`, `AndonAlert` |
| **JWT** (JSON Web Token) | Token tự chứa claims, có chữ ký | Access token |
| **Refresh token rotation** | Mỗi lần refresh cấp refresh token mới, huỷ cái cũ | `/auth/refresh` |
| **Single-flight** | Nhiều caller cùng chờ một tác vụ đang chạy thay vì mỗi người chạy một lần | Refresh token |
| **Snapshot / delta** | Trạng thái đầy đủ / phần thay đổi | REST / WebSocket |
| **Envelope** | Lớp vỏ chung bọc mọi message | `WsEnvelope { type, id, ts, payload }` |
| **Heartbeat** | Message định kỳ chứng minh kết nối còn sống | `HEARTBEAT` mỗi 15 giây |
| **Half-open connection** | Kết nối đã chết nhưng một bên không biết | Chaos `disconnectMode: silent` |
| **Exponential backoff** | Chờ lâu gấp đôi sau mỗi lần thất bại | Reconnect 1s → 30s |
| **Jitter** | Thêm ngẫu nhiên vào thời gian chờ | Full jitter chống thundering herd |
| **Thundering herd** | Nhiều client cùng lao vào server một lúc | Sau khi server restart |
| **Dedupe** | Loại bỏ bản trùng | Theo `id` message |
| **Out-of-order** | Message đến sai thứ tự | Bỏ theo `sequence` |
| **Idempotent** | Gọi nhiều lần cùng kết quả như một lần | Theo `eventId` |
| **Idempotency key** | Khoá client sinh để server nhận ra request lặp | `eventId` |
| **Race condition** | Kết quả phụ thuộc thứ tự các tác vụ bất đồng bộ | Reload về muộn ghi đè action |
| **Chaos mode / chaos engineering** | Cố tình gây lỗi để kiểm tra khả năng chịu lỗi | Mock server |
| **ADR** (Architecture Decision Record) | Ghi lại một quyết định kiến trúc và lý do | `docs/architecture/adr` |
| **Squash and merge** | Gộp mọi commit của PR thành một commit trên nhánh đích | Cách merge duy nhất |
| **Supply chain attack** | Tấn công qua dependency hoặc action bên thứ ba | Ghim action theo SHA |
| **Prompt injection** | Nội dung đầu vào chứa chỉ dẫn để điều khiển LLM | Prompt review coi nội dung PR là dữ liệu không tin cậy |
| **Structured output** | LLM trả kết quả theo JSON schema | Verdict của Claude PR Review |
| **Transactional outbox** | Ghi thay đổi và "việc cần gửi" trong cùng một transaction, worker gửi sau | Mọi thao tác Job trên app mobile ghi vào `sync_queue` trước khi gửi `/sync/events` |
| **Offline-first** | App coi mất mạng là trạng thái bình thường, thao tác vẫn được ghi local | App mobile cho Operator (FR-08) |
| **UniApp** | Framework viết một lần (Vue) chạy H5, Android, iOS | `apps/mobile` |
| **Conditional compilation** | Khối code chỉ giữ lại cho một nền tảng (`#ifdef APP-PLUS`) | Rung, SQLite, camera chỉ có trên App |
| **Keyboard wedge** | Máy quét cứng "gõ" mã vào ô đang focus rồi gửi Enter | Màn Quét mã luôn giữ focus ô nhập |
