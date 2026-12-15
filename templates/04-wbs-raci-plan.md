# Kế hoạch Triển khai: WBS, RACI & Communication Plan — [Tên Dự án]

> **Giai đoạn:** 02 - Planning (Lập kế hoạch)
> **Thư mục lưu bản chốt:** `02-planning/`
> **Định dạng xuất gợi ý:** `.xlsx` (`outputs/`) hoặc Google Sheets (`gsheets`) cho bảng WBS/RACI; `.docx` nếu gộp hồ sơ kế hoạch
> **Skill / Plugin:** `doc-coauthoring` → `viet-nhu-nguoi` → `xlsx` / `gsheets`
> **Lưu ý xuất Excel/Sheets:** Dùng công thức thật để tính tổng Effort (`SUM`), tiến độ trung bình (`AVERAGE`/`SUMPRODUCT`) và tự đếm số task theo trạng thái (`COUNTIF`).

---

## 1. Work Breakdown Structure (WBS) & Tiến độ

| Mã WBS | Hạng mục / Công việc | Giai đoạn | Phụ trách | Bắt đầu | Kết thúc | Effort (ngày công) | Phụ thuộc | % Hoàn thành | Trạng thái |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `1.1` | Chốt PRD & Thiết kế UI/UX | Planning | `[BA/UI]` | `[YYYY-MM-DD]` | `[YYYY-MM-DD]` | `5` | — | `0%` | Chưa bắt đầu |
| `1.2` | Thiết kế kiến trúc & DB Schema | Planning | `[Tech Lead]` | `[YYYY-MM-DD]` | `[YYYY-MM-DD]` | `3` | `1.1` | `0%` | Chưa bắt đầu |
| `2.1` | Phát triển Backend & API | Execution | `[Backend]` | `[YYYY-MM-DD]` | `[YYYY-MM-DD]` | `15` | `1.2` | `0%` | Chưa bắt đầu |
| `2.2` | Phát triển Frontend | Execution | `[Frontend]` | `[YYYY-MM-DD]` | `[YYYY-MM-DD]` | `15` | `1.1, 2.1` | `0%` | Chưa bắt đầu |
| `3.1` | Kiểm thử QA & Sửa lỗi | Execution | `[QA/Dev]` | `[YYYY-MM-DD]` | `[YYYY-MM-DD]` | `8` | `2.1, 2.2` | `0%` | Chưa bắt đầu |
| `4.1` | UAT & Bàn giao Go-live | Closing | `[PM/PO]` | `[YYYY-MM-DD]` | `[YYYY-MM-DD]` | `5` | `3.1` | `0%` | Chưa bắt đầu |
| **Tổng** | | | | | | **`=SUM(...)`** | | **`=SUMPRODUCT(...)/SUM(...)`** | |

---

## 2. Ma trận phân vai (RACI Matrix)

> Quy ước: **R** (Responsible — Người trực tiếp làm) · **A** (Accountable — Người chịu trách nhiệm phê duyệt cuối, mỗi dòng chỉ 1 **A**) · **C** (Consulted — Tham vấn) · **I** (Informed — Được thông báo).

| Hạng mục / Tài liệu | PM | Tech Lead | Dev | QA | BA / PO | Sponsor |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Project Charter & Ngân sách | R | C | I | I | C | **A** |
| PRD & Phạm vi sản phẩm | C | C | I | C | **R/A** | I |
| Kiến trúc kỹ thuật & Review code | I | **R/A** | R | I | C | I |
| Kế hoạch tiến độ & Quản lý rủi ro | **R/A** | C | I | C | C | I |
| Phát triển tính năng | I | A | **R** | C | C | I |
| Kiểm thử QA & Test Plan | I | C | C | **R/A** | C | I |
| UAT & Nghiệm thu bàn giao | R | C | I | R | **A** | I |
| Change Request (CR) | R | C | I | C | C | **A** |

---

## 3. Kế hoạch Giao tiếp (Communication Plan)

| Loại trao đổi / Họp | Mục đích | Tần suất | Kênh | Thành phần tham dự | Người chủ trì |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Daily Stand-up | Cập nhật tiến độ ngày & blocker | Hàng ngày (`15p`) | `[Meet / Slack]` | PM, Tech Lead, Dev, QA, BA | PM / Tech Lead |
| Sprint Planning / Review | Chốt backlog sprint & demo sản phẩm | `[2 tuần/lần]` | `[Họp / Meet]` | Cả team + PO | PM / PO |
| Weekly Status Report | Báo cáo tiến độ RAG, rủi ro, blocker | Thứ `[6]` hàng tuần | Email + Doc | Sponsor, PO, Khách hàng | PM |
| Họp xử lý kỹ thuật / CR | Tháo gỡ vướng mắc phát sinh | Khi có phát sinh | `[Meet / Slack]` | PM, Tech Lead, bên liên quan | PM |
