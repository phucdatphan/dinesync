# Changelog

Tất cả các thay đổi đáng chú ý của **DineSync** được ghi nhận theo định dạng [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) và gắn thẻ theo từng Sprint Agile/Scrum.

## [Unreleased]
### Added in Sprint 1 (Design System & Diagrams — Chặng 1.1 – 1.2)
- Hệ thống thiết kế **Crisp FinTech Flat** (`design-system/dinesync/MASTER.md`, `tokens.css`, `preview.html`) với ngữ nghĩa 6 trạng thái đối soát, khung VietQR Quiet Zone `#FFFFFF`, font `Be Vietnam Pro` + `JetBrains Mono` (`tabular-nums`) và vùng chạm tối thiểu `44×44px`.
- Bộ **5 sơ đồ kiến trúc, dữ liệu, thuật toán và UX** hoàn chỉnh ở cả 3 định dạng **HTML tương tác / SVG vector / PNG độ nét cao** (`docs/diagrams/`):
  - `01-user-journey-contexts`: Hành trình người dùng 5 bước qua 4 bối cảnh thực tế `C1–C4`.
  - `02-meal-room-state-machine`: Máy trạng thái 8 node `MealRoom` và 6 trạng thái đối soát.
  - `03-collaborative-sequence`: Luồng 11 thông điệp giữa Host, Thành viên, Engine và VietQR client-side kèm nhánh `409 Conflict`.
  - `04-data-model-erd`: Mô hình thực thể 9 bảng xoay quanh `MealRoom`.
  - `05-allocation-rounding-flow`: Lưu đồ phân bổ `BigInt`, *Largest Remainder* chống thiên vị bằng `SHA256` và nhánh `PENDING_DELTA` / `REFUND_DUE`.

### Changed in Sprint 1
- Cập nhật `FR-08`, `BR-04` (`docs/02-brd-srs.md`), `US-05` (`docs/03-product-backlog.md`) và Sơ đồ `02`: chuẩn hóa bảng điểm 60s ở vai trò gợi ý xếp hạng, cho phép Host đổi thủ công sang bất kỳ quán nào trong danh sách (`#2`, `#3` hoặc quán khác trong deck) kèm đồng bộ thực đơn và ghi `AuditLog`.

### Remaining for Sprint 1 (`v0.2.0-prototype`)
- Interactive Mobile-First Prototype 5 màn hình (`prototype/`) kèm kiểm định UX/a11y.
- Đồng bộ wireframe/màn hình và diagram lên Figma.

## [0.1.0-discovery] - 2026-12-05
### Added
- Khởi tạo repository công khai **DineSync** (`phucdatphan/dinesync`) theo quy trình Agile/Scrum.
- Bộ tài liệu Product Discovery & Business Analysis:
  - `docs/01-origin-story-design-thinking.md`: Origin Story 3 cảnh, 5 Whys, POV, HMW, so sánh GrabFood Nhóm, Feature Blueprint `F1–F6` kèm Design Rationale.
  - `docs/02-brd-srs.md` (`v1.1`): BRD/SRS đầy đủ (đã qua rà soát nghiệp vụ & edge cases), 22 Functional Requirements, 5 Business Rules xác định (`BR-01`..`BR-05`: Soft-Weighted Veto, `SHARED_POOL`/`COUNTED_UNITS`, `BigInt` Rational Largest Remainder, `confirmed_paid_vnd` & `REFUND_DUE`, EMVCo VietQR TLV), và 3 ví dụ kiểm chứng 0đ sai số.
  - `docs/03-product-backlog.md`: 5 Epics, 12 User Stories (INVEST, MoSCoW, Gherkin AC) và bảng phân bổ Sprint 0–3.
  - `docs/04-ux-context-and-personas.md`: Ma trận 4 bối cảnh sử dụng thực tế, 3 Personas, User Journey As-Is vs To-Be và Wireflow 5 màn hình cho Sprint 1.
  - `docs/sprints/sprint-0-plan-and-review.md`: Biên bản Sprint 0 Review, Audit Findings, DoD & Retrospective.
- Thiết lập GitHub Milestones (Sprint 0–3), Labels và Backlog Issues trên `phucdatphan/dinesync`.
