# Track 1 - Day 27 — AI Team Lab: từ Stakeholder đến Team Health & Growth Plan

- **Team:** Bàn 1
- **Thành viên:** 
  - La Thị Thanh Tuyết - 2A202601589 — AI Product & Domain Lead (Tổng hợp)
  - Lê Minh Khiêm - 2A202601645 — Fullstack AI & Data Engineer
- **Tên dự án:** VIFA — AI Agent tư vấn xe máy điện VinFast (Mô hình B2B2C cho Showroom Ủy Quyền)
- **Mục tiêu 30–90 ngày:** Triển khai Pilot trên 3 showroom ủy quyền VinFast, đạt Partner Activation Rate ≥ 75%, xử lý ≥ 100 lead thật, giữ Containment Rate ≥ 80% và chi phí phục vụ ≤ 45.000đ/Lead.
- **Link sản phẩm/demo (nếu có):** _(chưa có demo public, đang trong giai đoạn Pilot nội bộ)_
- **File bài làm chính:** [`Day27_AI-Team-Lab_TeamBan1.pdf`](./Day27_AI-Team-Lab_TeamBan1.pdf) (Tài liệu PDF 4 trang chuẩn hoá toàn bộ 4 Artefact).

---

## Cấu trúc bài làm (4 Artefacts tương ứng 4 trang PDF)

### Trang 1: Stakeholder Map & Strategy
- **Bản đồ Ma trận Influence × Interest:** Phân loại 6 stakeholder cụ thể vào 4 vùng (Champion, Blocker, Supporter, Bystander) kết hợp đánh giá Stance thực tế (Ủng hộ / Trung lập / Chưa ủng hộ).
- **Chiến lược hành động:** 
  - 2 Stakeholder cần tận dụng sự ủng hộ: *Chủ Showroom Ủy Quyền VinFast* (Đại lý VinFast Thăng Long) & *Mentor / Giảng viên AI Product*.
  - 2 Stakeholder cần ưu tiên thuyết phục: *Đội ngũ Sales Rep Showroom* & *Trưởng phòng Kế toán / Quản lý Tài chính Đại lý*.

### Trang 2: Pitch "Conclusion First" & RACI Matrix
- **Pitch 4 phần:** Kết luận trước (Conclusion) → 2 Lý do cốt lõi (Reasons) → Bằng chứng xác thực từ Day 26 (Evidence) → Hành động nhỏ đề xuất (Small Ask).
- **Phản biện & Cách xử lý (Objection Handling):** Xử lý lo ngại về rủi ro AI báo sai giá xe/chính sách pin bằng cơ chế Guardrail 2 lớp (RAG tra cứu trực tiếp bảng giá VinFast mới nhất + HITL escalate cho Sales).
- **RACI Matrix:** Phân định rõ ràng trách nhiệm cho 6 công việc trọng tâm trong 1–2 tháng tới, đảm bảo mỗi đầu việc có duy nhất **1 Accountable (A)**.

### Trang 3: AI Team Design
- **Kiến trúc tổ chức:** *Embedded Model (Mô hình nhúng tinh gọn)* phù hợp với giai đoạn 0-to-1, giúp tối ưu chu kỳ phản hồi từ Zalo OA thực tế tới Prompt/RAG tuning.
- **Core Roles:** AI Product Lead (La Thị Thanh Tuyết) & Fullstack AI / Data Engineer (Lê Minh Khiêm).
- **Capability Gaps & Priority Resourcing:**
  - *Domain Knowledge & Bảng giá Pin:* **Partner** với Showroom trưởng.
  - *Tích hợp Connector Đa kênh (Fanpage, CRM):* **Outsource** đóng gói workflow trong 2 tuần.
  - *Pháp chế & Bảo mật Dữ liệu (Nghị định 13):* **Partner / Consult** cùng chuyên gia pháp lý.
- **Squad Goal:** Định nghĩa quyền sở hữu và cam kết chỉ số đo lường trong 30 ngày.

### Trang 4: Team Health & Growth Plan (30 ngày)
- **Đánh giá 4 khía cạnh:** Chất lượng AI (4.0/5), Tiến độ (3.5/5), Tinh thần team (4.5/5), Tốc độ ra sản phẩm (3.0/5).
- **Vấn đề ưu tiên & Nâng cấp Competency:** Nâng cấp năng lực *Automated Evals & Continuous Guardrails Testing* từ mức L2 (AI Practitioner) lên L3 (AI Builder).
- **Growth Plan 30 ngày:** 3 hành động cụ thể có **Owner, Deadline, Dấu hiệu hoàn thành** có thể kiểm chứng độc lập.

---

## Cấu trúc Repository
```text
Track1_Day27_TeamBan1_VIFA/
├── README.md
└── Day27_AI-Team-Lab_TeamBan1.pdf
```

