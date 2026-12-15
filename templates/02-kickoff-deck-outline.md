# Dàn ý Kick-off Deck — [Tên Dự án]

> **Giai đoạn:** 01 - Initiation (Khởi tạo)
> **Thư mục lưu bản chốt:** `01-initiation/`
> **Định dạng xuất gợi ý:** `.pptx` (`outputs/`) hoặc Google Slides (`gslides`)
> **Skill / Plugin:** `doc-coauthoring` → `viet-nhu-nguoi` → `pptx` / `gslides`

---

## Slide 1 — Trang bìa
- **Tiêu đề:** Kick-off Dự án `[Tên Dự án]`
- **Phụ đề:** `[Mô tả 1 dòng về mục tiêu dự án]`
- **Thông tin:** Ngày `[YYYY-MM-DD]` · PM: `[Họ tên]` · Sponsor: `[Họ tên]`
- *Speaker Notes:* Chào mừng các thành viên và stakeholder; nêu mục đích buổi họp là thống nhất mục tiêu, phạm vi, cách phối hợp và kế hoạch 2 tuần đầu.

## Slide 2 — Bối cảnh & Mục tiêu
- **Vấn đề hiện tại:** `[2–3 gạch đầu dòng ngắn gọn]`
- **Mục tiêu & KPI kỳ vọng:**
  - `[Mục tiêu 1 — kèm con số]`
  - `[Mục tiêu 2 — kèm con số]`
- *Speaker Notes:* Nhấn mạnh lý do dự án được ưu tiên ngay lúc này và tiêu chí để cả team biết thế nào là "thành công".

## Slide 3 — Phạm vi dự án (In-Scope vs Out-of-Scope)
- **Trong phạm vi (In-Scope):**
  - `[Gói tính năng 1]`
  - `[Gói tính năng 2]`
- **Ngoài phạm vi (Out-of-Scope):**
  - `[Hạng mục chưa làm ở Phase 1]`
- *Speaker Notes:* Làm rõ ranh giới ngay từ đầu; mọi phát sinh ngoài phạm vi sẽ đi qua quy trình Change Request (CR).

## Slide 4 — Giải pháp & Kiến trúc tổng quan
- **Luồng nghiệp vụ chính:** `[Người dùng / Hệ thống A] → [Xử lý] → [Kết quả]`
- **Công nghệ & Tích hợp chính:** `[Backend / Frontend / DB / Third-party API]`
- *Speaker Notes:* Mời Tech Lead nói nhanh 2–3 phút về kiến trúc và điểm cần lưu ý tích hợp.

## Slide 5 — Lộ trình & Các mốc chính (Timeline & Milestones)
- **M1 (`[Ngày]`):** Chốt PRD & Thiết kế
- **M2 (`[Ngày]`):** Sprint 1–N (Phát triển tính năng cốt lõi)
- **M3 (`[Ngày]`):** Integration Test & Staging Freeze
- **M4 (`[Ngày]`):** UAT với người dùng / khách hàng
- **M5 (`[Ngày]`):** Go-live & Bàn giao vận hành
- *Speaker Notes:* Chỉ rõ các mốc cứng không thể trễ và điểm phụ thuộc giữa các mốc.

## Slide 6 — Đội ngũ & Phân vai (Team & RACI)
- **Sponsor / PO:** `[Tên]` — Quyết định ưu tiên & nghiệm thu
- **PM:** `[Tên]` — Tiến độ, rủi ro, điều phối chung
- **Tech Lead / Dev:** `[Tên]` — Kiến trúc & phát triển
- **QA / BA:** `[Tên]` — Yêu cầu, kiểm thử & UAT
- *Speaker Notes:* Mọi người biết cần hỏi ai khi vướng nghiệp vụ, kỹ thuật hay tiến độ.

## Slide 7 — Cách làm việc, Công cụ & Lịch họp
- **Công cụ:** Quản lý task (`[Jira/Linear/GitHub]`), Tài liệu (`[MakeDocs/Google Drive]`), Trao đổi (`[Slack/Teams]`)
- **Nhịp họp cố định:**
  - Daily Stand-up: `[Giờ / Ngày]` (15 phút)
  - Sprint Planning / Review: `[Chu kỳ]`
  - Weekly Status Report: `[Thứ mấy hàng tuần]`
- *Speaker Notes:* Thống nhất kênh giao tiếp chính thức và cam kết thời gian phản hồi giữa các bên.

## Slide 8 — Rủi ro chính & Giả định ban đầu
- **Rủi ro 1:** `[Mô tả]` → Phương án phòng ngừa: `[...]`
- **Rủi ro 2:** `[Mô tả]` → Phương án phòng ngừa: `[...]`
- **Giả định quan trọng:** `[Ví dụ: Tài khoản API / dữ liệu mẫu có trước ngày ...]`
- *Speaker Notes:* Nhờ Sponsor/Khách hàng hỗ trợ gỡ sớm các điểm phụ thuộc đầu vào.

## Slide 9 — Hành động 2 tuần đầu & Q&A
- `[ ]` Hoàn tất cấp quyền truy cập repo, môi trường, tài liệu (`[Người phụ trách — Hạn]`)
- `[ ]` Workshop chốt chi tiết PRD & UI (`[Người phụ trách — Hạn]`)
- `[ ]` Thiết lập CI/CD & khung dự án (`[Người phụ trách — Hạn]`)
- **Q&A:** Trao đổi mở và chốt câu hỏi tồn đọng.
- *Speaker Notes:* Chốt rõ ai làm gì ngay sau buổi họp và gửi biên bản MOM trong ngày.
