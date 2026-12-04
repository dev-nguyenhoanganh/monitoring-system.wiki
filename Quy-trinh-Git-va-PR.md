# Quy trình Git và Pull Request

Quy tắc đầy đủ nằm trong [`.claude/rules/`](https://github.com/dev-nguyenhoanganh/monitoring-system/tree/main/.claude/rules) (Claude Code đọc các file này qua `CLAUDE.md`). Trang này tóm tắt để tra nhanh.

## Luồng làm việc

```text
Issue (#N) → branch <type>/<N>-<mô-tả> → commit "(#N) <type>: <message>" → PR → CI pass → review → Squash and merge → issue tự đóng
```

1. **Issue trước**: mọi thay đổi gắn với đúng một GitHub Issue. Không bịa issue ID. Issue template ở `.github/ISSUE_TEMPLATE/`.
2. **Branch**: `<type>/<issue-id>-<short-description>`, tiếng Anh, chữ thường, kebab-case. Ví dụ `feat/5-web-dashboard-foundation`.
3. **Commit**: `(#<issue-id>) <type>: <message>`, tiếng Anh, chữ thường, dạng mệnh lệnh, không dấu chấm cuối. Ví dụ `(#5) feat: add vue web dashboard foundation`.
4. **Trước khi mở PR**: `pnpm typecheck`, `pnpm test`, `pnpm build` (và `pnpm lint`, `pnpm spell`).
5. **PR**: title theo format commit; mô tả viết tiếng Việt theo template của đúng type trong `.github/PULL_REQUEST_TEMPLATE/`; có dòng `Closes #<issue-id>`.
6. **Review**: đọc diff đối chiếu acceptance criteria, chạy app với thay đổi UI, chờ CI pass, sửa review comment bằng commit mới trên cùng branch.
7. **Merge**: chỉ **Squash and merge**. PR title thành commit title trên `main`.

## Type

| Type | Dùng khi |
|---|---|
| `feat` | Tính năng mới |
| `fix` | Sửa lỗi |
| `docs` | Tài liệu |
| `style` | Format, không đổi logic |
| `refactor` | Tái cấu trúc, không thêm tính năng hay sửa lỗi |
| `perf` | Hiệu năng |
| `test` | Test |
| `build` | Build system, dependency |
| `ci` | CI/CD |
| `chore` | Việc phụ trợ |
| `revert` | Hoàn tác |

## Vì sao squash merge

- Mỗi PR thành **một commit** trên `main`, title gắn issue: `git log` của `main` đọc như changelog.
- Các commit "sửa review", "fix typo" trong PR không làm bẩn lịch sử `main`.
- Revert cả một tính năng chỉ cần revert một commit.

Ví dụ lịch sử `main` hiện tại:

```text
f3385db (#25) docs: describe timeline and waterfall charts in dashboard guide (#26)
53d1c33 (#19) feat: add machine status timeline and production waterfall charts (#24)
dde6e1f (#20) refactor: share job state machine and split andon/jobs views (#23)
```

## Ruleset của `main`

| Rule | Tác dụng |
|---|---|
| Bắt buộc PR (0 approval, chỉ squash) | Mọi thay đổi vào `main` qua PR squash |
| Chặn force push / xoá branch | Lịch sử `main` không bị viết lại |

Vì sao 0 approval: `gh` chạy dưới tài khoản của chính chủ repo, nên PR do Claude mở cũng đứng tên chủ repo, và GitHub không cho tác giả tự approve PR của mình. Hiện ruleset đang ở trạng thái **Disabled**, nhưng vẫn làm theo quy tắc.

## Mẹo

- Một PR một issue. Phát hiện việc khác trong lúc làm thì mở issue mới (ví dụ review PR #16 sinh ra issue #20).
- Commit `fix` trong một PR `feat` (sửa lỗi của chính code mới trong PR) vẫn hợp lệ, vì squash gộp lại; nên ghi rõ trong mô tả PR.
- Mục **Hướng dẫn review** ở cuối template để reviewer tự tick, người mở PR không tick.

Nguồn: `CLAUDE.md`, `.claude/rules/git-workflow.md`, `git-branch.md`, `git-commit.md`, `pull-request.md`.
