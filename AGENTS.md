# MakeDocs — Quy trình & Quy tắc làm tài liệu

Workspace dùng để soạn thảo, biên tập và xuất tài liệu (Word, Excel, PowerPoint, PDF và Google Docs/Sheets/Slides/Drive qua plugin chính chủ Antigravity hoặc `gws` CLI).

---

## 1. Cấu trúc thư mục & Quy tắc lưu trữ

| Thư mục | Vai trò | Quy tắc |
| :--- | :--- | :--- |
| `references/` | Tài liệu nguồn, số liệu đầu vào | **Chỉ đọc** — không sửa đè file gốc |
| `templates/` | File mẫu (`.docx`, `.dotx`, `.xlsx`, `.pptx`, dàn ý `.md`) | Không sửa đè trừ khi được yêu cầu |
| `drafts/` | Bản nháp Markdown & dàn ý | Đặt tên `YYYY-MM-DD_<ten-tai-lieu>.md` |
| `outputs/` | Thành phẩm cuối (`.docx`, `.xlsx`, `.pptx`, `.pdf`) | Đặt tên đồng bộ với bản nháp trong `drafts/` |

- **Dọn file trung gian:** Xoá ảnh render kiểm tra slide, thư mục giải nén XML, script tạm sau khi hoàn tất — không để rác ở thư mục gốc.

---

## 2. Quy trình làm tài liệu chuẩn (4 bước)

### Bước 1 — Lên khung & chốt nội dung (`doc-coauthoring`)
- Dùng skill `doc-coauthoring` cho tài liệu dài hoặc cần độ chặt chẽ cao (báo cáo, proposal, spec, PRD, RFC) và lưu bản nháp vào `drafts/`.
- Bỏ qua bước này với yêu cầu ngắn/gấp (email, tin nhắn, sửa nhanh).

### Bước 2 — Gọt văn phong tiếng Việt (`viet-nhu-nguoi`)
- Áp dụng skill `viet-nhu-nguoi` cho mọi nội dung tiếng Việt (văn bản, báo cáo, email, slide) để câu chữ tự nhiên, bỏ giọng AI.
- **Giữ nguyên tuyệt đối** tên riêng, số liệu, mốc thời gian, thuật ngữ và mức độ chắc chắn từ tài liệu nguồn / người dùng cung cấp.

### Bước 3 — Xuất thành phẩm theo nhánh đích

#### Nhánh A — File Office cục bộ / OneDrive (lưu vào `outputs/`)
- **Word (`.docx`, `.dotx`):** dùng skill `docx`.
- **Excel (`.xlsx`, `.csv`):** dùng skill `xlsx` (luôn dùng công thức Excel thật thay vì hardcode số; kiểm tra lỗi công thức trước khi giao).
- **PowerPoint (`.pptx`):** dùng skill `pptx` (kiểm tra bố cục trực quan qua ảnh render trước khi giao).
- **PDF (`.pdf`):** dùng skill `pdf`.

#### Nhánh B — Google Docs / Sheets / Slides / Drive / Forms
- **Ưu tiên 1 (Mặc định cho tài khoản cá nhân):** Dùng 4 plugin chính chủ của Antigravity Marketplace (`gdocs`, `gsheets`, `gslides`, `gdrive`) — kết nối OAuth 1 chạm qua trình duyệt, không cần cấu hình Google Cloud Project.
- **Ưu tiên 2 (Dự phòng CLI / Google Forms / batch script):** Dùng `gws` CLI qua các skill `gws-*` đã cài (luôn đọc `gws-shared` trước rồi chọn `gws-docs*`, `gws-sheets*`, `gws-slides`, `gws-drive*`, `gws-forms`). Nếu `gws auth status` báo `auth_method: none`, dừng thao tác `gws` và nhắc người dùng chạy cấu hình OAuth cá nhân (`gws auth login -s drive,docs,sheets,slides,forms`) thay vì chạy lặp lệnh lỗi.

### Bước 4 — Rà soát & bàn giao
- Đối chiếu lại số liệu, tên riêng và đường dẫn file thành phẩm trong `outputs/`.
- **Luôn hỏi xác nhận** trước khi thực hiện thao tác ghi, sửa, xoá, upload hoặc chia sẻ lên Google Drive/Docs/Sheets/Slides (cả qua plugin lẫn `gws`); ưu tiên `--dry-run` khi dùng CLI hỗ trợ.

---

## 3. Quy tắc an toàn

- Không lưu, commit hoặc in ra secret, OAuth token, file credentials (`client_secret.json`, `credentials.json`, `.env`).
- Khi cần sửa file từ OneDrive, làm việc trên bản `.docx`/`.xlsx`/`.pptx` cục bộ trong `outputs/` rồi để người dùng upload đè (Replace) hoặc đồng bộ sau.
