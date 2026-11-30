# aldine-templates

Template repository cho Aldine (server nhà). Listed qua `TEMPLATE_REPOS`.

- `vn-report/` — Báo cáo tiếng Việt (khung HCMUT). Nguồn: starter project.

## Sửa template

Commit + push vào repo này, rồi bấm **Refresh templates** trong hộp thoại
New project của Aldine (hoặc chờ ~10 phút tự refresh). Project đã tạo từ
template cũ không bị ảnh hưởng — template chỉ áp dụng cho project mới.

## Placeholders (Aldine tự thay khi tạo project)

- `{{PROJECT_NAME}}` — tên đặt trong hộp thoại New project
- `{{AUTHOR}}` — tên hiển thị của account đang đăng nhập
- `{{DATE}}` / `{{YEAR}}` — hôm nay
