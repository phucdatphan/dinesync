# DineSync — Chọn Quán 60 Giây · Tự Chạm Nhận Món · Chốt Tiền VietQR

> **Sản phẩm web xây dựng trọn vòng đời End-to-End** *(Design Thinking → Product & Business Analysis → System Diagrams → Mobile-First UX/UI Prototype & Figma → TDD Full-Stack Web App → Public Release)*, quản lý theo **Agile / Scrum**.

[![Sprint 0](https://img.shields.io/badge/Sprint%200-Discovery%20%26%20BA%20Specs-2e7d32)](docs/sprints/sprint-0-plan-and-review.md)
[![Sprint 1](https://img.shields.io/badge/Sprint%201-Diagrams%20Done%20%C2%B7%20Prototype%20Next-047857)](docs/diagrams/README.md)
[![Sprint 2](https://img.shields.io/badge/Sprint%202-Core%20TDD%20%26%20MVP-lightgrey)](docs/03-product-backlog.md)
[![Sprint 3](https://img.shields.io/badge/Sprint%203-Group%20Tab%20%26%20Launch-lightgrey)](docs/03-product-backlog.md)

---

## 1. Câu Chuyện Khởi Nguồn (Why DineSync Exists)

Mỗi tuần, các nhóm đồng nghiệp văn phòng và sinh viên đều lặp lại cảnh **tốn 45 phút cho một bữa ăn 45.000đ**:
1. **11:15 trưa:** Hỏi *"Trưa nay ăn gì?"* → 15 phút im lặng và toàn câu *"Sao cũng được"*, nhưng gợi ý quán nào cũng có người lắc đầu *"Hôm qua mới ăn rồi"*.
2. **19:30 tối ăn quán:** GrabFood Nhóm không giúp được khi ăn lẩu/nướng tại quán hoặc đặt ShopeeFood/gọi quán quen. 1 người đứng ra ứng tiền trả trước, tối về ngồi chia tay món chung/riêng, VAT, phí ship và voucher có trần rồi **bị lệch vài nghìn đồng**.
3. **3 ngày sau:** Vẫn còn người quên chuyển khoản, nhưng người trả trước **ngại mở miệng nhắn tin đòi tiền lẻ**.

**DineSync** gom trọn hành trình 1 bữa ăn vào **1 phòng web không cần cài app hay đăng nhập (`Meal Room`)**:

```text
[1. Chọn quán 60s]   ──►   [2. Gom món / Tự chạm Bill]   ──►   [3. Chia tỷ trọng & VietQR]   ──►   [4. Lưu Quán Quen]
 Veto-First + Cooldown      Ăn quán hoặc đặt mọi app            0đ sai số · Khỏi đòi nợ           Lần sau chốt nhanh hơn
```

---

## 2. Khác Biệt Cốt Lõi So Với GrabFood Nhóm & Công Cụ Cũ

| Bài toán thực tế hằng ngày | GrabFood Nhóm | Zalo Poll | Splitwise | **DineSync** |
|---|---|---|---|---|
| Giải quyết *"Trưa nay ăn gì?"* | ❌ | ⚠️ Tự gõ, hay hòa | ❌ | ✅ **Veto-First 60s + Cooldown 3 ngày + Vòng quay công bằng + Host đổi quán #2/#3** |
| Ăn tại quán (lẩu/nướng) & mọi app giao hàng | ❌ Khóa trong Grab | ❌ | ⚠️ 1 Host gõ tay | ✅ **Platform-Agnostic: Gom đơn & Tự chạm món chung/riêng** |
| Khách tham gia không cần tải app / đăng nhập | ❌ Bắt buộc app | ⚠️ Chung chat | ❌ Bắt đăng ký | ✅ **1 link/QR web — nhập tên là vào ngay** |
| Chia VAT, Ship & Voucher có trần không lệch tổng | ⚠️ Nội bộ Grab | ❌ | ⚠️ Khó cấu hình | ✅ **Proportional Engine + Largest Remainder (0đ sai số)** |
| Thanh toán & đối soát tại Việt Nam | ⚠️ Nội bộ Grab | ❌ Gõ tay STK | ❌ Không VietQR | ✅ **VietQR EMVCo động + State Machine đối soát + Audit Log** |

---

## 3. Lộ Trình Agile / Scrum (Public Dần Dần Theo Thực Tế)

| Sprint | Release Tag | Trọng tâm & Đầu ra chính | Trạng thái |
|---|---|---|---|
| **Sprint 0** | `v0.1.0-discovery` | Khởi tạo repo, Origin Story & Design Thinking, đặc tả BRD/SRS (3 ví dụ kiểm chứng 0đ sai số), Product Backlog 12 User Stories, Phân tích Ngữ cảnh UX/UI, rà soát đặc tả & GitHub Milestones/Issues. | ✅ **Hoàn tất** |
| **Sprint 1** | `v0.2.0-prototype` | **Design System (`MASTER.md`, `tokens.css`) ✅ · 5 Sơ đồ kiến trúc/UX (HTML/SVG/PNG) ✅** · Interactive 5-Screen Prototype & Figma *(Kế tiếp — Chặng 1.3–1.4)*. | 🚧 **Đang thực hiện** |
| **Sprint 2** | `v0.5.0-mvp` | **Core Domain Engine (TDD, 0đ drift)** + Web App Full-Stack **Next.js App Router + TypeScript + Tailwind** + UAT 12 Stories + Code Review. | 🗓️ Đã lên kế hoạch |
| **Sprint 3** | `v1.0.0` | **Sổ Cơm Trưa & Tối giản nợ (`Min-Cash-Flow`)**, Thống kê Quán Quen, Deploy Live **Vercel**, và Portfolio Case Study Dossier. | 🗓️ Đã lên kế hoạch |

---

## 4. Kiến Trúc & Hệ Thống Sơ Đồ (Sprint 1 — Xem Nhanh Trực Tiếp)

Chi tiết đầy đủ bản HTML tương tác, SVG vector và PNG tại [`docs/diagrams/README.md`](docs/diagrams/README.md).

### 1. Hành trình Người dùng & 4 Bối cảnh Sử dụng (`C1–C4`)
Khảo sát trục cảm xúc từ văn phòng đến quán lẩu ánh sáng yếu (`C3` — điểm nghẽn chính cần nút chạm `≥ 44px` và guard đếm suất `COUNTED_UNITS`) tới bãi giữ xe khi quét VietQR (`C4`).

![Hành trình Người dùng & 4 Bối cảnh Sử dụng](docs/diagrams/screenshots/01-user-journey-contexts.png)

### 2. Máy Trạng Thái Phòng Ăn (`MealRoom State Machine`)
Mô hình 8 trạng thái vòng đời (`DRAFT` → `SETTLING` → `CLOSED`/`CANCELLED`), quyền Host đổi quán linh hoạt (`override_venue` chọn `#2/#3`) và 6 trạng thái đối soát từng đồng.

![Máy Trạng Thái Phòng Ăn và 6 Trạng Thái Đối Soát](docs/diagrams/screenshots/02-meal-room-state-machine.png)

### 3. Luồng Tương Tác Đồng Bộ (`Collaborative Sequence`)
Trình tự 11 thông điệp giữa Host, Thành viên, Engine và VietQR EMVCo phía client — gồm nhánh `ALT` chặn đụng độ `409 Conflict` qua `expected_revision`.

![Luồng Tương Tác Đồng Bộ DineSync](docs/diagrams/screenshots/03-collaborative-sequence.png)

### 4. Mô Hình Thực Thể Quan Hệ (`Data Model ERD`)
9 thực thể xoay quanh aggregate root `MealRoom`: lưu lịch sử Cooldown 3 ngày (`VenueVisitLog`), tách `BillItem.claim_mode` và sổ cái `confirmed_paid_vnd`.

![Mô Hình Thực Thể Quan Hệ DineSync](docs/diagrams/screenshots/04-data-model-erd.png)

### 5. Lưu Đồ Phân Bổ `BigInt` & Làm Tròn *Largest Remainder*
Quy trình số học phân số `BigInt` (0đ lệch), phá hòa công bằng bằng `SHA256` và phân tách `PENDING_DELTA` vs `REFUND_DUE` khi mở khóa sửa bill.

![Lưu Đồ Phân Bổ BigInt và Largest Remainder](docs/diagrams/screenshots/05-allocation-rounding-flow.png)

---

## 5. Mục Lục Tài Liệu Dự Án

- **[01. Origin Story & Phân tích Design Thinking](docs/01-origin-story-design-thinking.md)** — Câu chuyện thực tế, 5 Whys, POV, HMW, so sánh Grab Nhóm và lý do hình thành từng tính năng (`F1–F6`).
- **[02. Đặc tả Nghiệp vụ & Hệ thống (BRD / SRS v1.1)](docs/02-brd-srs.md)** — Functional/Non-Functional Requirements, Decision Tables (`BR-01`..`BR-05`), 3 ví dụ tính toán 0đ sai số, Meal Room State Machine & đặc tả VietQR EMVCo.
- **[03. Product Backlog & Lộ trình Sprint](docs/03-product-backlog.md)** — 5 Epics, 12 User Stories theo tiêu chí INVEST, MoSCoW và Acceptance Criteria `Given-When-Then`.
- **[04. Phân tích Ngữ cảnh UX/UI & Personas](docs/04-ux-context-and-personas.md)** — *"Người dùng thường ở đâu?"* (4 bối cảnh vật lý), 3 Personas, User Journey As-Is/To-Be và Wireflow 5 màn hình cho Sprint 1.
- **[Design System (`MASTER.md` & `tokens.css`)](design-system/dinesync/MASTER.md)** — Hệ màu Crisp FinTech Flat, chữ số bảng giá tabular-nums, VietQR Quiet Zone trắng thuần `#FFFFFF` và 6 ngữ nghĩa trạng thái.
- **[Hệ thống 5 Sơ đồ (`HTML / SVG / PNG`)](docs/diagrams/README.md)** — Toàn bộ sơ đồ hành trình, trạng thái, tuần tự, dữ liệu và thuật toán `BigInt`.
- **[Sprint 0 Plan, Audit & Review](docs/sprints/sprint-0-plan-and-review.md)** — Biên bản Sprint Review, kết quả kiểm định toán học, Definition of Done và Retrospective.
- **[Changelog](CHANGELOG.md)** — Lịch sử phát hành theo từng Sprint.

---

## Tác giả

**Phan Phúc Đạt** — IT Business Analyst & Product Systems  
GitHub: [@phucdatphan](https://github.com/phucdatphan) · Portfolio: [phucdatphan.github.io](https://phucdatphan.github.io)
