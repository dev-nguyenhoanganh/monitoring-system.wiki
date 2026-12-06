# Bài học và bug đã gặp

Các lỗi thật trong quá trình làm, phần lớn do review (người hoặc Claude PR Review) phát hiện. Mỗi mục: triệu chứng → nguyên nhân gốc → cách sửa → bài học.

## Bug

### 1. Tên máy không khớp loại máy trong seed (#14, PR #15)

- **Triệu chứng**: máy "Assembly Robot #17" lại có loại "Injection Molding".
- **Nguyên nhân gốc**: `seed.ts` gọi `pick(MACHINE_TYPES, rand)` hai lần, một cho `name`, một cho `type`. Hai lần chọn ngẫu nhiên độc lập.
- **Sửa**: chọn `type` một lần rồi đặt `name = `${type} #${i}``.
- **Bài học**: dữ liệu phụ thuộc nhau thì suy ra từ một nguồn, đừng sinh độc lập. Thêm nữa: vì bớt một lần gọi `rand()`, toàn bộ dữ liệu seed sau đó đổi theo. Với bộ sinh số có seed, đổi **số lần gọi** cũng đổi kết quả.

### 2. `WELCOME` bị dedupe nên reconnect không hoàn tất (PR #17)

- **Triệu chứng**: sau reconnect, client không chuyển sang trạng thái `open` và không gửi lại `SUBSCRIBE`.
- **Nguyên nhân gốc**: `WELCOME` đi qua bộ lọc dedupe theo `id`. Nếu server gửi `WELCOME` trùng `id` với lần trước, client coi là message trùng và bỏ.
- **Sửa**: `WELCOME` không đi qua dedupe. Có test reconnect với `WELCOME` trùng id.
- **Bài học**: dedupe chỉ áp cho **dữ liệu**, không áp cho message điều khiển vòng đời kết nối.

### 3. Callback refresh token của phiên cũ (PR #17)

- **Triệu chứng tiềm ẩn**: đăng xuất rồi đăng nhập lại trong lúc một lần refresh của phiên cũ chưa xong; khi nó xong, socket của phiên mới bị ảnh hưởng bởi kết quả cũ.
- **Sửa**: bộ đếm phiên tăng ở `start()`/`stop()`; callback nào thuộc phiên cũ tự bỏ qua.
- **Bài học**: mọi callback bất đồng bộ cần tự hỏi "mình còn thuộc về trạng thái hiện tại không?". Giống việc dùng cờ `ignore` trong `useEffect` của React để bỏ response về muộn.

### 4. Response reload về muộn ghi đè thao tác vừa làm (PR #16)

- **Triệu chứng**: bấm Xác nhận alert, UI đổi sang "Đã xác nhận", vài trăm ms sau lại về "Mới".
- **Nguyên nhân gốc**: poll `reload()` gửi trước khi bấm, nhưng response về sau, mang snapshot cũ.
- **Sửa**: store ghi nhớ bản ghi upsert trong lúc reload đang chạy và áp lại lên response; bỏ bản có `updatedAt` cũ hơn. Có test regression.
- **Bài học**: dữ liệu đến từ nhiều nguồn bất đồng bộ cần luật "bản mới thắng". Xem [Frontend patterns](Frontend-patterns-Vue), mục 2.

### 5. Poll chồng nhau khi mạng chậm (PR #16)

- **Nguyên nhân gốc**: `setInterval` 10 giây nhưng request mất hơn 10 giây (chaos latency) → request mới gửi khi cái cũ chưa xong.
- **Sửa**: `usePolling` bỏ qua tick khi lần trước còn đang chạy.

### 6. Logout bị coi là "hết phiên" (PR #13)

- **Triệu chứng**: bấm đăng xuất khi access token đã hết hạn, request logout nhận 401 và có thể kích hoạt luồng "hết phiên" thay vì đăng xuất bình thường.
- **Sửa**: logout dùng `ignoreAuthErrors`: vẫn gửi token nhưng 401 không kích hoạt luồng hết phiên.

### 7. Open redirect qua `/\evil.com` (PR #13)

- **Nguyên nhân gốc**: kiểm tra `redirect` chỉ chặn `//`, nhưng trình duyệt hiểu `/\` giống `//`.
- **Sửa**: `safeRedirect` chặn backslash và ký tự điều khiển, có test.

### 8. Notification Andon treo và trùng (PR #21)

- Notification `CRITICAL` không đóng khi bấm; notification còn hiện sau khi logout; một alert có thể báo hai lần.
- **Sửa**: chỉ báo khi alert chưa từng được báo, chưa có trong store và còn `OPEN`; bấm thì đóng rồi mở `/andon`; logout đóng hết.
- **Quyết định có chủ ý**: alert sinh ra lúc mất kết nối chỉ vào danh sách qua resync, không bắn notification, để tránh dồn hàng loạt notification khi kết nối lại.

### 9. Timeline vượt quá khoảng thời gian được hỏi (PR #24)

- **Nguyên nhân gốc**: `clipTimeline` coi segment là "đang mở" nếu kết thúc trong vòng 60 giây gần đây, kể cả khi khoảng chọn kết thúc ở quá khứ.
- **Sửa**: đóng đoạn đang mở tại `toMs` khi khoảng chọn kết thúc ở quá khứ; bỏ qua khoảng rỗng (`fromMs >= toMs`). Thêm 4 test edge case.

### 10. Đổi tên route nhầm khi refactor (PR #23)

- Tách `AlertDetail.vue` khỏi `AndonView` làm link tới trang máy dùng sai tên route. Bắt được khi chạy app bằng Playwright, trước khi commit; đã thêm test cho link.
- **Bài học**: refactor "không đổi hành vi" vẫn cần chạy app thật. Typecheck không bắt được tên route sai nếu route name là chuỗi.

### 11. Hai event cùng `sequence` khi bấm nhanh (PR #41)

- `enqueue` đọc bộ đếm, cộng 1, rồi mới ghi. Hai lần bấm sát nhau cùng đọc một giá trị, tạo hai event trùng `sequence`; server từ chối event sau và stream của Job bị chặn.
- **Bài học**: đọc–tăng–ghi trên storage bất đồng bộ phải chạy tuần tự (promise chain). Lấy `max(bộ đếm, sequence lớn nhất trong outbox)` để một lần ghi bộ đếm thất bại không làm dùng lại số cũ.

### 12. Event của người A gửi bằng token của người B (PR #41)

- PDA dùng chung theo ca: Operator A còn event chưa đồng bộ thì đăng xuất, B đăng nhập và sync gửi luôn event của A.
- **Bài học**: outbox phải lọc theo người tạo event. Thiết bị dùng chung là ràng buộc nghiệp vụ, không phải chi tiết UI.

### 13. Branch dựng trên `main` cũ làm CI hỏng lockfile (PR #43)

- `git fetch -q origin main` trong môi trường cloud không cập nhật `origin/main`; branch mới tạo từ `main` cũ, CI báo `ERR_PNPM_LOCKFILE_MISSING_DEPENDENCY`.
- **Bài học**: trước khi tạo branch, `git fetch origin` rồi kiểm tra `git log origin/main`. Sửa bằng cách merge `main` vào branch và sinh lại lockfile, không force-push.

### 14. Cảnh báo lỡ lúc mất kết nối không được báo (PR #44, #50)

- Sau reconnect, app mobile tải lại danh sách cảnh báo nhưng chỉ thay dữ liệu, không bật banner hay badge cho cảnh báo phát sinh lúc mất kết nối. Sửa lần đầu thì lại báo cả khi người dùng chỉ mở tab Cảnh báo.
- **Bài học**: phân biệt nguồn của snapshot: snapshot sau resync là "bù sự kiện đã lỡ", snapshot do người dùng mở trang thì không. Trạng thái chỉ được đi tới (OPEN → ACKNOWLEDGED → RESOLVED) để event đến muộn không kéo lùi.

### 15. Notification che màn hình điện thoại (PR #53)

- Web giữ tối đa 3 notification Andon; trên màn 412px chúng che gần hết trang. Chỉ phát hiện khi rà bản demo bằng viewport điện thoại.
- **Bài học**: giới hạn hiển thị phụ thuộc kích thước màn hình. Rà demo với cả desktop và phone cho từng role.

## Bài học về thiết kế

| Bài học | Từ đâu |
|---|---|
| Logic mà client và server phải đồng ý (state machine) đặt ở `contracts`, không chép tay | Review PR #16 → issue #20 |
| WebSocket chỉ mang delta; luôn resync bằng REST sau reconnect | ADR-0002 |
| Phân quyền ở client chỉ để UX; server mới là nơi kiểm tra | Review PR #13 |
| Output của LLM (AI review) phải được code kiểm lại, không dùng làm required check | Workflow Claude PR Review |
| Ghi các giới hạn đã biết vào tài liệu thay vì giấu (thẻ Andon không lọc theo line, timeline ngắn khi mock vừa chạy) | Guide 03 |
| Ảnh chụp kiểm thử nên đính kèm vào PR, không chỉ nằm ở nơi khác, để reviewer kiểm chứng được | Review PR #21, #24 |

## Giới hạn đã biết (chưa sửa, có lý do)

| Giới hạn | Lý do chấp nhận |
|---|---|
| Token lưu trong `localStorage` | Chấp nhận với mock; Phase 5 xem xét cookie `httpOnly` |
| Token WebSocket nằm trong query string | Trình duyệt không cho đặt header; Phase 5 tắt log query hoặc dùng ticket |
| So sánh độ mới bằng `updatedAt` (ms) | Đủ cho mock; backend thật nên có `version` |
| `/dashboard/timeline` trả mọi segment 24h | Mock nhỏ; dữ liệu thật cần phân trang hoặc downsample |
| Envelope WS không có tên kênh | Client suy ra từ payload; cần contract test khi có backend thật |
| `packages/contracts` chưa có test riêng cho `nextJobStatus` | Đang được test gián tiếp qua mock-server và web |
