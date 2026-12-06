# Realtime WebSocket (FR-05, ADR-0002)

## Chọn protocol: vì sao raw WebSocket

| Phương án | Ưu | Vì sao không chọn |
|---|---|---|
| **STOMP** over WebSocket | Chuẩn, có sẵn trong Spring | UniApp không có STOMP client chạy ổn định |
| **Socket.IO** | Tự reconnect, có room | Protocol riêng, Spring không hỗ trợ native, client nặng |
| **SSE** (Server-Sent Events) | Đơn giản, tự reconnect | Một chiều (client không gửi `SUBSCRIBE` được); UniApp App không có `EventSource` |
| **Raw WebSocket + JSON envelope** | Web và mobile dùng chung một client | Phải tự viết subscribe, error frame, heartbeat |

## Giao thức

```ts
interface WsEnvelope<TType, TPayload> { type: TType; id: string; ts: string; payload: TPayload }
```

- **Kết nối**: `ws(s)://<host>/ws?token=<accessToken>`. Token đi qua query vì trình duyệt và `uni.connectSocket` không cho đặt header `Authorization` khi mở WebSocket. Server kiểm tra token **một lần** lúc handshake; sai hoặc hết hạn thì đóng với mã `4401`/`4402`.
- **`id`**: duy nhất cho mỗi message → client dùng để **dedupe**.
- **`sequence`**: telemetry có `payload.sequence` tăng theo từng máy → client bỏ bản tin cũ (**out-of-order**).
- **Kênh**: `factory:{id}`, `machine:{id}`, `jobs`. Client gửi `SUBSCRIBE`/`UNSUBSCRIBE`; server kiểm tra quyền, trả `SUBSCRIBED` hoặc `ERROR { code: 'FORBIDDEN_CHANNEL' }`.
- **Heartbeat**: server gửi `HEARTBEAT` mỗi `heartbeatIntervalMs` (báo trong `WELCOME`, mặc định 15 giây).

| Kênh | Nhận event |
|---|---|
| `factory:<id>` | `MACHINE_*`, `ANDON_ALERT_*` của nhà máy đó |
| `machine:<id>` | `MACHINE_*`, `ANDON_ALERT_*`, `JOB_STATUS_CHANGED` của máy đó |
| `jobs` | `JOB_STATUS_CHANGED`, `SYNC_COMPLETED` |

## Các cơ chế phía client (`packages/realtime`)

Client nằm trong package `@factory-pulse/realtime` (TS thuần, không phụ thuộc Vue hay DOM), dùng chung cho web và app mobile. Web dùng `WebSocket` của trình duyệt; mobile bọc `uni.connectSocket` (SocketTask) thành cùng interface `WebSocketLike` (`apps/mobile/src/realtime/uni-socket.ts`). Bản demo dùng `DemoSocket` (export `@factory-pulse/realtime/demo`) nói chuyện thẳng với mock-server chạy trong trang.

### 1. Một kết nối cho cả app

Mở sau khi đăng nhập, đóng khi đăng xuất hoặc hết phiên. Các trang không tự mở socket mà subscribe kênh qua client dùng chung. Subscription **đếm tham chiếu**: gửi `SUBSCRIBE` khi có người dùng đầu tiên, `UNSUBSCRIBE` khi người cuối cùng huỷ, và gửi lại toàn bộ sau mỗi lần reconnect.

### 2. Reconnect: exponential backoff + full jitter

```ts
ceiling = min(30_000, 1_000 * 2 ** attempt)   // 1s, 2s, 4s, 8s, 16s, 30s, 30s...
delay   = random() * ceiling                  // full jitter: ngẫu nhiên trong [0, ceiling]
```

- **Exponential backoff**: càng thất bại nhiều càng chờ lâu, để không dội server đang có sự cố.
- **Full jitter**: khi server restart, hàng trăm client mất kết nối cùng lúc. Nếu tất cả chờ đúng 1s, 2s, 4s… thì chúng reconnect **cùng một thời điểm** (thundering herd). Chọn ngẫu nhiên trong khoảng làm tải trải đều.
- `attempt` về 0 sau 10 giây kết nối ổn định.
- Số mũ được giới hạn để `2 ** attempt` không thành `Infinity` khi mất kết nối rất lâu.

### 3. Phát hiện kết nối "chết im" (half-open)

Mạng có thể đứt mà không bên nào nhận được gói đóng kết nối: `onclose` không bao giờ được gọi, socket trông vẫn "mở". Client đặt **watchdog**: không nhận message nào trong `2 × heartbeatIntervalMs` (~30 giây) thì tự bỏ socket và reconnect. Thử bằng chaos `disconnectMode: silent`.

### 4. Dedupe và out-of-order

- Bỏ message trùng `id`, nhớ 2000 id gần nhất (LRU theo thứ tự chèn, để bộ nhớ không tăng mãi).
- Bỏ telemetry/status có `sequence` nhỏ hơn bản đã nhận của cùng máy.
- Ngoại lệ: `WELCOME` **không** đi qua dedupe (xem bug ở [Bài học và bug đã gặp](Bai-hoc-va-Bug-da-gap)).

### 5. Resync sau mỗi lần kết nối

WebSocket chỉ mang **delta** và không đảm bảo giao đủ: message gửi trong lúc mất kết nối là mất. Nên sau mỗi `WELCOME`, client phát sự kiện `resync` → store và trang gọi lại REST lấy **snapshot**. Delta đến trong lúc chờ snapshot được giữ lại rồi áp sau, để snapshot cũ không đè lên dữ liệu mới.

```text
WELCOME → resync → GET /machines (snapshot)  ─┐
         delta đến trong lúc chờ → buffer      ├→ áp snapshot rồi phát lại buffer
```

### 6. Token hết hạn khi đang dùng WebSocket

Server đóng `4401`/`4402` → client gọi `http.refreshAccessToken()` (single-flight chung với HTTP) → reconnect với token mới. Token được đọc **lúc mở socket**, không lưu trong closure, nên lần reconnect luôn dùng token mới nhất.

## API cho feature

```ts
import { useRealtime, useRealtimeEvent, useResync, useRealtimeState } from '@/realtime';

useRealtime('jobs', (msg) => {           // subscribe trong vòng đời component, tự huỷ khi unmount
  if (msg.type === 'JOB_STATUS_CHANGED') upsertJob(msg.payload);
});
useRealtimeEvent('ANDON_ALERT_CREATED', (msg) => notify(msg.payload.message)); // nghe theo loại, không tự subscribe
useResync(() => void reload());          // refetch snapshot sau mỗi (re)connect
const rt = useRealtimeState();           // status, attempt, nextRetryAt... cho chỉ báo ở header
```

So với React: `useRealtime` giống một custom hook có `useEffect` trả cleanup. Ở Vue, cleanup gắn với `onScopeDispose`, và kênh có thể là getter/ref: đổi giá trị thì tự huỷ kênh cũ, subscribe kênh mới.

## Hệ quả cần nhớ cho Phase 5

- Token trong URL có thể bị ghi vào access log của proxy. Môi trường thật cần WSS và tắt log query string, hoặc đổi sang "ticket" ngắn hạn lấy qua REST.
- Envelope không mang tên kênh; client suy ra kênh từ payload (`realtime/channels.ts`). Khi backend thật publish, cần contract test hoặc thêm `channel` vào envelope.
- Backend Spring dùng `TextWebSocketHandler` thay cho `@MessageMapping` của STOMP.

Nguồn: [ADR-0002](https://github.com/dev-nguyenhoanganh/monitoring-system/blob/main/docs/architecture/adr/0002-websocket-protocol.md), [`apps/web/README.md`](https://github.com/dev-nguyenhoanganh/monitoring-system/blob/main/apps/web/README.md), PR [#17](https://github.com/dev-nguyenhoanganh/monitoring-system/pull/17).
