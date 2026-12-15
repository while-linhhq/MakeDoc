# PRD — Đặc tả Phạm vi & Yêu cầu Sản phẩm: [Tên Tính năng / Dự án]

> **Giai đoạn:** 02 - Planning (Lập kế hoạch)
> **Thư mục lưu bản chốt:** `02-planning/`
> **Định dạng xuất gợi ý:** `.docx` (`outputs/`) hoặc Google Docs (`gdocs`)
> **Skill / Plugin:** `doc-coauthoring` → `viet-nhu-nguoi` → `docx` / `gdocs`

---

## 1. Thông tin tài liệu

| Trường | Nội dung |
| :--- | :--- |
| **Tên sản phẩm / Module** | `[Tên]` |
| **Phiên bản** | `v1.0` |
| **Trạng thái** | `[Draft / In Review / Approved]` |
| **Tác giả (PM / BA)** | `[Họ tên]` |
| **Người duyệt (PO / Tech Lead)** | `[Họ tên]` |
| **Cập nhật lần cuối** | `[YYYY-MM-DD]` |

---

## 2. Bài toán & Mục tiêu

### 2.1. Vấn đề người dùng gặp phải
- [Mô tả cụ thể pain point hiện tại, có dẫn chứng dữ liệu nếu có.]

### 2.2. Mục tiêu & Chỉ số thành công
- **Mục tiêu 1:** `[...]` — Đo bằng `[Metric, VD: giảm thời gian xử lý từ X xuống Y]`.
- **Mục tiêu 2:** `[...]` — Đo bằng `[Metric]`.

---

## 3. Chân dung người dùng & Luồng chính

### 3.1. Nhóm người dùng (User Personas / Roles)
- **[Vai trò A — VD: Quản trị viên]:** Cần `[mục đích chính]`.
- **[Vai trò B — VD: Nhân viên vận hành]:** Cần `[mục đích chính]`.

### 3.2. Luồng thao tác chính (Core User Flow)
1. Người dùng vào màn hình `[...]` → chọn `[...]`.
2. Hệ thống kiểm tra điều kiện `[...]` → hiển thị `[...]`.
3. Người dùng xác nhận → hệ thống lưu và gửi thông báo `[...]`.

---

## 4. Yêu cầu chức năng (Functional Requirements)

> Quy ước ưu tiên (MoSCoW): **Must** (Bắt buộc) · **Should** (Nên có) · **Could** (Có thêm càng tốt) · **Won't** (Chưa làm đợt này).

| ID | Tính năng | User Story | Ưu tiên | Tiêu chí chấp nhận (Acceptance Criteria) |
| :--- | :--- | :--- | :--- | :--- |
| `FR-01` | `[Tên tính năng]` | Là `[vai trò]`, tôi muốn `[hành động]` để `[giá trị]` | Must | - Given `[ngữ cảnh]` When `[thao tác]` Then `[kết quả]`<br>- Xử lý lỗi khi `[trường hợp biên]` |
| `FR-02` | `[Tên tính năng]` | Là `[vai trò]`, tôi muốn `[hành động]` để `[giá trị]` | Should | - `[Tiêu chí kiểm thử cụ thể]` |

---

## 5. Yêu cầu phi chức năng (Non-Functional Requirements)

- **Hiệu năng (Performance):** Thời gian phản hồi API `< [X] ms` ở tải `[Y]` người dùng đồng thời.
- **Bảo mật & Phân quyền (Security & RBAC):** Mã hoá dữ liệu nhạy cảm, phân quyền theo vai trò, log audit mọi thao tác sửa/xoá quan trọng.
- **Tính sẵn sàng & Sao lưu (Availability & Backup):** Uptime tối thiểu `[99.X%]`, backup tự động hàng ngày.
- **Tương thích (Compatibility):** Hoạt động ổn định trên `[Chrome/Edge/Safari bản mới nhất, iOS/Android ...]`.

---

## 6. Ngoài phạm vi (Out-of-Scope) & Phụ thuộc

- **Ngoài phạm vi đợt này:** `[Liệt kê rõ để tránh hiểu nhầm khi dev/test]`
- **Phụ thuộc kỹ thuật / bên thứ ba:** `[API thanh toán, SSO, dữ liệu từ hệ thống ...]`

---

## 7. Câu hỏi mở cần chốt (Open Questions)

| STT | Câu hỏi | Người phụ trách trả lời | Hạn chốt | Quyết định cuối |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `[Nội dung cần làm rõ]` | `[Tên]` | `[YYYY-MM-DD]` | `[Chờ trả lời / Đã chốt: ...]` |
