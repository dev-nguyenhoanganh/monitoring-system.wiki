# Frontend patterns trong app Vue

Các kỹ thuật dưới đây xuất hiện lặp lại trong `apps/web`. Mỗi mục nêu vấn đề trước, cách làm sau.

## 1. Logic thuần tách khỏi component

Phân quyền (`router/access.ts`), backoff, dedupe, state machine Job, chuyển dữ liệu sang chart (`toTimelineBars`, `toWaterfallBars`) đều là **hàm TS thuần**. Test bằng Vitest rất nhanh, không cần mount component. Component chỉ nối store, gọi hàm thuần và render.

Component lớn thì tách phần hiển thị thành component con chỉ nhận props và **phát event** (`JobDetail.vue`, `AlertDetail.vue`), còn trang cha lo gọi API, hỏi xác nhận, xử lý lỗi. Đây là pattern container / presentational quen thuộc từ React.

## 2. Pinia store chống race giữa REST, action và WebSocket

Một danh sách Job có thể bị cập nhật từ ba nguồn cùng lúc: poll/reload REST, response của action người dùng vừa bấm, và event WebSocket. Nếu không cẩn thận, **response về muộn ghi đè dữ liệu mới hơn**:

```text
t0  reload() gửi GET /jobs                  (snapshot lúc t0: JOB-1 = PENDING)
t1  người dùng bấm Start → JOB-1 = RUNNING  (UI hiện RUNNING)
t2  GET /jobs trả về snapshot t0             → JOB-1 lại thành PENDING ✗
```

Cách store giải quyết (`stores/jobs.ts`, `stores/andon.ts`):

- **Bỏ bản cũ**: `upsertJob` bỏ qua bản có `updatedAt` cũ hơn bản đang giữ (`isStale`).
- **Ghi nhớ trong lúc reload**: khi một `reload` đang chạy (cờ `reloading`), mọi bản upsert được giữ trong `freshDuringReload`; khi response về, áp lại chúng lên snapshot nếu chúng mới hơn.
- **Upsert vào trang hiện tại** (`utils/page-upsert.ts`): có trong trang và vẫn khớp filter → thay tại chỗ; hết khớp filter → bỏ khỏi trang và giảm `total`; mới và đang ở trang 1 → chèn đầu.

Giới hạn đã biết: so sánh bằng `updatedAt` độ phân giải mili giây; hai thay đổi cùng mili giây thì không phân biệt được. Backend thật nên có `version` tăng dần.

## 3. Polling có kỷ luật

`composables/usePolling.ts`:

- Chỉ chạy khi tab đang hiện (`visibilitychange`); hiện lại thì gọi ngay một lần.
- **Bỏ qua tick** khi lần gọi trước chưa xong, tránh request chồng nhau khi mạng chậm.
- Tự huỷ khi component unmount (`onScopeDispose`).

Khi đã có WebSocket, poll chỉ còn là **lưới an toàn** (60 giây) phòng lỡ event, không phải nguồn dữ liệu chính.

## 4. Store realtime cho 50 máy

Dashboard nhận khoảng 50 bản tin telemetry mỗi giây. Nếu cả danh sách máy là một object reactive lớn, mỗi bản tin làm cả lưới re-render.

- Store giữ `Map<machineId, MachineState>`, mỗi máy là một object `shallowReactive` riêng → một bản tin chỉ làm ô của máy đó render lại.
- KPI tính từ store được **gom render** mỗi 500ms (`useThrottledComputed`) thay vì mỗi bản tin.

So với React: tương tự việc chia state theo từng item và dùng selector để component chỉ re-render khi phần nó quan tâm đổi.

## 5. ECharts đúng cách trong Vue

| Việc | Vì sao |
|---|---|
| Import theo module (`charts/echarts.ts`) thay vì `import * as echarts` | Bundle nhỏ hơn; chunk dashboard chỉ tải khi vào route dashboard |
| Instance bọc `markRaw` | Không để Vue biến instance ECharts thành reactive (rất chậm và có thể lỗi) |
| `setOption` merge, có throttle (rAF hoặc 500ms) | Không vẽ lại mỗi bản tin |
| `ResizeObserver` → `resize()` | Chart theo kích thước container, kể cả khi sidebar thu gọn |
| `dispose()` khi unmount | Tránh rò bộ nhớ khi chuyển trang |

Biểu đồ đặc biệt: **Production Waterfall** là stacked bar có phần đáy trong suốt để cột tổn thất "treo" lơ lửng; **Machine Status Timeline** dùng `custom` series với `renderItem` vẽ từng đoạn trạng thái.

## 6. State trên URL

Bộ lọc (line, khoảng thời gian, trạng thái) lưu trên query string (`?line=LINE-02&range=4h`). Lợi ích: gửi link cho người khác được, F5 không mất bộ lọc, nút Back hoạt động đúng. `/jobs?id=JOB-001` mở thẳng ngăn chi tiết.

## 7. Thao tác người dùng an toàn

- Nút bị khoá khi request đang bay (chống double-submit).
- Mỗi thao tác gửi `eventId` UUID mới + `timestamp`.
- Lỗi `409` → hiện message của server và **tải lại** bản ghi để UI về đúng trạng thái thật.
- Mức độ Andon hiển thị bằng **icon + chữ + màu**, không chỉ màu (cho người mù màu).
- Notification giới hạn 3 cái; mức `CRITICAL` giữ tới khi đóng; đóng hết khi logout.

Nguồn: [`apps/web/README.md`](https://github.com/dev-nguyenhoanganh/monitoring-system/blob/main/apps/web/README.md), review PR [#16](https://github.com/dev-nguyenhoanganh/monitoring-system/pull/16), [#21](https://github.com/dev-nguyenhoanganh/monitoring-system/pull/21), [#24](https://github.com/dev-nguyenhoanganh/monitoring-system/pull/24).
