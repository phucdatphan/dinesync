# System & UX Diagrams — DineSync

Tập hợp trọn bộ **5 sơ đồ kiến trúc, dữ liệu, thuật toán và hành trình người dùng** của **DineSync** — sử dụng chung bảng màu **Crisp FinTech Flat** và ngữ nghĩa 6 trạng thái đối soát từ [`design-system/dinesync/MASTER.md`](../../design-system/dinesync/MASTER.md).

> Mỗi sơ đồ đều có sẵn bản **HTML tương tác**, **SVG vector gốc**, và **PNG xuất sẵn độ nét cao** (`Be Vietnam Pro` + `JetBrains Mono`) để hiển thị đồng nhất trực tiếp trên GitHub.

---

## Lượt A — Góc nhìn Người dùng & Vòng đời Phòng Ăn

### 1. Hành trình Người dùng & 4 Bối cảnh Sử dụng (`C1`–`C4`)
> [HTML tương tác](01-user-journey-contexts.html) · [SVG vector](01-user-journey-contexts.svg) · [PNG screenshot](screenshots/01-user-journey-contexts.png)

Bản đồ cảm xúc 5 giai đoạn của **Host (Minh)** từ lúc tạo phòng 5 giây ở bàn làm việc (`C1–C2`), qua điểm nghẽn ánh sáng yếu/ồn tại bàn lẩu (`C3 — Self-Claim & COUNTED_UNITS`), đến khi quét VietQR chốt tiền ngay ở bãi giữ xe (`C4`).

![Hành trình Người dùng & 4 Bối cảnh Sử dụng](screenshots/01-user-journey-contexts.png)

---

### 2. Máy Trạng Thái Phòng Ăn (`MealRoom State Machine`) & 6 Trạng Thái Đối Soát
> [HTML tương tác](02-meal-room-state-machine.html) · [SVG vector](02-meal-room-state-machine.svg) · [PNG screenshot](screenshots/02-meal-room-state-machine.png)

Ánh xạ đặc tả `BR-04` & `BR-05`: 8 trạng thái vòng đời (`DRAFT → PICKING_LOBBY → PICKING → ORDERING/CLAIMING → SETTLING → CLOSED/CANCELLED`), quyền Host đổi quán linh hoạt (`override_venue` chọn `#2/#3`), luật chặn mở khóa khi còn `CLAIMED_PAID`, và 6 trạng thái đối soát bên trong `SETTLING`.

![Máy Trạng Thái Phòng Ăn và 6 Trạng Thái Đối Soát](screenshots/02-meal-room-state-machine.png)

---

## Lượt B — Kiến trúc Đồng bộ, Dữ liệu & Thuật toán

### 3. Luồng Tương Tác Đồng Bộ (`Collaborative Sequence`)
> [HTML tương tác](03-collaborative-sequence.html) · [SVG vector](03-collaborative-sequence.svg) · [PNG screenshot](screenshots/03-collaborative-sequence.png)

Trình tự 11 thông điệp giữa `Host (Minh)`, `Thành viên (Lan)`, `DineSync Engine` và `VietQR EMVCo` phía client, gồm khối `ALT` phân nhánh giữa xung đột khóa lạc quan (`409 Conflict` khi vừa có người chạm món ở giây cuối) và luồng chốt `SETTLING` → tạo QR NAPAS 247 CRC-16 → `CLOSED`.

![Luồng Tương Tác Đồng Bộ DineSync](screenshots/03-collaborative-sequence.png)

---

### 4. Mô Hình Thực Thể Quan Hệ (`Data Model ERD`)
> [HTML tương tác](04-data-model-erd.html) · [SVG vector](04-data-model-erd.svg) · [PNG screenshot](screenshots/04-data-model-erd.png)

Lược đồ 9 thực thể xoay quanh aggregate root `MealRoom` (`Group`, `Venue`, `VenueVisitLog`, `RoomMember`, `AuditLog`, `BillItem`, `ItemClaim`, `SettlementRecord`), tách bạch `SHARED_POOL` vs `COUNTED_UNITS` và giữ riêng sổ `confirmed_paid_vnd` để tính `net_due` khi mở khóa sửa bill.

![Mô Hình Thực Thể Quan Hệ DineSync](screenshots/04-data-model-erd.png)

---

### 5. Lưu Đồ Thuật Toán Phân Bổ `BigInt` & Làm Tròn *Largest Remainder*
> [HTML tương tác](05-allocation-rounding-flow.html) · [SVG vector](05-allocation-rounding-flow.svg) · [PNG screenshot](screenshots/05-allocation-rounding-flow.png)

Lưu đồ quyết định kiểm tra bước làm tròn `1.000đ` (`G % 1000 == 0`), tính phân số hữu tỷ `BigInt` (0 dùng float), phân bổ phần dư `K` theo *Largest Remainder* với `SHA256(room:id)` chống thiên vị Host và 3 đầu ra đối soát (`PENDING / PENDING_DELTA`, `CONFIRMED`, `REFUND_DUE`).

![Lưu Đồ Phân Bổ BigInt và Largest Remainder](screenshots/05-allocation-rounding-flow.png)
