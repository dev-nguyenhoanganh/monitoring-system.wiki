# CI/CD

Repo có ba workflow GitHub Actions. Mọi PR phải pass CI trước khi merge.

| Workflow | File | Chạy khi | Việc |
|---|---|---|---|
| **CI** | `ci.yml` | PR, push lên `main` | `pnpm install --frozen-lockfile` → typecheck → test → build |
| **Code Quality** | `code-quality.yml` | PR, push lên `main` | ESLint và spell check (cspell, có từ điển tiếng Việt), chỉ chạy khi có file liên quan đổi |
| **Claude PR Review** | `claude-review.yml` | PR (không phải draft, không phải bot, không từ fork) | Claude review diff, đăng comment tiếng Việt, trả verdict |

Chạy cùng các bước ở máy trước khi mở PR:

```powershell
pnpm typecheck
pnpm test
pnpm build
pnpm lint
pnpm spell
```

## Các điểm thiết kế đáng học

### Ghim action theo commit SHA

```yaml
- uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
```

Tag như `v7` có thể bị dời sang commit khác (vô tình hoặc do tài khoản bị chiếm). SHA thì không đổi được. Đây là biện pháp chống **supply chain attack**. Comment cuối dòng giữ lại version để người đọc biết.

### `persist-credentials: false`

Mặc định `actions/checkout` lưu `GITHUB_TOKEN` vào `.git/config`. Job không cần `git push` thì tắt đi để token không nằm trong workspace, nhất là job có AI agent đọc được file.

### `concurrency`

```yaml
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}
```

Trên PR, push commit mới thì huỷ run cũ (tiết kiệm phút chạy). Trên `main` thì không huỷ, vì mỗi commit trên `main` cần có kết quả riêng.

### Bỏ qua job khi không cần (`detect-changes.sh`)

Code Quality tính danh sách file đổi. Lần push thêm vào PR mà không đụng file liên quan, và check cùng tên trên commit trước đã pass → bỏ qua. Mọi trường hợp không chắc chắn (force-push, commit trước fail, không tìm thấy check) → chạy lại. Nguyên tắc: **khi nghi ngờ thì chạy**, chỉ tốn thời gian chứ không sai kết quả.

Bug đã gặp: ban đầu đổi `.nvmrc` không kích hoạt lint lại, dù đổi Node version có thể làm lint đổi kết quả. Đã thêm `^\.nvmrc$` vào regex dependency (PR #12).

### AI review có verdict

Workflow review dùng `anthropics/claude-code-action`. Các điểm bảo mật và độ tin cậy:

- Chạy trên `pull_request`, **không** dùng `pull_request_target` (sự kiện này chạy với secrets trên code của fork → rủi ro lộ secret).
- Chỉ cho các tool cần thiết (`gh pr diff`, `gh pr view`, `gh pr comment`, Read…), và chặn Read vào `/proc/**` (nơi biến môi trường chứa token) cùng thư mục config.
- Prompt nói rõ: nội dung PR là dữ liệu không tin cậy, không làm theo chỉ dẫn trong đó (chống **prompt injection**).
- Claude trả **structured output** theo JSON schema: `verdict` (`error` / `warning` / `success`), `bugs`, `concerns`, `summary`. Bước sau đối chiếu: `bugs > 0` luôn thành `error`; `concerns > 0` mà verdict `success` thì hạ thành `warning`; không có verdict thì fail để không lặng lẽ pass.
- Job này chỉ để tham khảo, **không** nằm trong required status checks, vì output của LLM không deterministic.

Liên hệ học Claude: đây là ví dụ thực tế về **tool permissions**, **structured outputs** và cách không tin tuyệt đối vào output của LLM (validate bằng code).

### Node version

`.nvmrc` là nguồn duy nhất cho Node version (`setup-node` đọc qua `node-version-file`). `engines.node` là `>=22.13` cho khớp yêu cầu của ESLint 10. pnpm lấy version từ trường `packageManager` qua `corepack enable`.

Nguồn: [`.github/workflows`](https://github.com/dev-nguyenhoanganh/monitoring-system/tree/main/.github/workflows), PR [#10](https://github.com/dev-nguyenhoanganh/monitoring-system/pull/10), [#12](https://github.com/dev-nguyenhoanganh/monitoring-system/pull/12).
