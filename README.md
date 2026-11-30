# HCMUT CSE Academic Templates for Aldine

## Cài đặt một lần vào Template Gallery

1. Giải nén ZIP này, tạo Git repository riêng (khuyến nghị private vì logo và style lấy từ tài liệu gốc), đưa toàn bộ thư mục `templates/` cùng README này lên repository. Không đưa file ZIP thay cho cây thư mục đã giải nén.
2. Nếu Aldine có tài khoản và bật Personal templates: Account settings → Personal templates → Add template repository. Điền HTTPS clone URL, branch `main` (hoặc branch của bạn), folder `templates`. Với repo private, kết nối Git host trong Account settings trước.
3. Nếu quản lý Aldine bằng Docker/self-hosted, có thể dùng biến môi trường của app server:

```yaml
TEMPLATE_REPOS: '[{"id":"hcmut","label":"HCMUT Academic","url":"https://github.com/YOUR-ACCOUNT/YOUR-REPO.git","ref":"main","path":"templates"}]'
```

Với GitHub private repo, bổ sung `"tokenEnv":"TEMPLATE_REPO_HCMUT_TOKEN","user":"x-access-token"` trong object và đặt biến `TEMPLATE_REPO_HCMUT_TOKEN` là read-only token ở môi trường server. Không commit token. Khởi động lại app server sau khi đổi cấu hình môi trường; sau đó Refresh templates để lấy các thay đổi về sau.

4. New project → chọn **HCMUT CSE — Academic Thesis · Zotero / EN–VI–中文** → đặt tên → Create. Project title, author (nếu có) và year được Aldine thay thế lúc tạo. Mở `metadata.tex` để điền phần còn lại, rồi viết vào `contents/`.

Tài liệu Aldine: https://github.com/trahloff/Aldine/blob/main/templates/README.md

## Dùng không cần gallery

Dùng ZIP project riêng (đã thay token bằng dữ liệu mẫu) để import vào Aldine, mở `metadata.tex` rồi chỉnh lại. ZIP gallery này không phải ZIP project để import trực tiếp.

## Phạm vi và kiểm thử

- Giữ cấu trúc 7 chương, logo HCMUT và bộ style TikZ/listings từ tài liệu được cung cấp. Không mang theo lịch sử Git, nội dung nghiên cứu, tác giả, mã số sinh viên, dữ liệu đánh giá hay file build cũ.
- Sửa giãn dòng trùng, căn lề bảng, TOC và PDF anchors, metadata cố định, các danh sách và listing nhiều trang. Thay chapter heading trang trí bằng hierarchy tối giản, giữ font Latin Modern của gốc; bìa giữ nhận diện nhưng giảm độ dày đường viền và dùng title case.
- Kiểm thử pdfLaTeX + Biber bằng latexmk trên TeX Live 2025: bản mẫu 17 trang; stress test 20 trang với tiêu đề dài, ký tự & và _, tác giả trống, instructor, appendix, listing 120 dòng. Log ở lượt cuối không có warning/overfull/underfull. Không kiểm thử trên instance Aldine của bạn.
- Mẫu đa ngôn ngữ, không phải mẫu chính thức được HCMUT xác nhận. Kiểm tra quy định của khoa trước khi nộp. Không gán giấy phép công khai cho tài sản logo/style chưa rõ quyền sử dụng.

## v1.1 — Zotero, tiếng Việt và tiếng Trung

- Mở `metadata.tex`, chọn `ReportLanguage` bằng `en`, `vi`, `zh` hoặc `zh-Hant`. Giữ pdfLaTeX và Biber.
- `zotero.bib` được Aldine đồng bộ, `references.bib` dành cho nguồn thủ công. Hướng dẫn chi tiết trong README của template.
- Compiler Aldine medium hiện không có CJK; đặt `ALDINE_TEXLIVE=-full` trong `.env` và cập nhật compiler trước khi sử dụng.
- Biên dịch thử trên TeX Live với 4 chế độ, cả dữ liệu Zotero tiếng Anh, Việt và hai bộ chữ Hán. Không kiểm thử đăng nhập hay đồng bộ trực tiếp trên instance Aldine của bạn.

---

## Repo này (đã cài vào Aldine của tien0246)

- Đã list qua `TEMPLATE_REPOS` trong docker-compose, mọi account thấy trong
  gallery dưới nhãn **Mẫu tiếng Việt**.
- Layout ở đây là **flat**: thư mục template nằm ngay gốc repo (`hcmut-capstone/`),
  không cần `"path"` trong cấu hình.
- Sửa template: commit + push vào đây → Aldine tự refresh trong ~10 phút, hoặc
  bấm **Refresh templates** trong hộp thoại New project.
