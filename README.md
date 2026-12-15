# MakeDocs — PM Starter Kit

Bộ khung thư mục, biểu mẫu chuẩn và quy trình làm tài liệu dành cho **IT / Software Project Manager (PM)** sử dụng cùng **Google Antigravity** (mô hình **1 repo = 1 dự án**).

Clone repo này về cho mỗi dự án mới là có sẵn cấu trúc 5 giai đoạn vòng đời dự án, 10 file mẫu chuẩn PM, bộ skill xuất Word/Excel/PowerPoint/PDF và kết nối Google Docs/Sheets/Slides/Drive.

---

## Cấu trúc thư mục dự án

```text
MakeDoc/
├── AGENTS.md               # Quy trình & quy tắc làm tài liệu 4 bước cho Antigravity
├── 00-references/          # Tài liệu đầu vào (RFP, brief, hợp đồng, ghi chú — chỉ đọc)
├── 01-initiation/          # Bản chốt giai đoạn Khởi tạo (Charter, Kick-off)
├── 02-planning/            # Bản chốt giai đoạn Kế hoạch (PRD, WBS, RACI, Comm Plan)
├── 03-execution/           # Tài liệu Thực thi (Biên bản họp MOM, Release Notes)
├── 04-monitoring/          # Theo dõi & Kiểm soát (Báo cáo tuần, RAID Log, Change Request)
├── 05-closing/             # Kết thúc & Bàn giao (UAT, Handover, Nghiệm thu, Post-mortem)
├── templates/              # 10 file mẫu chuẩn PM dùng sẵn
├── drafts/                 # Bản nháp đang soạn thảo (YYYY-MM-DD_<loai>_<ten>.md)
├── outputs/                # Thành phẩm xuất ra (.docx, .xlsx, .pptx, .pdf)
├── .agents/skills/         # 6 Antigravity workspace skills
└── skills-lock.json        # Khoá phiên bản skills
```

---

## 10 Biểu mẫu chuẩn PM trong `templates/`

| File mẫu | Giai đoạn | Định dạng xuất gợi ý |
| :--- | :--- | :--- |
| `01-project-charter.md` — Điều lệ dự án | `01-initiation/` | `.docx` / Google Docs |
| `02-kickoff-deck-outline.md` — Dàn ý Kick-off Deck (9 slides) | `01-initiation/` | `.pptx` / Google Slides |
| `03-prd-scope.md` — PRD & Đặc tả phạm vi sản phẩm | `02-planning/` | `.docx` / Google Docs |
| `04-wbs-raci-plan.md` — Kế hoạch WBS, RACI & Communication Plan | `02-planning/` | `.xlsx` / Google Sheets + `.docx` |
| `05-meeting-minutes.md` — Biên bản họp (MOM) | `03-execution/` | `.docx` / Google Docs |
| `06-release-notes.md` — Ghi chú phát hành (Sprint / Release Notes) | `03-execution/` | Markdown / `.docx` / `.pdf` |
| `07-weekly-status-report.md` — Báo cáo tiến độ tuần (RAG Status) | `04-monitoring/` | `.docx` / `.pptx` / Google Docs |
| `08-raid-log.md` — Quản lý Risks, Assumptions, Issues, Dependencies | `04-monitoring/` | `.xlsx` / Google Sheets |
| `09-change-request.md` — Phiếu Yêu cầu Thay đổi (Change Request) | `04-monitoring/` | `.docx` / Google Docs |
| `10-uat-closure-postmortem.md` — Nghiệm thu UAT, Bàn giao & Post-mortem | `05-closing/` | `.docx` / `.pdf` / `.xlsx` |

---

## Bắt đầu nhanh cho dự án mới

1. **Clone repo cho dự án mới** *(hoặc bấm **Use this template** trên GitHub)*:
   ```bash
   git clone git@github.com:while-linhhq/MakeDoc.git <ten-du-an>
   cd <ten-du-an>
   ```

2. **Cài 4 plugin Google chính chủ cho Antigravity** *(OAuth 1 chạm cho tài khoản cá nhân, không cần Google Cloud Project)*:
   ```bash
   agy plugin install gdocs && agy plugin install gsheets && agy plugin install gslides && agy plugin install gdrive
   ```
   *(Mở `/plugin` trong Antigravity CLI hoặc chạy thử tác vụ Google để đăng nhập OAuth qua trình duyệt.)*

3. **Nạp skills & đưa tài liệu nguồn vào dự án:**
   - Chạy `/skills reload` trong Antigravity CLI (hoặc mở cuộc trò chuyện mới).
   - Đặt brief, RFP, tài liệu khách hàng gửi vào `00-references/`.

4. **Ví dụ cách ra lệnh cho agent:**
   - *"Đọc brief trong `00-references/`, dùng mẫu `01-project-charter.md` và skill `doc-coauthoring` để cùng tôi chốt Project Charter rồi xuất ra `.docx` vào `outputs/`."*
   - *"Từ ghi chú họp trong `drafts/`, viết biên bản MOM theo `05-meeting-minutes.md`, gọt lại bằng `viet-nhu-nguoi` và tạo Google Doc giúp tôi."*
   - *"Chuyển bảng trong `08-raid-log.md` thành file Excel 4 tab trong `outputs/` có sẵn công thức tính điểm rủi ro."*

---

## Skills & Plugins đang dùng

- **6 Workspace Skills (`.agents/skills/`):**
  - *Office & Quy trình ([anthropics/skills](https://github.com/anthropics/skills)):* `docx`, `xlsx`, `pptx`, `pdf`, `doc-coauthoring`
  - *Văn phong tiếng Việt ([anhnx000/viet-nhu-nguoi](https://github.com/anhnx000/viet-nhu-nguoi)):* `viet-nhu-nguoi`
- **4 Official Google Plugins (Antigravity Marketplace):** `gdocs`, `gsheets`, `gslides`, `gdrive`
- **Cập nhật skills khi cần:** `npx skills update`
- **Công cụ phụ trợ tuỳ chọn (cho xuất Office cục bộ):** LibreOffice, `pdftoppm`, `pandoc`, Python (`openpyxl`, `python-pptx`, `pypdf`, `pdfplumber`), Node (`docx`, `pptxgenjs`).

---

## Quy tắc an toàn

- Không commit hoặc in ra secret, OAuth token, file credentials (`client_secret.json`, `credentials.json`, `.env`).
- Khi cần sửa file từ OneDrive, làm việc trên bản `.docx`/`.xlsx`/`.pptx` cục bộ trong `outputs/` rồi upload đè (Replace) hoặc đồng bộ sau.
