# Nghiệm thu UAT, Bàn giao & Đóng Dự án — [Tên Dự án]

> **Giai đoạn:** 05 - Closing (Kết thúc & Bàn giao)
> **Thư mục lưu bản chốt:** `05-closing/`
> **Định dạng xuất gợi ý:** `.docx` / `.pdf` (`outputs/`) hoặc Google Docs (`gdocs`); bảng Test Case UAT có thể xuất `.xlsx` / Google Sheets (`gsheets`)
> **Skill / Plugin:** `doc-coauthoring` → `viet-nhu-nguoi` → `docx` / `pdf` / `gdocs`

---

## Phần 1 — Tóm tắt kết quả UAT (User Acceptance Testing)

| Chỉ số kiểm thử | Số lượng | Tỷ lệ | Ghi chú |
| :--- | :---: | :---: | :--- |
| **Tổng số kịch bản (Test Cases)** | `[X]` | `100%` | Theo tài liệu UAT ngày `[YYYY-MM-DD]` |
| **Đạt (Pass)** | `[Y]` | `[Y/X %]` | |
| **Không đạt (Fail) — Critical/High** | `0` | `0%` | Bắt buộc bằng `0` để Go-live |
| **Lỗi nhỏ tồn đọng được chấp nhận** | `[Z]` | `[Z/X %]` | Liệt kê bên dưới để xử lý sau |

### Danh sách lỗi tồn đọng được chấp nhận sang Phase sau (Known Issues)
| Mã lỗi | Mô tả ngắn | Mức độ | Kế hoạch xử lý |
| :--- | :--- | :--- | :--- |
| `BUG-XX` | `[...]` | Low / Cosmetic | `[Xử lý ở bản vá v1.0.1 ngày ...]` |

---

## Phần 2 — Checklist Bàn giao (Handover Checklist)

- `[ ]` **Mã nguồn & Hạ tầng:** Bàn giao quyền sở hữu Git repo, CI/CD, cấu hình server/cloud.
- `[ ]` **Tài liệu kỹ thuật:** Kiến trúc hệ thống, DB Schema, API Docs (Swagger/Postman).
- `[ ]` **Tài liệu vận hành & người dùng:** Hướng dẫn sử dụng (User Guide), quy trình xử lý sự cố (Runbook).
- `[ ]` **Tài khoản & Bảo mật:** Bàn giao tài khoản admin, thu hồi quyền truy cập tạm của đội triển khai (nếu cần).
- `[ ]` **Đào tạo:** Đã tổ chức buổi đào tạo người dùng cuối / đội vận hành vào ngày `[YYYY-MM-DD]`.

---

## Phần 3 — Biên bản Nghiệm thu & Đóng Dự án (Sign-off)

Các bên xác nhận hệ thống `[Tên dự án]` phiên bản `[v1.0]` đáp ứng đầy đủ phạm vi đã thống nhất trong Project Charter / PRD / các CR đã duyệt và đủ điều kiện vận hành chính thức.

| Vai trò | Họ tên | Xác nhận / Ký | Ngày |
| :--- | :--- | :--- | :--- |
| **Đại diện Khách hàng / PO** | `[Họ tên]` | `[Nghiệm thu]` | `[YYYY-MM-DD]` |
| **Project Sponsor** | `[Họ tên]` | `[Phê duyệt]` | `[YYYY-MM-DD]` |
| **Project Manager (PM)** | `[Họ tên]` | `[Xác nhận]` | `[YYYY-MM-DD]` |

---

## Phần 4 — Post-mortem & Bài học Kinh nghiệm (Lessons Learned)

### 4.1. So sánh Kế hoạch vs Thực tế
| Trục đánh giá | Kế hoạch ban đầu (Baseline) | Thực tế (Actual) | Chênh lệch & Nguyên nhân chính |
| :--- | :--- | :--- | :--- |
| **Tiến độ** | `[YYYY-MM-DD]` | `[YYYY-MM-DD]` | `[Đúng hạn / Trễ X ngày do ...]` |
| **Công sức / Ngân sách** | `[X man-days]` | `[Y man-days]` | `[Trong mức / Vượt Z% do CR ...]` |
| **Phạm vi** | `[X tính năng]` | `[Y tính năng + Z CR]` | `[...]` |

### 4.2. Điểm làm tốt (What went well)
- `[Ví dụ: Review PRD sớm giúp giảm 40% lỗi hiểu nhầm nghiệp vụ khi dev]`

### 4.3. Điểm cần cải thiện (What could be improved)
- `[Ví dụ: Chốt dữ liệu test từ khách hàng bị trễ khiến giai đoạn QA bị dồn]`

### 4.4. Hành động áp dụng cho dự án sau (Action Items)
- `[Hành động 1 — VD: Thêm mốc kiểm tra dữ liệu mẫu vào Checklist Kick-off tuần 1]`
