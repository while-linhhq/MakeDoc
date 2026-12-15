# MakeDocs

Workspace chuẩn hoá quy trình soạn thảo, biên tập và xuất tài liệu chuyên nghiệp với **Google Antigravity** (hỗ trợ cả file Office cục bộ/OneDrive lẫn Google Docs, Sheets, Slides, Drive).

## Cấu trúc thư mục

| Thành phần | Vai trò |
| :--- | :--- |
| `AGENTS.md` | Quy tắc và quy trình làm tài liệu 4 bước cho agent |
| `.agents/skills/` | 16 Antigravity skills phục vụ viết, biên tập, xuất file Office & Google Workspace |
| `references/` | Tài liệu nguồn, số liệu đầu vào (chỉ đọc, không sửa đè) |
| `templates/` | File mẫu (`.docx`, `.dotx`, `.xlsx`, `.pptx`, dàn ý `.md`) |
| `drafts/` | Bản nháp Markdown & dàn ý (`YYYY-MM-DD_<ten-tai-lieu>.md`) |
| `outputs/` | Thành phẩm cuối (`.docx`, `.xlsx`, `.pptx`, `.pdf`) |
| `skills-lock.json` | File khoá phiên bản các skill cài qua `npx skills` |

## Quy trình làm tài liệu (4 bước)

1. **Lên khung & chốt nội dung (`doc-coauthoring`):** Dùng cho báo cáo, proposal, spec, PRD, RFC; lưu bản nháp vào `drafts/` (bỏ qua nếu là email hoặc chỉnh sửa nhanh).
2. **Gọt văn phong tiếng Việt (`viet-nhu-nguoi`):** Viết tự nhiên, bỏ giọng AI; giữ nguyên tuyệt đối tên riêng, số liệu, mốc thời gian và thuật ngữ từ nguồn.
3. **Xuất thành phẩm theo nhánh đích:**
   - **Nhánh A — Office cục bộ / OneDrive (`outputs/`):** dùng `docx`, `xlsx` (công thức Excel thật), `pptx` (kiểm tra bố cục qua ảnh render), `pdf`.
   - **Nhánh B — Google Docs / Sheets / Slides / Drive:**
     - *Mặc định (tài khoản cá nhân):* dùng 4 plugin chính chủ Antigravity (`gdocs`, `gsheets`, `gslides`, `gdrive`) — đăng nhập OAuth 1 chạm, không cần tạo Google Cloud Project.
     - *Dự phòng CLI / Google Forms / batch script:* dùng `gws` CLI cùng bộ skill `gws-*`.
4. **Rà soát & bàn giao:** Đối chiếu lại số liệu, tên riêng và hỏi xác nhận trước khi ghi, sửa, xoá hoặc upload lên cloud.

## Danh sách 16 Skills đã cài (`.agents/skills/`)

- **Office & Quy trình ([anthropics/skills](https://github.com/anthropics/skills)):** `docx`, `xlsx`, `pptx`, `pdf`, `doc-coauthoring`
- **Văn phong tiếng Việt ([anhnx000/viet-nhu-nguoi](https://github.com/anhnx000/viet-nhu-nguoi)):** `viet-nhu-nguoi`
- **Google Workspace CLI dự phòng ([googleworkspace/cli](https://github.com/googleworkspace/cli)):** `gws-shared`, `gws-docs`, `gws-docs-write`, `gws-sheets`, `gws-sheets-read`, `gws-sheets-append`, `gws-slides`, `gws-drive`, `gws-drive-upload`, `gws-forms`

## Thiết lập nhanh trên máy mới

1. **Clone repo:**
   ```bash
   git clone git@github.com:while-linhhq/MakeDoc.git
   cd MakeDoc
   ```

2. **Cài 4 plugin Google chính chủ cho Antigravity (OAuth 1 chạm, không cần GCP):**
   ```bash
   agy plugin install gdocs && agy plugin install gsheets && agy plugin install gslides && agy plugin install gdrive
   ```
   *(Hoặc mở `/plugin` trong CLI để cài trực tiếp và đăng nhập OAuth qua trình duyệt.)*

3. **Nạp / cập nhật skills trong Antigravity CLI:**
   - Chạy `/skills reload` trong phiên CLI (hoặc mở cuộc trò chuyện mới).
   - Cập nhật skill khi cần: `npx skills update`.

4. **Công cụ phụ trợ tuỳ chọn:**
   - *Office cục bộ:* LibreOffice, `pdftoppm` (render kiểm tra slide/PDF), `pandoc`, các gói Python (`openpyxl`, `python-pptx`, `pypdf`, `pdfplumber`) và Node (`docx`, `pptxgenjs`).
   - *Nếu dùng nhánh dự phòng `gws` CLI (Google Forms / script hàng loạt):* cần cài `@googleworkspace/cli` (`gws`) và cấu hình OAuth Client trong `~/.config/gws/client_secret.json`, sau đó chạy `gws auth login -s drive,docs,sheets,slides,forms`.

## Quy tắc an toàn

- Không commit hoặc in ra secret, OAuth token, file credentials (`client_secret.json`, `credentials.json`, `.env`).
- Khi cần sửa file từ OneDrive, làm việc trên bản `.docx`/`.xlsx`/`.pptx` cục bộ trong `outputs/` rồi upload đè (Replace) hoặc đồng bộ sau.
