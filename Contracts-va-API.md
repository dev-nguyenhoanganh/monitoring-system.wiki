# Contracts và API

## `@factory-pulse/contracts` là gì

Package chứa **chỉ type và vài hằng số** mô tả API: DTO của REST, envelope WebSocket, sync event. Web, mock server và (sau này) mobile đều import từ đây. Quy tắc dự án: **không khai báo lại DTO trong app**.

| File | Nội dung | SRS |
|---|---|---|
| `common.ts` | `ApiError`, `Page<T>`, query phân trang và khoảng thời gian | 8.4 |
| `auth.ts` | Login, refresh (rotation), `UserProfile`, JWT claims | FR-01 |
| `machine.ts` | `Machine`, `MachineStatus`, `MachineTelemetry`, timeline | FR-02, FR-04 |
| `job.ts` | `Job`, `JobStatus`, `JobAction`, `JOB_TRANSITIONS`, `nextJobStatus()` | FR-06 |
| `andon.ts` | `AndonAlert`, type, severity, status | FR-09 |
| `dashboard.ts` | Summary, OEE, production, downtime, timeline, waterfall | FR-03, FR-10 |
| `sync.ts` | `SyncEvent`, batch request/response, kết quả từng event | FR-08 |
| `ws.ts` | `WsEnvelope`, kênh, message server ↔ client | FR-05 |

## Ba điểm thiết kế nên hiểu

### 1. Discriminated union

`ServerMessage` (WebSocket) là **discriminated union**: mọi nhánh có trường `type` là literal khác nhau. Khi `switch (msg.type)`, TypeScript tự thu hẹp (narrow) kiểu `payload`:

```ts
switch (msg.type) {
  case 'JOB_STATUS_CHANGED':
    upsertJob(msg.payload);   // payload: Job
    break;
  case 'ANDON_ALERT_CREATED':
    upsertAlert(msg.payload); // payload: AndonAlert
}
```

Giống `action.type` trong reducer của Redux Toolkit. `SyncEventResult` cũng là union 3 nhánh (`SYNCED`, `CONFLICT`, `FAILED`), nên client buộc phải xử lý đủ cả ba.

### 2. `ApiError`: `code` để rẽ nhánh, `message` để hiển thị

Mọi lỗi REST có dạng:

```ts
interface ApiError { code: string; message: string; details?: unknown; traceId: string }
```

- Code dùng `code` để quyết định (ví dụ `TOKEN_EXPIRED` → gọi refresh; `INVALID_REFRESH_TOKEN` → đăng xuất).
- UI hiển thị `message`. Không bao giờ rẽ nhánh bằng cách so sánh chuỗi `message`.
- `traceId` giúp tìm đúng dòng log trên server khi người dùng báo lỗi.

### 3. State machine Job nằm trong contract

```text
PENDING --START--> RUNNING --PAUSE--> PAUSED --RESUME--> RUNNING --STOP--> COMPLETED
                                      PAUSED --STOP--> COMPLETED
```

```ts
export const JOB_TRANSITIONS = {
  START:  { from: ['PENDING'],           to: 'RUNNING' },
  PAUSE:  { from: ['RUNNING'],           to: 'PAUSED' },
  RESUME: { from: ['PAUSED'],            to: 'RUNNING' },
  STOP:   { from: ['RUNNING', 'PAUSED'], to: 'COMPLETED' },
};
export function nextJobStatus(status, action) { /* null nếu không hợp lệ */ }
```

Ban đầu bảng này bị **chép tay** ở cả web (`ALLOWED_FROM`) và mock server, chỉ đồng bộ bằng comment. Review PR #16 chỉ ra rủi ro lệch; PR #23 (#20) gom về contract. Bài học: logic nghiệp vụ mà cả client lẫn server phải đồng ý thì đặt ở nơi dùng chung, không chép.

Lưu ý: client dùng bảng này chỉ để **bật/tắt nút**. Server vẫn kiểm tra thêm ràng buộc client không biết (ví dụ máy đã có Job RUNNING khác → `409`).

## Endpoint REST chính

Base `/api/v1`, theo SRS mục 7:

| Nhóm | Endpoint |
|---|---|
| Auth | `POST /auth/login`, `/auth/refresh`, `/auth/logout`, `GET /auth/me` |
| Machines | `GET /machines` (`q`, `lineId`, `status`, `page`, `size`), `/machines/:id`, `/machines/:id/telemetry`, `/machines/:id/timeline` |
| Jobs | `GET /jobs` (`machineId`, `status`, `mine`), `/jobs/:id`, `POST /jobs/:id/start\|pause\|resume\|stop` |
| Dashboard | `GET /dashboard/summary`, `/oee`, `/production`, `/downtime`, `/timeline`, `/waterfall` |
| Andon | `GET /andon/alerts`, `POST /andon/alerts/:id/acknowledge`, `/resolve` |
| Sync | `POST /sync/events`, `GET /sync/status?deviceId=` |

Mock thêm ngoài SRS cho tiện: `GET /lines`, `GET /downtime-reasons`, `GET /andon/alerts/:id`.

## `JobActionRequest`: vì sao có `eventId`

Body của `POST /jobs/:id/<action>` có `eventId` (UUID do client sinh) và `timestamp`. Server xử lý **idempotent** theo `eventId`: gửi lại cùng `eventId` không làm Job đổi trạng thái hai lần. Với web, mỗi lần người dùng bấm là một ý định mới nên sinh `eventId` mới; với mobile offline, retry phải giữ nguyên `eventId` (xem [Offline Sync idempotent](Offline-Sync-Idempotent)).

## Đổi contract thế nào cho an toàn

1. Sửa type trong `packages/contracts`.
2. Chạy `pnpm typecheck` ở root: mọi chỗ dùng sai trong web và mock sẽ báo lỗi.
3. Sửa mock server cho khớp, rồi sửa web.
4. Thêm field mới nên để optional trước nếu chưa mọi bên kịp cập nhật.

Nguồn: [`packages/contracts/README.md`](https://github.com/dev-nguyenhoanganh/monitoring-system/blob/main/packages/contracts/README.md), [`job.ts`](https://github.com/dev-nguyenhoanganh/monitoring-system/blob/main/packages/contracts/src/job.ts), [`mock-server/README.md`](https://github.com/dev-nguyenhoanganh/monitoring-system/blob/main/mock-server/README.md).
