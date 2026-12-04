# Mock server và Chaos mode

## Vì sao là mock server Node, không phải MSW

**MSW** (Mock Service Worker) chặn request ngay trong Service Worker của trình duyệt. Rất tiện cho web, nhưng:

- Runtime App của UniApp không có Service Worker, nên mobile không dùng được.
- MSW khó giả lập WebSocket có heartbeat, mất kết nối, message sai thứ tự.

Một mock server Node chạy thật ở `:4000` dùng chung được cho web và mobile, và giả lập được cả lỗi mạng. Mock do AI viết; trọng tâm học là frontend xử lý lỗi thế nào, không phải bản thân mock.

## Cấu trúc

```text
src/
  main.ts / app.ts        khởi động, nối các phần
  config.ts / chaos.ts    cấu hình và chaos runtime
  auth/                   JWT HS256 tối giản, hash password bằng scrypt
  http/router.ts          router nhỏ: params, JSON body, auth theo role, ApiError, CORS
  routes/                 mỗi nhóm API một file
  domain/                 store trong bộ nhớ, state machine Job, sync service, metrics OEE, event bus
  realtime/               WebSocket hub và simulator telemetry
  data/seed.ts            50 máy, 3 user, 30 Job, alert ban đầu (deterministic)
test/                     Vitest: state machine, JWT, sync (kịch bản FR-08), REST, WS
```

Điểm đáng chú ý:

- **Dữ liệu deterministic**: seed cố định (`SEED=42`) dùng bộ sinh số ngẫu nhiên có seed, nên mỗi lần chạy ra cùng dữ liệu. Restart mock là cách "reset" nhanh nhất.
- **Event bus**: khi Job đổi trạng thái hay có Andon mới, domain publish event; WebSocket hub nhận và gửi tới client đã subscribe kênh tương ứng. REST và WebSocket vì thế luôn nhất quán.
- **Phân quyền theo dữ liệu**: operator chỉ thấy 10 máy được giao, kể cả khi subscribe kênh `factory:` (hub lọc theo máy).
- **Số liệu mô phỏng**: OEE, production, downtime có `simulated: true`, tính theo lịch 3 ca × 8 giờ, ideal speed 1500 sp/giờ.

## Chaos mode: dạy frontend chịu lỗi

Chaos mode cố tình làm môi trường xấu đi để kiểm tra app. Đây là phần giúp học được nhiều nhất.

| Nhóm | Tham số | Lỗi giả lập | Frontend phải làm gì |
|---|---|---|---|
| `rest` | `minLatencyMs`, `maxLatencyMs` | Mạng chậm | Loading state, không đơ UI |
| `rest` | `errorRate` | 500 ngẫu nhiên | GET retry 1 lần; lỗi thật thì hiện thông báo |
| `ws` | `duplicateRate` | Message trùng | Dedupe theo `id` |
| `ws` | `outOfOrderRate`, `outOfOrderDelayMs` | Message đến sai thứ tự | Bỏ bản tin có `sequence` cũ |
| `ws` | `disconnectEverySec` + `disconnectMode: close` | Server đóng socket | Reconnect với exponential backoff + jitter, resync bằng REST |
| `ws` | `disconnectMode: silent` | Socket còn mở nhưng không còn dữ liệu (half-open) | Phát hiện bằng heartbeat timeout |
| `sync` | `failRate` | Sync lỗi tạm thời | Event FAILED chặn các event sau trong cùng stream, retry theo thứ tự |
| env | `TOKEN_TTL_SEC=60` | Token hết hạn liên tục | Single-flight refresh khi nhiều request cùng bị 401 |

Bật/tắt khi đang chạy (không cần restart):

```bash
curl http://localhost:4000/__chaos                 # xem cấu hình
curl -X POST http://localhost:4000/__chaos/on      # bật mặc định
curl -X POST http://localhost:4000/__chaos/off     # tắt
curl -X POST http://localhost:4000/__ws/drop-all   # ngắt mọi WebSocket ngay
curl -X PATCH http://localhost:4000/__chaos -H "Content-Type: application/json" \
  -d '{"enabled":true,"ws":{"disconnectMode":"silent","disconnectEverySec":20}}'
```

> Trên Windows PowerShell 5.1 (`curl.exe`) phải escape dấu `"` trong JSON: `-d '{\"enabled\":true}'`. Chi tiết ở [03 – Vận hành](Guide-03-Van-hanh#chaos-mode).

## Cách tự kiểm tra một tính năng bằng chaos

1. Chạy `pnpm dev:chaos`.
2. Mở DevTools → Network và Console.
3. Thao tác bình thường vài phút. App đạt nếu: không bị đá về trang login, số liệu không nhảy lùi hay nhảy hai lần, chỉ báo Realtime về xanh sau mỗi lần ngắt, không có lỗi console ngoài lỗi handshake WebSocket khi mock tắt.
4. Xem `curl http://localhost:4000/health`: `wsClients` phải bằng số tab đang mở. Tăng dần khi chuyển trang là dấu hiệu rò kết nối.

Nguồn: [`mock-server/README.md`](https://github.com/dev-nguyenhoanganh/monitoring-system/blob/main/mock-server/README.md), [`docs/learning/ROADMAP.md`](https://github.com/dev-nguyenhoanganh/monitoring-system/blob/main/docs/learning/ROADMAP.md).
