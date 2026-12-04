# Auth: JWT và Refresh token (FR-01)

## Hai loại token

| Token | Sống bao lâu (mock) | Dùng để | Gửi ở đâu |
|---|---|---|---|
| **Access token** (JWT) | 15 phút (60 giây khi `--chaos`) | Chứng minh "tôi là ai, role gì" cho từng request | Header `Authorization: Bearer <token>` |
| **Refresh token** | 7 ngày | Đổi lấy access token mới khi cái cũ hết hạn | Body của `POST /auth/refresh` |

Vì sao tách hai loại: access token ngắn hạn nên nếu bị lộ thì thiệt hại có giới hạn thời gian; server không cần tra database cho mỗi request vì JWT tự chứa claims (`sub`, `roles`, `factoryIds`) và có chữ ký. Refresh token dài hạn nhưng chỉ đi tới một endpoint.

**Refresh token rotation**: mỗi lần refresh, server trả **cặp token mới** và vô hiệu refresh token cũ. Nếu refresh token bị đánh cắp và kẻ gian dùng trước, lần dùng tiếp theo của người thật sẽ thất bại và lộ ra sự bất thường.

## Luồng trong web app

1. Login → lưu `accessToken`, `refreshToken`, `user` vào Pinia và `localStorage` (key `fp.session`).
2. Mỗi request gắn `Authorization: Bearer <accessToken>` (Axios interceptor).
3. Server trả `401 TOKEN_EXPIRED` → interceptor gọi `/auth/refresh` **một lần duy nhất**, dù nhiều request cùng lỗi; các request khác chờ chung một promise. Lưu cặp token mới rồi gửi lại từng request.
4. Refresh trả 401 `INVALID_REFRESH_TOKEN`, hoặc request bị `401 UNAUTHENTICATED` → xoá session, về `/login?redirect=<trang cũ>&expired=1`.
5. Refresh lỗi tạm thời (mạng/5xx) → thử lại 1 lần, **không** đăng xuất.

## Single-flight refresh: vì sao quan trọng

Dashboard mở ra gọi 5–6 request song song. Nếu token vừa hết hạn, cả 6 cùng nhận 401. Cách làm ngây thơ là mỗi request tự refresh:

```text
req1 → 401 → refresh(R1) → nhận R2, server huỷ R1
req2 → 401 → refresh(R1) → R1 đã bị huỷ → 401 INVALID_REFRESH_TOKEN → đăng xuất!
```

Vì có rotation, request thứ hai dùng refresh token cũ và bị từ chối. **Single-flight** giữ một promise refresh duy nhất đang bay:

```ts
let refreshing: Promise<string> | null = null;
function refreshAccessToken() {
  refreshing ??= doRefresh().finally(() => { refreshing = null; });
  return refreshing; // mọi caller chờ cùng một promise
}
```

WebSocket client dùng **chung** hàm `refreshAccessToken()` này khi server đóng socket với mã `4401`/`4402`, nên HTTP và WS không giẫm lên nhau.

Tự thử: `$env:TOKEN_TTL_SEC=10; pnpm mock` rồi `pnpm web`, thao tác bình thường và xem tab Network: có `/auth/refresh` nhưng không bị đá ra.

## Phân quyền ở client

- `router/access.ts` là hàm thuần quyết định role nào vào route nào, có unit test. Guard của router gọi hàm này.
- Menu lọc theo role; gõ thẳng URL không được phép → trang 403.
- Phân quyền ở client chỉ để **trải nghiệm**. Server mới là nơi kiểm tra thật (operator gọi API máy không được giao vẫn bị từ chối).

## Lưu ý bảo mật đã ghi nhận

| Vấn đề | Hiện tại | Khi có backend thật (Phase 5) |
|---|---|---|
| Token trong `localStorage` | Nếu có XSS, script độc đọc được refresh token. Chấp nhận với mock | Cân nhắc refresh token trong cookie `httpOnly` + `SameSite`, ghi ADR |
| `redirect` sau login | `safeRedirect` chỉ chấp nhận đường dẫn nội bộ; chặn `//evil.com`, `/\evil.com`, ký tự điều khiển | Giữ nguyên |
| Logout khi token đã hết hạn | Logout gửi kèm token nhưng bỏ qua 401 (`ignoreAuthErrors`) để không kích hoạt luồng "hết phiên" | Giữ nguyên |
| Token trong query WebSocket | Xem [Realtime WebSocket](Realtime-WebSocket) | Tắt log query string, hoặc dùng ticket ngắn hạn |

> **Open redirect**: lỗi khi app redirect tới URL lấy từ tham số mà không kiểm tra, cho phép kẻ gian gửi link `.../login?redirect=https://evil.com` trông như link thật. Trình duyệt hiểu `/\evil.com` giống `//evil.com` (protocol-relative URL), nên chỉ kiểm tra "bắt đầu bằng `/`" là chưa đủ.

Nguồn: [`apps/web/README.md`](https://github.com/dev-nguyenhoanganh/monitoring-system/blob/main/apps/web/README.md#luồng-token-fr-01), review PR [#13](https://github.com/dev-nguyenhoanganh/monitoring-system/pull/13).
