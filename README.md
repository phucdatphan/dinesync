# DineSync — Chọn Quán 60 Giây · Tự Chạm Nhận Món · Chốt Tiền VietQR

> **Sản phẩm web xây dựng trọn vòng đời End-to-End** *(Design Thinking → Product & Business Analysis → System Diagrams → Mobile-First UX/UI Prototype & Figma → TDD Full-Stack Web App → Public Release)*, quản lý theo **Agile / Scrum**.

[![Sprint 0](https://img.shields.io/badge/Sprint%200-Discovery%20%26%20BA%20Specs-2e7d32)](docs/sprints/sprint-0-plan-and-review.md)
[![Sprint 1](https://img.shields.io/badge/Sprint%201-Diagrams%20%26%20Prototype-orange)](docs/04-ux-context-and-personas.md)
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
| Giải quyết *"Trưa nay ăn gì?"* | ❌ | ⚠️ Tự gõ, hay hòa | ❌ | ✅ **Veto-First 60s + Cooldown 3 ngày + Vòng quay công bằng** |
| Ăn tại quán (lẩu/nướng) & mọi app giao hàng | ❌ Khóa trong Grab | ❌ | ⚠️ 1 Host gõ tay | ✅ **Platform-Agnostic: Gom đơn & Tự chạm món chung/riêng** |
| Khách tham gia không cần tải app / đăng nhập | ❌ Bắt buộc app | ⚠️ Chung chat | ❌ Bắt đăng ký | ✅ **1 link/QR web — nhập tên là vào ngay** |
| Chia VAT, Ship & Voucher có trần không lệch tổng | ⚠️ Nội bộ Grab | ❌ | ⚠️ Khó cấu hình | ✅ **Proportional Engine + Largest Remainder (0đ sai số)** |
| Thanh toán & đối soát tại Việt Nam | ⚠️ Nội bộ Grab | ❌ Gõ tay STK | ❌ Không VietQR | ✅ **VietQR EMVCo động + State Machine đối soát + Audit Log** |

---

## 3. Lộ Trình Agile / Scrum (Public Dần Dần Theo Thực Tế)

| Sprint | Release Tag | Trọng tâm & Đầu ra chính | Trạng thái |
|---|---|---|---|
| **Sprint 0** | `v0.1.0-discovery` | Khởi tạo repo, Origin Story & Design Thinking, đặc tả BRD/SRS (3 ví dụ kiểm chứng 0đ sai số), Product Backlog 12 User Stories, Phân tích Ngữ cảnh UX/UI, rà soát đặc tả & GitHub Milestones/Issues. | ✅ **Hoàn tất** |
| **Sprint 1** | `v0.2.0-prototype` | **5 sơ đồ kiến trúc & nghiệp vụ (HTML/SVG/PNG) + Design System + Interactive 5-Screen Mobile-First Prototype + Đồng bộ Figma** *(Cổng duyệt UX trước khi code)*. | 🔜 **Tiếp theo** |
| **Sprint 2** | `v0.5.0-mvp` | **Core Domain Engine (TDD, 0đ drift)** + Web App Full-Stack **Next.js App Router + TypeScript + Tailwind** + UAT 12 Stories + Code Review. | 🗓️ Đã lên kế hoạch |
| **Sprint 3** | `v1.0.0` | **Sổ Cơm Trưa & Tối giản nợ (`Min-Cash-Flow`)**, Thống kê Quán Quen, Deploy Live **Vercel**, và Portfolio Case Study Dossier. | 🗓️ Đã lên kế hoạch |

---

## 4. Mục Lục Tài Liệu Dự Án (Sprint 0)

- **[01. Origin Story & Phân tích Design Thinking](docs/01-origin-story-design-thinking.md)** — Câu chuyện thực tế, 5 Whys, POV, HMW, so sánh Grab Nhóm và lý do hình thành từng tính năng (`F1–F6`).
- **[02. Đặc tả Nghiệp vụ & Hệ thống (BRD / SRS)](docs/02-brd-srs.md)** — Functional/Non-Functional Requirements, Decision Tables (`BR-01`..`BR-05`), 3 ví dụ tính toán 0đ sai số, Meal Room State Machine & đặc tả VietQR EMVCo.
- **[03. Product Backlog & Lộ trình Sprint](docs/03-product-backlog.md)** — 5 Epics, 12 User Stories theo tiêu chí INVEST, MoSCoW và Acceptance Criteria `Given-When-Then`.
- **[04. Phân tích Ngữ cảnh UX/UI & Personas](docs/04-ux-context-and-personas.md)** — *"Người dùng thường ở đâu?"* (4 bối cảnh vật lý), 3 Personas, User Journey As-Is/To-Be và Wireflow 5 màn hình cho Sprint 1.
- **[Sprint 0 Plan, Audit & Review](docs/sprints/sprint-0-plan-and-review.md)** — Biên bản Sprint Review, kết quả kiểm định toán học & audit độc lập, Definition of Done và Retrospective.
- **[Changelog](CHANGELOG.md)** — Lịch sử phát hành theo từng Sprint.

---

## Tác giả

**Phan Phúc Đạt** — IT Business Analyst & Product Systems  
GitHub: [@phucdatphan](https://github.com/phucdatphan) · Portfolio: [phucdatphan.github.io](https://phucdatphan.github.io)
