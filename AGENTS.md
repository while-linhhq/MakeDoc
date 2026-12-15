# MakeDocs — Quy trình & Quy tắc làm tài liệu cho Project Manager

Workspace chuẩn cho **IT/Software Project Manager (PM)** theo mô hình **1 repo = 1 dự án** (5 giai đoạn vòng đời dự án), hỗ trợ xuất tài liệu Office (`.docx`, `.xlsx`, `.pptx`, `.pdf`) và Google Docs/Sheets/Slides/Drive qua 4 plugin chính chủ Antigravity.

---

## 1. Cấu trúc thư mục & Quy tắc lưu trữ

| Thư mục | Vai trò | Quy tắc |
| :--- | :--- | :--- |
| `00-references/` | Tài liệu đầu vào: RFP, brief, hợp đồng, ghi chú thô, số liệu | **Chỉ đọc** — không sửa đè file gốc |
| `01-initiation/` | Hồ sơ khởi tạo đã chốt (`Project Charter`, `Kick-off Deck`) | Lưu bản Markdown nguồn đã chốt |
| `02-planning/` | Hồ sơ kế hoạch đã chốt (`PRD/Scope`, `WBS`, `RACI`, `Comm Plan`) | Lưu bản Markdown nguồn đã chốt |
| `03-execution/` | Tài liệu thực thi (`MOM`, `Sprint/Release Notes`) | Lưu bản Markdown nguồn đã chốt |
| `04-monitoring/` | Theo dõi & kiểm soát (`Weekly Status Report`, `RAID Log`, `CR`) | Lưu bản Markdown nguồn đã chốt |
| `05-closing/` | Đóng dự án (`UAT Summary`, `Handover`, `Nghiệm thu`, `Post-mortem`) | Lưu bản Markdown nguồn đã chốt |
| `templates/` | 10 file mẫu chuẩn PM (`01-*.md` → `10-*.md`) | Không sửa đè trừ khi cải tiến mẫu chung |
| `drafts/` | Bản nháp đang soạn hoặc chờ duyệt | Đặt tên `YYYY-MM-DD_<loai-tai-lieu>_<ten-ngan>.md` |
| `outputs/` | Thành phẩm xuất ra (`.docx`, `.xlsx`, `.pptx`, `.pdf`) | Đặt tên đồng bộ với bản nháp / bản chốt |

- **Quy tắc đặt tên file:** `YYYY-MM-DD_<loai-tai-lieu>_<ten-ngan>.<ext>` (ví dụ: `2026-12-15_mom_sprint-04-review.md`, `2026-12-15_weekly-report_w50.docx`).
- **Dọn file trung gian:** Xoá ảnh render kiểm tra slide, thư mục giải nén XML, script tạm sau khi hoàn tất — không để rác ở thư mục gốc.

---

## 2. Quy trình làm tài liệu chuẩn cho PM (4 bước)

### Bước 1 — Chọn mẫu & Chốt nội dung (`templates/` + `doc-coauthoring`)
- Đối chiếu loại tài liệu cần tạo với bộ mẫu chuẩn trong `templates/` (`01` → `10`) và tài liệu nguồn trong `00-references/` (nếu có).
- Dùng skill `doc-coauthoring` với tài liệu quan trọng/nhiều thông số (`Project Charter`, `PRD`, `Change Request`, `UAT & Post-mortem`) và lưu bản nháp vào `drafts/`.
- Bỏ qua `doc-coauthoring` với tài liệu nhanh/ngắn (biên bản họp `MOM`, báo cáo tuần quen thuộc, email, tin nhắn).

### Bước 2 — Gọt văn phong tiếng Việt (`viet-nhu-nguoi`)
- Áp dụng skill `viet-nhu-nguoi` cho mọi tài liệu tiếng Việt (báo cáo, MOM, PRD, slide, email) để câu chữ rõ ràng, bỏ giọng AI.
- **Giữ nguyên tuyệt đối** tên riêng, mã ticket/CR/rủi ro, số liệu, KPI, mốc thời gian, thuật ngữ kỹ thuật và mức độ chắc chắn từ nguồn / người dùng cung cấp.

### Bước 3 — Lưu bản chốt & Xuất thành phẩm
- Khi nội dung Markdown đã chốt, lưu bản nguồn vào đúng thư mục giai đoạn (`01-initiation/` → `05-closing/`), đồng thời xuất theo nhánh đích:

#### Nhánh A — File Office cục bộ / OneDrive (lưu vào `outputs/`)
- **Word (`.docx`, `.dotx`):** dùng skill `docx` (Charter, PRD, MOM, Báo cáo tuần, CR, Nghiệm thu).
- **Excel (`.xlsx`, `.csv`):** dùng skill `xlsx` (WBS, RACI, RAID Log, UAT Test Cases — luôn dùng công thức Excel thật thay vì hardcode số; kiểm tra lỗi công thức trước khi giao).
- **PowerPoint (`.pptx`):** dùng skill `pptx` (Kick-off Deck, Weekly/Executive Deck — kiểm tra bố cục trực quan qua ảnh render trước khi giao).
- **PDF (`.pdf`):** dùng skill `pdf` (Hồ sơ gửi khách hàng / biên bản nghiệm thu ký chốt).

#### Nhánh B — Google Docs / Sheets / Slides / Drive
- Dùng 4 plugin chính chủ của Antigravity Marketplace (OAuth 1 chạm cho tài khoản cá nhân):
  - Google Docs: `gdocs`
  - Google Sheets: `gsheets`
  - Google Slides: `gslides`
  - Google Drive: `gdrive`

### Bước 4 — Rà soát & bàn giao
- Đối chiếu lại số liệu, mốc ngày, mã định danh, tên người phụ trách và đường dẫn file trong `outputs/`.
- **Luôn hỏi xác nhận** trước khi thực hiện thao tác ghi, sửa, xoá, upload hoặc chia sẻ lên Google Drive/Docs/Sheets/Slides.

---

## 3. Quy tắc an toàn

- Không lưu, commit hoặc in ra secret, OAuth token, file credentials (`client_secret.json`, `credentials.json`, `.env`).
- Khi cần sửa file từ OneDrive, làm việc trên bản `.docx`/`.xlsx`/`.pptx` cục bộ trong `outputs/` rồi để người dùng upload đè (Replace) hoặc đồng bộ sau.
