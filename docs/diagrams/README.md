# System & UX Diagrams — DineSync

Tập hợp các sơ đồ kiến trúc, hành trình người dùng và máy trạng thái của **DineSync** — sử dụng chung bảng màu **Crisp FinTech Flat** và ngữ nghĩa 6 trạng thái từ [`design-system/dinesync/MASTER.md`](../../design-system/dinesync/MASTER.md).

## Lượt A — Góc nhìn Người dùng & Vòng đời Phòng Ăn

### 1. Hành trình Người dùng & 4 Bối cảnh Sử dụng (`C1`–`C4`)
> [Mở bản HTML tương tác](01-user-journey-contexts.html) · [File SVG gốc](01-user-journey-contexts.svg)

![Hành trình Người dùng & 4 Bối cảnh Sử dụng](01-user-journey-contexts.svg)

---

### 2. Máy Trạng Thái Phòng Ăn (`MealRoom State Machine`) & 6 Trạng Thái Đối Soát
> [Mở bản HTML tương tác](02-meal-room-state-machine.html) · [File SVG gốc](02-meal-room-state-machine.svg)

![Máy Trạng Thái Phòng Ăn và 6 Trạng Thái Đối Soát](02-meal-room-state-machine.svg)

---

## Lượt B — Kiến trúc Đồng bộ, Dữ liệu & Thuật toán *(Kế tiếp)*
3. `03-collaborative-sequence` — Sequence Diagram giữa Host, Khách vãng lai, Bộ máy phân bổ & VietQR
4. `04-data-model-erd` — Sơ đồ thực thể quan hệ (ERD)
5. `05-allocation-rounding-flow` — Flowchart phân bổ tỷ trọng `BigInt` & làm tròn *Largest Remainder*
