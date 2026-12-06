# FactoryPulse Wiki

FactoryPulse là hệ thống giám sát sản xuất công nghiệp, làm theo kiểu **frontend-first**: web dashboard Vue 3 và app mobile UniApp cho Operator chạy trên một mock server có chaos mode, backend Spring Boot để Phase 5. Đây là dự án học tập; đặc tả đầy đủ nằm ở [`docs/FactoryPulse-SRS.md`](https://github.com/dev-nguyenhoanganh/monitoring-system/blob/main/docs/FactoryPulse-SRS.md).

Wiki có hai phần: **Guide** (chạy và dùng app) và **Kiến thức cần lưu ý** (vì sao hệ thống được thiết kế như vậy, và những gì đã học được khi làm).

## Bắt đầu nhanh

```powershell
corepack enable
pnpm install
pnpm dev
```

Mở http://localhost:5173, đăng nhập `supervisor` / `password`.

Xem nhanh không cần cài: [demo web](https://dev-nguyenhoanganh.github.io/monitoring-system/) và [demo app mobile cho Operator](https://dev-nguyenhoanganh.github.io/monitoring-system/mobile/) (mở bằng điện thoại).

## Guide: chạy và thao tác

| Trang | Nội dung |
|---|---|
| [01 – Cài đặt và chạy](Guide-01-Cai-dat-va-chay) | Yêu cầu, cài đặt, các lệnh chạy, tài khoản demo |
| [02 – Thao tác theo role](Guide-02-Thao-tac-theo-role) | Dashboard, Máy móc, Andon, Jobs; ai được làm gì |
| [03 – Vận hành](Guide-03-Van-hanh) | Chaos mode, cấu hình, kiểm tra sức khoẻ, bản demo GitHub Pages, xử lý sự cố |
| [04 – App mobile cho Operator](Guide-04-App-mobile-Operator) | Chạy app UniApp, Job, quét mã, làm việc offline, cảnh báo Andon |

## Kiến thức cần lưu ý

Nên đọc theo thứ tự dưới đây: mỗi trang dựa trên trang trước.

| # | Trang | Đọc để hiểu |
|---|---|---|
| 1 | [Kiến trúc tổng quan](Kien-truc-tong-quan) | Monorepo, contract-first, các thành phần nói chuyện với nhau thế nào |
| 2 | [Contracts và API](Contracts-va-API) | `@factory-pulse/contracts`, discriminated union, `ApiError`, state machine Job |
| 3 | [Mock server và Chaos mode](Mock-server-va-Chaos-mode) | Vì sao dùng mock server Node, chaos mode ép frontend xử lý những lỗi gì |
| 4 | [Auth: JWT và Refresh token](Auth-JWT-va-Refresh-token) | Access/refresh token, rotation, single-flight refresh |
| 5 | [Realtime WebSocket](Realtime-WebSocket) | Raw WebSocket + envelope, heartbeat, backoff + jitter, dedupe, resync; package dùng chung cho web và mobile |
| 6 | [Offline Sync idempotent](Offline-Sync-Idempotent) | `eventId`, `sequence`, SYNCED / CONFLICT / FAILED, outbox trên app mobile |
| 7 | [Frontend patterns trong app Vue](Frontend-patterns-Vue) | Pinia store chống race, polling, realtime store, ECharts |
| 8 | [CI/CD](CI-CD) | 3 workflow GitHub Actions, AI review có verdict |
| 9 | [Quy trình Git và Pull Request](Quy-trinh-Git-va-PR) | Issue → branch → commit → PR → squash merge |
| 10 | [Bài học và bug đã gặp](Bai-hoc-va-Bug-da-gap) | Các lỗi thật trong quá trình làm, nguyên nhân và cách sửa |
| – | [Thuật ngữ](Thuat-ngu) | Bảng tra nhanh thuật ngữ Anh–Việt |

## Trạng thái hiện tại (2026-12-06)

| Đã có | Chưa có |
|---|---|
| Đăng nhập, phân quyền 3 role, tự refresh token | Backend Spring Boot, MQTT, MySQL (Phase 5) |
| Dashboard realtime: KPI, lưới 50 máy, 6 biểu đồ ECharts | Ký và đóng gói APK; chạy thử trên thiết bị Android thật |
| Danh sách và chi tiết máy (chi tiết cập nhật realtime) | |
| Andon: xác nhận, xử lý, badge và notification realtime | |
| Jobs: Start / Pause / Resume / Stop theo state machine, cập nhật realtime | |
| App mobile Operator (UniApp): Job, quét mã, offline-first với outbox, cảnh báo Andon realtime | |
| Bản demo GitHub Pages cho web và mobile (mock chạy trong trình duyệt) | |

## Về wiki này

- Tài liệu gốc vẫn nằm trong repo (`docs/guide`, `docs/architecture/adr`, README của từng package). Wiki tổng hợp lại để dễ đọc; khi hai bên lệch nhau, **repo là nguồn đúng**.
- Nội dung phản ánh `main` tại commit `07fbbe2` (2026-12-06).
- Wiki là một git repo riêng (`monitoring-system.wiki.git`), không đi qua quy trình issue/PR của repo chính.
