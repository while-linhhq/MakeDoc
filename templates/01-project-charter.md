# Project Charter — [Tên Dự án]

> **Giai đoạn:** 01 - Initiation (Khởi tạo)
> **Thư mục lưu bản chốt:** `01-initiation/`
> **Định dạng xuất gợi ý:** `.docx` (`outputs/`) hoặc Google Docs (`gdocs`)
> **Skill / Plugin:** `doc-coauthoring` → `viet-nhu-nguoi` → `docx` / `gdocs`

---

## 1. Thông tin chung dự án

| Trường thông tin | Nội dung |
| :--- | :--- |
| **Tên dự án** | `[Tên đầy đủ của dự án]` |
| **Mã dự án** | `[PRJ-XXX]` |
| **Ngày lập** | `[YYYY-MM-DD]` |
| **Project Sponsor (Người bảo trợ)** | `[Họ tên — Chức danh]` |
| **Project Manager (PM)** | `[Họ tên — Email/SĐT]` |
| **Khách hàng / Đơn vị thụ hưởng** | `[Tên đơn vị / khách hàng]` |
| **Thời gian dự kiến** | `[YYYY-MM-DD]` → `[YYYY-MM-DD]` (`[X]` tuần/tháng) |
| **Ngân sách / Effort dự kiến** | `[Ngân sách hoặc X man-days]` |

---

## 2. Bối cảnh & Mục tiêu kinh doanh

### 2.1. Vấn đề / Cơ hội hiện tại
- [Mô tả ngắn gọn bài toán hiện tại, lý do cần triển khai dự án lúc này.]

### 2.2. Mục tiêu dự án (SMART / KPI)
| STT | Mục tiêu | Chỉ số đo lường (KPI) | Mục tiêu đạt được |
| :--- | :--- | :--- | :--- |
| 1 | `[Mục tiêu 1]` | `[Chỉ số đo]` | `[Con số / Mốc cụ thể]` |
| 2 | `[Mục tiêu 2]` | `[Chỉ số đo]` | `[Con số / Mốc cụ thể]` |

---

## 3. Phạm vi dự án

### 3.1. Trong phạm vi (In-Scope)
- [Module / Tính năng / Gói công việc 1]
- [Module / Tính năng / Gói công việc 2]
- [Tài liệu bàn giao & đào tạo]

### 3.2. Ngoài phạm vi (Out-of-Scope)
- [Những hạng mục KHÔNG nằm trong đợt triển khai này để tránh phình phạm vi]
- [Ví dụ: Chuyển đổi dữ liệu lịch sử trước năm ..., Tích hợp hệ thống ...]

---

## 4. Các mốc quan trọng (High-level Milestones)

| Mốc (Milestone) | Mô tả sản phẩm bàn giao | Ngày dự kiến |
| :--- | :--- | :--- |
| **M1 — Kick-off & Chốt phạm vi** | Charter, PRD/Scope được duyệt | `[YYYY-MM-DD]` |
| **M2 — Hoàn thành Thiết kế & Kiến trúc** | UI/UX, DB Schema, API Spec | `[YYYY-MM-DD]` |
| **M3 — Hoàn thành Phát triển (Code Freeze)** | Bản build trên Staging | `[YYYY-MM-DD]` |
| **M4 — Hoàn thành UAT** | Biên bản UAT đạt chuẩn | `[YYYY-MM-DD]` |
| **M5 — Go-live & Bàn giao** | Hệ thống chạy Production, đóng dự án | `[YYYY-MM-DD]` |

---

## 5. Stakeholder chính & Vai trò

| Họ tên | Vai trò trong dự án | Trách nhiệm chính |
| :--- | :--- | :--- |
| `[Tên]` | Project Sponsor | Phê duyệt ngân sách, phạm vi, gỡ vướng cấp cao |
| `[Tên]` | Product Owner / BA | Chốt yêu cầu nghiệp vụ, ưu tiên backlog, nghiệm thu |
| `[Tên]` | Project Manager (PM) | Lập kế hoạch, điều phối tiến độ, quản lý rủi ro & báo cáo |
| `[Tên]` | Tech Lead | Chốt kiến trúc kỹ thuật, review code, triển khai |
| `[Tên]` | QA Lead | Kế hoạch kiểm thử, quản lý chất lượng & UAT |
| `[Tên]` | Đại diện Khách hàng | Cung cấp thông tin nghiệp vụ, ký duyệt UAT |

---

## 6. Giả định, Ràng buộc & Rủi ro cấp cao

- **Giả định (Assumptions):**
  - [Ví dụ: Khách hàng phản hồi góp ý UI/PRD trong vòng 2 ngày làm việc.]
- **Ràng buộc (Constraints):**
  - [Ví dụ: Bắt buộc Go-live trước ngày ..., tuân thủ chuẩn bảo mật ...]
- **Rủi ro cấp cao (High-level Risks):**
  - `[Rủi ro 1]` → Hướng xử lý sơ bộ: `[...]`

---

## 7. Tiêu chí thành công & Phê duyệt (Sign-off)

### 7.1. Tiêu chí nghiệm thu thành công
- Hoàn thành `[100%]` các tính năng In-Scope và vượt qua UAT (không còn lỗi Critical/Blocker).
- Bàn giao đầy đủ mã nguồn, tài liệu kỹ thuật và hướng dẫn vận hành.

### 7.2. Phê duyệt

| Vai trò | Họ tên | Chữ ký / Xác nhận | Ngày |
| :--- | :--- | :--- | :--- |
| **Project Sponsor** | `[Tên]` | `[Đã duyệt / Ký]` | `[YYYY-MM-DD]` |
| **Project Manager** | `[Tên]` | `[Đã duyệt / Ký]` | `[YYYY-MM-DD]` |
| **Đại diện Khách hàng / PO** | `[Tên]` | `[Đã duyệt / Ký]` | `[YYYY-MM-DD]` |
