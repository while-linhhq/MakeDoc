# Phiếu Yêu cầu Thay đổi (Change Request) — `CR-[XXX]`

> **Giai đoạn:** 04 - Monitoring (Theo dõi & Kiểm soát)
> **Thư mục lưu bản chốt:** `04-monitoring/`
> **Định dạng xuất gợi ý:** `.docx` (`outputs/`) hoặc Google Docs (`gdocs`)
> **Skill / Plugin:** `doc-coauthoring` → `viet-nhu-nguoi` → `docx` / `gdocs`

---

## 1. Thông tin chung

| Trường | Nội dung |
| :--- | :--- |
| **Mã Change Request** | `CR-[XXX]` |
| **Tên dự án** | `[Tên dự án]` |
| **Tiêu đề thay đổi** | `[Tên ngắn gọn của thay đổi]` |
| **Người đề xuất** | `[Họ tên — Vai trò/Đơn vị]` |
| **Ngày gửi yêu cầu** | `[YYYY-MM-DD]` |
| **Mức độ ưu tiên / Khẩn** | `[Cao / Trung bình / Thấp]` |

---

## 2. Mô tả thay đổi & Lý do

- **Hiện trạng đã chốt (Baseline):** `[Theo PRD/Charter mục ..., hiện tại hệ thống làm ...]`
- **Nội dung yêu cầu thay đổi:** `[Mô tả chi tiết phần thêm mới, chỉnh sửa hoặc cắt bỏ]`
- **Lý do / Giá trị kinh doanh:** `[Vì sao cần thay đổi này ngay lúc này?]`

---

## 3. Đánh giá tác động (Impact Analysis)

| Khía cạnh | Mức ảnh hưởng | Phân tích chi tiết |
| :--- | :--- | :--- |
| **Phạm vi (Scope)** | `[Có / Không]` | `[Ảnh hưởng tới module/màn hình/API nào]` |
| **Tiến độ (Schedule)** | `[+X ngày / Không đổi]` | `[Ảnh hưởng tới mốc M3/UAT/Go-live như thế nào]` |
| **Công sức & Chi phí** | `[+X man-days / X VNĐ]` | `[Phân bổ: Dev X ngày, QA Y ngày, BA/PM Z ngày]` |
| **Kỹ thuật & Kiến trúc** | `[Thấp / Trung bình / Cao]` | `[Thay đổi DB, API hoặc tương thích ngược]` |
| **Chất lượng & Rủi ro** | `[...]` | `[Rủi ro regression test nếu chèn gấp vào sprint]` |

---

## 4. Các phương án xử lý

- **Phương án 1 (Đề xuất):** `[Thực hiện trong Phase 1, dời mốc Go-live thêm X ngày / bổ sung Y man-days]`
- **Phương án 2 (Thay thế):** `[Giữ nguyên mốc Go-live Phase 1; tách CR này sang Phase 1.1 sau Go-live]`

### Khuyến nghị của PM
- `[Nêu rõ PM khuyên chọn phương án nào và lý do ngắn gọn.]`

---

## 5. Quyết định phê duyệt

- **Kết quả:** `[ ] Phê duyệt Phương án 1` · `[ ] Phê duyệt Phương án 2` · `[ ] Từ chối` · `[ ] Hoãn`
- **Ghi chú điều kiện (nếu có):** `[...]`

| Vai trò | Họ tên | Xác nhận / Ký | Ngày |
| :--- | :--- | :--- | :--- |
| **Project Sponsor / Khách hàng** | `[Họ tên]` | `[Duyệt / Từ chối]` | `[YYYY-MM-DD]` |
| **Project Manager (PM)** | `[Họ tên]` | `[Xác nhận]` | `[YYYY-MM-DD]` |
