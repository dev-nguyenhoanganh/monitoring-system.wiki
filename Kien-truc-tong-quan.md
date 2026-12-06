# Kiến trúc tổng quan

## Ý tưởng chính: contract-first + mock server

Frontend không chờ backend. Mọi app nói chuyện qua một **API contract** viết bằng TypeScript, và một **mock server** cài đặt đúng contract đó. Khi backend Spring Boot ra đời (Phase 5), nó thay mock server mà frontend không phải đổi.

```text
packages/contracts   ← TypeScript types: DTO REST, WS envelope, sync event (nguồn sự thật duy nhất)
        │
        ├── apps/web       (Vue 3)          ← đã làm
        ├── apps/mobile    (UniApp)         ← chưa làm
        └── mock-server    (Node + TS: REST + WebSocket + sync, có chaos mode)
                                   ↓ Phase 5 thay bằng
                           backend  (Spring Boot, theo contract)
```

So sánh với kinh nghiệm React: giống việc team frontend tự viết OpenAPI/TypeScript types trước rồi dựng MSW để code UI. Khác ở chỗ ở đây mock là **một server thật** (xem [Mock server và Chaos mode](Mock-server-va-Chaos-mode) để biết vì sao không dùng MSW).

## Cấu trúc repo

| Path | Nội dung | Phase |
|---|---|---|
| `packages/contracts` | Type dùng chung (REST, WebSocket, sync) | 0 |
| `packages/realtime` | WebSocket client TS thuần (reconnect, heartbeat, dedupe) dùng chung cho web và mobile | 3 |
| `mock-server` | Mock REST + WebSocket + sync, có chaos mode | 0 |
| `apps/web` | Web dashboard Vue 3 + Vite + Pinia + Element Plus + ECharts | 1, 2, 4 |
| `apps/mobile` | App UniApp cho Operator (H5 + Android): Job, quét mã, offline outbox, Andon | 3 |
| `backend` | Spring Boot API + MQTT consumer + WebSocket | 5 (chưa làm) |
| `simulator` | Giả lập thiết bị MQTT | 5 |
| `docs/architecture/adr` | Architecture Decision Records | mọi phase |
| `docs/guide` | Hướng dẫn thao tác và vận hành | |

## Monorepo với pnpm workspace (ADR-0001)

**Vấn đề:** web, mobile và mock server cùng dùng một API. Nếu mỗi nơi tự khai báo type, contract lệch nhau mà không ai biết cho tới lúc chạy.

**Quyết định:**

- Một repo, quản lý bằng **pnpm workspace** (`apps/*`, `packages/*`, `mock-server`, `simulator/*`).
- `packages/contracts` là nguồn sự thật duy nhất. Package khác phụ thuộc bằng `"@factory-pulse/contracts": "workspace:*"`.
- `contracts` export thẳng file `.ts`, **không build**. Vite, tsx và Vitest đọc được TS trực tiếp nên bỏ được một bước build/watch.
- `tsconfig.base.json` bật các tuỳ chọn strict chung: `strict`, `noUncheckedIndexedAccess`, `verbatimModuleSyntax`.
- `backend/` (Java) nằm cùng repo nhưng không thuộc workspace Node; nó theo contract bằng review.

**Hệ quả cần nhớ:**

- Đổi contract → `pnpm typecheck` ở root báo lỗi ở mọi nơi dùng sai, ngay lúc dev. Đây là lợi ích lớn nhất.
- Nếu cần publish `contracts` ra ngoài thì phải thêm bước build (`tsc`/`tsup`) và đổi `exports` sang `dist/`.
- UniApp build bằng HBuilderX có thể không resolve được `workspace:*` (Open question cho Phase 3).

**Phương án đã loại:** polyrepo (phải publish contract lên npm mỗi lần đổi), npm/yarn workspaces (pnpm nhanh hơn và chặn **phantom dependency**), Nx/Turborepo (chưa cần cache build).

> **Phantom dependency**: package dùng một thư viện mà không khai báo trong `package.json` của nó, chỉ chạy được vì thư viện đó tình cờ được hoist lên `node_modules` gốc. pnpm dùng symlink nên chặn được trường hợp này.

## Luồng chạy khi dev

```text
Trình duyệt ──HTTP──▶ Vite dev server :5173 ──proxy /api, /ws──▶ mock-server :4000
                                                                  ├─ REST /api/v1/*
                                                                  ├─ WebSocket /ws
                                                                  └─ simulator: telemetry mỗi 1s, đổi trạng thái máy, sinh cảnh báo
```

- Trình duyệt chỉ nói chuyện với `:5173`; Vite proxy `/api` và `/ws` sang mock. Nhờ vậy không có vấn đề CORS khi dev và WebSocket dùng cùng host với trang.
- Một tab dùng đúng **một** kết nối WebSocket cho mọi trang.
- REST cho **snapshot** (trạng thái đầy đủ tại một thời điểm), WebSocket cho **delta** (thay đổi tiếp theo). Hai kênh bổ sung cho nhau, xem [Realtime WebSocket](Realtime-WebSocket).

## Cấu trúc `apps/web/src`

```text
app/          App.vue, AppLayout (header + sidebar), menu lọc theo role
router/       routes + guard; access.ts là logic phân quyền thuần, có test
stores/       Pinia: auth, machines (realtime), andon, jobs
services/     http-client (Axios + refresh), errors, api/*
realtime/     WebSocket client dùng chung (TS thuần) + composable Vue
charts/       ECharts import theo module, useECharts, BaseChart.vue
features/     auth, machines, dashboard, andon, jobs, errors
composables/  useDebounceFn, useThrottledComputed, usePolling
```

Nguyên tắc tách lớp đáng học: logic khó (phân quyền, backoff, dedupe, state machine) viết thành **hàm TS thuần** để test bằng Vitest không cần render component; component Vue chỉ nối dữ liệu và hiển thị.

## Các quyết định kiến trúc (ADR)

| ADR | Quyết định |
|---|---|
| [ADR-0001](https://github.com/dev-nguyenhoanganh/monitoring-system/blob/main/docs/architecture/adr/0001-monorepo-pnpm-workspace.md) | Monorepo với pnpm workspace |
| [ADR-0002](https://github.com/dev-nguyenhoanganh/monitoring-system/blob/main/docs/architecture/adr/0002-websocket-protocol.md) | Raw WebSocket + JSON envelope, không dùng STOMP |

Khi đưa ra một quyết định khó đảo ngược (đổi protocol, chọn thư viện lớn, đổi cách lưu token), ghi một ADR mới: bối cảnh, quyết định, hệ quả, phương án đã cân nhắc.
