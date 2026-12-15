# RAID Log — [Tên Dự án]

> **Giai đoạn:** 04 - Monitoring (Theo dõi & Kiểm soát)
> **Thư mục lưu bản chốt:** `04-monitoring/`
> **Định dạng xuất gợi ý:** `.xlsx` (`outputs/`) hoặc Google Sheets (`gsheets`)
> **Skill / Plugin:** `viet-nhu-nguoi` → `xlsx` / `gsheets`
> **Lưu ý xuất Excel/Sheets:** Tách thành **4 sheet (tab)** riêng: `Risks`, `Assumptions`, `Issues`, `Dependencies`. Trên sheet `Risks`, cột **Điểm rủi ro** phải dùng công thức thật (`=C2*D2`) và có Conditional Formatting tô màu theo mức (Cao ≥ 12, Trung bình 6–11, Thấp < 6).

---

## 1. Risks (Rủi ro — Có thể xảy ra)

> Thang điểm: **Xác suất (1–5)** × **Tác động (1–5)** = **Điểm rủi ro (1–25)**.

| Mã | Mô tả rủi ro | Xác suất (1–5) | Tác động (1–5) | Điểm rủi ro | Phương án giảm thiểu (Mitigation) | Kế hoạch dự phòng (Contingency) | Chủ sở hữu | Trạng thái |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- | :--- | :--- |
| `R-01` | `[VD: API đối tác chậm bàn giao tài liệu sandbox]` | `4` | `4` | `=C2*D2` | `[Yêu cầu tài liệu sớm từ tuần 1, họp kỹ thuật trước]` | `[Dùng mock server để dev/test không bị chặn]` | `[Tech Lead]` | Đang theo dõi |
| `R-02` | `[...]` | `2` | `3` | `=C3*D3` | `[...]` | `[...]` | `[PM]` | Mở |

---

## 2. Assumptions (Giả định — Coi là đúng khi lập kế hoạch)

| Mã | Nội dung giả định | Hạn kiểm chứng | Ảnh hưởng nếu giả định sai | Người xác nhận | Trạng thái |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `A-01` | `[VD: Khách hàng cung cấp dữ liệu mẫu sạch trước ngày ...]` | `[YYYY-MM-DD]` | `[Trễ kiểm thử tích hợp X ngày]` | `[PO / Khách hàng]` | Chờ xác nhận |

---

## 3. Issues (Vấn đề thực tế đang xảy ra / Blocker)

| Mã | Mô tả vấn đề | Mức ưu tiên | Ngày phát sinh | Phương án xử lý | Người phụ trách | Hạn xử lý | Trạng thái |
| :--- | :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| `I-01` | `[VD: Môi trường Staging lỗi chứng chỉ SSL]` | Cao | `[YYYY-MM-DD]` | `[DevOps cấp lại cert và cấu hình auto-renew]` | `[DevOps]` | `[YYYY-MM-DD]` | Đang xử lý |

---

## 4. Dependencies (Phụ thuộc chéo)

| Mã | Nội dung phụ thuộc | Bên cung cấp / Đội liên quan | Ngày cần có | Tác động nếu trễ | Người theo dõi | Trạng thái |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `D-01` | `[VD: Cấp tài khoản SSO nội bộ để tích hợp đăng nhập]` | `[Đội Hạ tầng / IT]` | `[YYYY-MM-DD]` | `[Chưa kiểm thử được luồng login]` | `[PM]` | Đang chờ |
