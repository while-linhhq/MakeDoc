# Ghi chú Phát hành (Release Notes) — [Phiên bản / Sprint]

> **Giai đoạn:** 03 - Execution (Thực thi)
> **Thư mục lưu bản chốt:** `03-execution/`
> **Định dạng xuất gợi ý:** Markdown, `.docx` / `.pdf` (`outputs/`) hoặc Google Docs (`gdocs`)
> **Skill / Plugin:** `viet-nhu-nguoi` → `docx` / `pdf` / `gdocs`

---

## 1. Thông tin bản phát hành

| Trường | Nội dung |
| :--- | :--- |
| **Dự án / Sản phẩm** | `[Tên sản phẩm]` |
| **Phiên bản / Sprint** | `[vX.Y.Z — Sprint NN]` |
| **Ngày giờ phát hành** | `[YYYY-MM-DD HH:MM]` |
| **Môi trường** | `[Staging / Production]` |
| **Người phụ trách Release** | `[Tech Lead / DevOps]` |
| **PM / QA xác nhận** | `[PM — QA Lead]` |

---

## 2. Tóm tắt nổi bật (Highlights)

- `[Điểm thay đổi lớn nhất của bản phát hành này dành cho người dùng / khách hàng]`
- `[Điểm cải thiện hiệu năng hoặc sửa lỗi nghiêm trọng]`

---

## 3. Chi tiết thay đổi

### 3.1. Tính năng mới (New Features)
- `[#TICKET-01]` **[Tên tính năng]:** `[Mô tả ngắn gọn giá trị cho người dùng]`

### 3.2. Cải tiến (Improvements)
- `[#TICKET-02]` **[Hạng mục]:** `[Mô tả điểm đã tối ưu]`

### 3.3. Sửa lỗi (Bug Fixes)
- `[#TICKET-03]` Sửa lỗi `[mô tả ngắn gọn hiện tượng và trạng thái sau khi sửa]`

---

## 4. Thay đổi cấu hình & Lưu ý triển khai (Breaking Changes / Migration)

- **Biến môi trường / Config mới:** `[Không có / Ghi rõ tên biến hoặc cấu hình cần thêm]`
- **Database Migration:** `[Không có / Script cần chạy trước khi deploy]`
- **Lưu ý tương thích:** `[...]`

---

## 5. Kết quả kiểm thử & Kế hoạch Rollback

- **Kết quả QA / Regression / UAT:**
  - Tổng test case chạy: `[X]` · Pass: `[Y]` · Fail còn lại: `[0 hoặc ghi rõ mức độ]`
- **Kế hoạch Rollback (nếu phát sinh sự cố sau khi lên Production):**
  1. `[Bước 1: Revert tag/image về phiên bản vX.Y.(Z-1)]`
  2. `[Bước 2: Rollback migration (nếu có) và thông báo các bên liên quan]`
