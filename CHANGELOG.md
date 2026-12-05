# Changelog

Tất cả các thay đổi đáng chú ý của **DineSync** được ghi nhận theo định dạng [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) và gắn thẻ theo từng Sprint Agile/Scrum.

## [Unreleased]
### Planned for Sprint 1 (`v0.2.0-prototype`)
- 5 sơ đồ kiến trúc & nghiệp vụ (HTML/SVG/PNG): User Journey, Meal Room State Machine, Collaborative Sequence, ERD, Allocation & Rounding Flowchart.
- Design System (`design-system/dinesync/MASTER.md` & CSS tokens).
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
