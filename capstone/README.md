# Academic Report — Hướng dẫn nhanh

## Bắt đầu (3 bước)

1. **Điền thông tin** trong `metadata.tex` — tên đồ án đã có sẵn, chỉ cần thêm
   dòng `\Student{Tên}{MSSV}` cho từng thành viên (nhiều người thì nhiều dòng),
   sửa tên GVHD ở `\Supervisor`, chuyên ngành ở `\Major`.
2. **Viết nội dung** trong `contents/` — mỗi file một chương, tóm tắt ở
   `abstract.tex`. Thêm chương: copy 1 file, đổi tên, rồi thêm dòng
   `\input{contents/ten-chuong}` vào `main.tex`.
3. Bấm **Typeset**. Xong.

## File nào để làm gì

| File | Dùng để |
|---|---|
| `metadata.tex` | thông tin bìa: tên đồ án, tác giả, GVHD, ngành... |
| `main.tex` | khung tổng — thêm/bỏ chương, bật/tắt mục tùy chọn |
| `contents/*.tex` | nội dung từng chương |
| `style/` | bìa và định dạng chung — ít khi cần sửa |
| `images/` | ảnh của bạn, ví dụ `images/chart.png` |

## Mẫu copy-paste

```latex
Trích dẫn:      \cite{key-trong-zotero}
Ảnh:            \includegraphics[width=.5\linewidth]{images/chart.png}
Đặt nhãn:       \label{fig:vidu}   % đặt sau \caption
Tham chiếu:     \cref{fig:vidu}    % tự thành "hình 3.1", số tự cập nhật

\begin{equation}\label{eq:vidu}
  E = mc^2
\end{equation}
```

Bảng và code mẫu có sẵn trong `contents/04-results.tex` — mở ra copy.

## Mẹo

- **Trích dẫn Zotero**: mở panel Cite trong Aldine → sync thư viện →
  `\cite{key}` trong bài.
- **Tiếng Việt** gõ trực tiếp. **Tiếng Trung**: `\zhHans{计算机}` (giản thể),
  `\zhHant{電腦}` (phồn thể).
- **Bật/tắt mục** (lời cảm ơn, danh sách hình, phụ lục...): tìm các dòng
  `% \input{...}` trong `main.tex`, bỏ dấu `%` để bật.
- **Dán từ Word**: copy nội dung, dán vào chỗ cần trong chế độ **Visual** —
  Aldine tự chuyển bold/heading/bảng/công thức sang LaTeX.
- **Compile lỗi**: mở tab **Fix** — AI chỉ lỗi và đề xuất sửa, bấm Apply.
