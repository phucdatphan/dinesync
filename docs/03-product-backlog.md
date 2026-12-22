# 03. Product Backlog & Lộ Trình Sprint (Agile / Scrum) — DineSync

> **Vai trò:** Product Owner  
> **Khung quản lý:** Scrum · INVEST · MoSCoW · Fibonacci Story Points  
> **Phiên bản:** `1.1` *(Đã đồng bộ toàn bộ chỉnh sửa từ Audit Sprint 0)*  
> **Liên kết đặc tả:** [02-brd-srs.md](02-brd-srs.md)

---

## 1. Cấu Trúc Epics

| Mã Epic | Tên Epic | Giá trị cốt lõi (Outcome) | Sprint mục tiêu |
|---|---|---|---|
| **E1** | Zero-Friction Meal Room & Group | Mở phòng & tham gia trong 10 giây qua link web không cần đăng nhập; nhóm quen dùng chung `/g/{group_code}`. | Sprint 1 (Prototype) · Sprint 2 (MVP) |
| **E2** | 60s Veto-First Picker | Chấm dứt cảnh *"sao cũng được"* nhờ lọc loại trừ 5 giây, Cooldown 3 ngày và vòng quay công bằng xác định. | Sprint 1 (Prototype) · Sprint 2 (MVP) |
| **E3** | Dual-Mode Order & Self-Claim | Dùng cho cả đặt giao hàng (*Món tủ* + *Phiếu gom đơn*) lẫn ăn tại quán (*Chạm món `SHARED_POOL` / `COUNTED_UNITS`*). | Sprint 1 (Prototype) · Sprint 2 (MVP) |
| **E4** | Allocation Engine & VietQR | Chia tỷ trọng bằng `BigInt` rational 0đ sai số, khóa bill có Audit Log, Delta VietQR & đối soát tường minh. | Sprint 1 (Prototype) · Sprint 2 (MVP) |
| **E5** | Rolling Group Tab & Analytics | Gộp sổ cơm trưa nhiều bữa (`Min-Cash-Flow`) và thống kê Quán Quen. | Sprint 3 (v1.0 Launch) |

---

## 2. Danh Sách 12 User Stories Cốt Lõi (INVEST & Gherkin AC)

### Epic E1 — Zero-Friction Meal Room & Group

#### `US-01` — Host tạo phòng ăn mới trong < 10 giây (kèm Nhóm quen & Khôi phục Host)
- **Story:** Là **Host (Minh)**, tôi muốn tạo phòng ăn mới (có thể gắn vào Nhóm quen `/g/{group_code}`), lưu sẵn thông tin VietQR và nhận link/PIN khôi phục Host để chia sẻ nhanh mà không sợ mất quyền quản trị trên Zalo WebView.
- **Ưu tiên:** `Must` · **Story Points:** `3` · **Traces:** `FR-01`, `FR-02`, `FR-04`, `FR-04b`
- **Acceptance Criteria:**
  - **AC1 (Happy path):** **Given** Host ở `S1`, **When** nhập tên, chọn chế độ (`Đặt giao hàng` / `Ăn tại quán`), chọn bật/tắt vòng chọn quán và bấm *Tạo phòng*, **Then** hệ thống sinh `room_code` 6 ký tự (không chứa `0/O/1/I/L`), hiện Link/QR chia sẻ, lưu `host_token` và hiển thị 1-tap *Sao chép Link khôi phục Host* (hoặc PIN 6 số).
  - **AC2 (Group bookmark & saved VietQR):** **Given** Host mở từ link nhóm `/g/{group_code}` hoặc đã từng lưu VietQR trên thiết bị, **When** tạo phòng mới, **Then** phòng tự kế thừa `VenueDeck` + lịch sử Cooldown của nhóm và tự điền sẵn Ngân hàng/STK Host.
  - **AC3 (Host PIN security & Cancel guard):** **Given** kẻ lạ thử sai PIN 6 số khôi phục Host `5 lần`, **When** gửi lần thử thứ 5, **Then** PIN bị khóa vĩnh viễn; ngoài ra Host chỉ được hủy phòng (`CANCELLED`) khi `∑ confirmed_paid_vnd == 0`.

#### `US-02` — Khách vãng lai tham gia phòng an toàn không cần đăng ký
- **Story:** Là **Khách vãng lai (Tuấn)**, tôi muốn mở link phòng và chỉ cần nhập tên ngắn để tham gia ngay, đồng thời không ai có thể mạo danh tài khoản của tôi trong phòng.
- **Ưu tiên:** `Must` · **Story Points:** `3` · **Traces:** `FR-03`
- **Acceptance Criteria:**
  - **AC1 (Fast join):** **Given** phòng ở trạng thái `PICKING_LOBBY`, `PICKING`, `ORDERING`, hoặc `CLAIMING`, **When** khách mở `/r/{room_code}`, nhập tên `Tuấn` (2–24 ký tự) và bấm *Vào phòng*, **Then** cấp `member_secret` và vào thẳng màn hình hiện tại trong `< 2s`.
  - **AC2 (Anti-impersonation on duplicate name):** **Given** phòng đã có thành viên `Minh`, **When** khách khác nhập `Minh`, **Then** hệ thống chặn chiếm phiên tự động, gợi ý tên `Minh 2` hoặc hiển thị hướng dẫn *"Nhờ Host cấp Link khôi phục 1 lần nếu bạn vừa đổi trình duyệt"*.
  - **AC3 (Settling / Closed Read-Only view):** **Given** phòng đang ở `SETTLING`, `CLOSED` hoặc `CANCELLED`, **When** người dùng không có `member_secret` mở link, **Then** không tạo thành viên mới mà mở *Chế độ Xem & Thanh toán* (xem phiếu & quét VietQR được, nhưng không tự bấm `CLAIMED_PAID`/`DISPUTED` thay người khác).

---

### Epic E2 — 60s Veto-First Restaurant Picker

#### `US-03` — Thành viên gửi thẻ Veto, bình chọn nhanh & thêm quán mới
- **Story:** Là **Thành viên bận rộn (Lan)**, tôi muốn bấm tối đa 2 thẻ loại trừ (VD: *Không đồ nước*, *≤ 50k*) và bấm Thích / Bỏ qua / Loại trên 3–5 quán (hoặc thêm nhanh 1 quán mới) trong 5 giây.
- **Ưu tiên:** `Must` · **Story Points:** `5` · **Traces:** `FR-05`, `FR-06`, `BR-01`
- **Acceptance Criteria:**
  - **AC1 (Soft-Weighted Veto ranking — No Dead-End):** **Given** phòng đang ở `PICKING` với 8 quán, **When** Lan chọn `Không đồ nước` và `≤ 50k`, **Then** quán vi phạm bị trừ `-35 điểm/người` và đẩy xuống dưới; nếu 100% quán đều vi phạm, vẫn giữ danh sách xếp hạng kèm banner *"Tiêu chí hơi gắt — đang xếp quán ít vi phạm nhất lên đầu"*.
  - **AC2 (Quick Vote & Max 2 vetoes):** **Given** thành viên đã chọn 2 thẻ Veto, **When** bấm thẻ thứ 3, **Then** hệ thống chặn chọn quá 2 thẻ (và tự loại trừ lẫn nhau giữa `≤ 50k` và `≤ 100k`); thành viên bấm `LIKE (+20)`, `SKIP (0)`, hoặc `VETO_VENUE (-25)` trên từng quán cập nhật bảng xếp hạng tức thì.
  - **AC3 (Add custom venue):** **Given** quán ruột chưa có trong deck, **When** thành viên bấm *Thêm quán mới* và nhập tên + mức giá (`≤50k/≤100k/>100k`) + thẻ loại món, **Then** quán xuất hiện ngay trong vòng chọn quán hiện tại (tối đa 10 quán thêm mới/phòng).

#### `US-04` — Smart Cooldown 3 ngày chống lặp quán quen
- **Story:** Là **Thành viên nhóm quen**, tôi muốn các quán nhóm vừa ăn trong 3 ngày gần đây (giờ Việt Nam `UTC+7`) tự động gắn nhãn cảnh báo và bị trừ điểm ưu tiên để tránh ăn lặp món.
- **Ưu tiên:** `Must` · **Story Points:** `3` · **Traces:** `FR-07`, `BR-01`
- **Acceptance Criteria:**
  - **AC1 (Day 0 & Day 1 badges):** **Given** nhóm chốt *Cơm Tấm Cali* sáng nay (`0` ngày) hoặc hôm qua (`1` ngày), **When** mở vòng chọn quán mới, **Then** hiển thị nhãn `Vừa ăn hôm nay` / `Vừa ăn hôm qua` và trừ `-40 điểm`.
  - **AC2 (Decay curve):** **Given** quán ăn cách đây `2`, `3`, `4` ngày lịch (`UTC+7`), **When** tính điểm, **Then** mức trừ lần lượt là `-25`, `-10`, và `0`.

#### `US-05` — Khởi động đếm ngược thông minh, Vòng quay công bằng & Quyền Host đổi quán linh hoạt
- **Story:** Là **Host**, tôi muốn đồng hồ 60s chỉ chạy khi có đồng đội vào phòng (hoặc khi tôi bấm bắt đầu), gợi ý quán công bằng khi hòa điểm, và cho phép tôi chủ động đổi sang quán `#2`, `#3` hoặc quán khác trong deck nếu quán `#1` hết bàn hoặc đóng cửa.
- **Ưu tiên:** `Must` · **Story Points:** `3` · **Traces:** `FR-08`, `BR-01`, `BR-04`
- **Acceptance Criteria:**
  - **AC1 (Lobby trigger):** **Given** Host vừa tạo phòng ở `PICKING_LOBBY`, **When** thành viên thứ 2 tham gia (hoặc Host bấm *Bắt đầu đếm ngược*), **Then** trạng thái chuyển sang `PICKING` và đồng hồ bắt đầu đếm ngược `60s/90s/120s`.
  - **AC2 (Server-deterministic Tie-Breaker):** **Given** hết giờ (hoặc Host bấm *Chốt sớm*) và có `m ≥ 2` quán hòa điểm cao nhất, **When** server chốt nguyên tử, **Then** sắp xếp theo `venue_id ASC`, chọn quán thắng bằng `BigInt("0x"+SHA256(seed).slice(0,16)) % m` và lưu seed công khai để kiểm chứng.
  - **AC3 (Flexible Host venue override):** **Given** phòng đã có bảng xếp hạng sau `PICKING` (hoặc đang ở `ORDERING`/`CLAIMING`) nhưng quán `#1` hết bàn hoặc đóng cửa trên ShopeeFood/Grab, **When** Host bấm chọn thủ công sang quán `#2`, `#3` hoặc một quán khác trong deck, **Then** phòng cập nhật `selected_venue_id`, tự đồng bộ thực đơn tương ứng và ghi `AuditLog`.

---

### Epic E3 — Dual-Mode Order Pooling & Self-Claim

#### `US-06` — Đặt món cá nhân, "Món Tủ" 1 chạm & Host đối soát giá thực tế (Mode A)
- **Story:** Là **Thành viên (Mode A)**, tôi muốn thêm món + ghi chú hoặc chọn 1 chạm *Món tủ* lần trước, và Host có thể cập nhật lại giá thực tế trên app giao hàng trước khi khóa đơn.
- **Ưu tiên:** `Must` · **Story Points:** `3` · **Traces:** `FR-09`
- **Acceptance Criteria:**
  - **AC1 (Add & 1-tap favorite):** **Given** phòng ở `ORDERING`, **When** thành viên thêm *"Cơm sườn bì chả · 50.000đ · Không hành"* hoặc bấm chip *"Món tủ lần trước"*, **Then** món gắn tự động với người tạo và cập nhật tạm tính ngay.
  - **AC2 (Host reconciliation):** **Given** giá trên ShopeeFood chênh `3.000đ` hoặc 1 món hết hàng, **When** Host chỉnh đơn giá / xóa món / thêm món hộ thành viên đang họp, **Then** tổng tạm tính của người đó cập nhật chính xác trước khi chuyển sang `S4`.

#### `US-07` — Phiếu Gom Đơn tự gộp món & Copy 1 chạm cho Host (Mode A)
- **Story:** Là **Host (Mode A)**, tôi muốn xem danh sách tự động gộp các món giống nhau và copy nhanh để đặt trên ShopeeFood/Grab/Be hoặc gọi quán.
- **Ưu tiên:** `Should` · **Story Points:** `2` · **Traces:** `FR-10`
- **Acceptance Criteria:**
  - **AC1 (Grouping):** **Given** 3 người đặt *"Cơm sườn bì"* ghi chú *"Không hành"* và 1 người ghi chú *"Thêm trứng"*, **When** Host mở tab *Phiếu Gom Đơn*, **Then** hiển thị `3x Cơm sườn bì (Không hành)` và `1x Cơm sườn bì (Thêm trứng)`.
  - **AC2 (1-tap copy):** **Given** Host bấm *Copy Phiếu Gom Đơn*, **When** dán vào ứng dụng khác, **Then** văn bản rõ số lượng, ghi chú và tổng tiền món dự kiến.

#### `US-08` — Nhập bill nhanh (Host) & Tự chạm nhận món `SHARED_POOL` / `COUNTED_UNITS` (Mode B)
- **Story:** Là **Host & Thành viên (Mode B — Ăn quán)**, Host muốn nhập nhanh các dòng món khớp hóa đơn giấy và mọi thành viên tự chạm nhận món chung hoặc số lượng riêng để không bị tính thừa/thiếu.
- **Ưu tiên:** `Must` · **Story Points:** `5` · **Traces:** `FR-11`, `FR-12`, `FR-13`, `BR-02`
- **Acceptance Criteria:**
  - **AC1 (Host quick entry & subtotal check):** **Given** Host ở `CLAIMING`, **When** thêm dòng *"3 lon bia Tiger · 25.000đ/lon"* (`quantity = 3`), **Then** hệ thống tự gắn chế độ `COUNTED_UNITS`, thành tiền `75.000đ`, và cập nhật tổng đối chiếu hóa đơn giấy ngay trên thanh tiêu đề.
  - **AC2 (Shared vs Counted tapping):** **Given** *"Nồi lẩu Thái — 320.000đ"* (`SHARED_POOL`) đã có 3 người chạm và *"3 lon bia Tiger"* (`COUNTED_UNITS`) có Minh bấm `2`, **When** thành viên thứ 4 chạm nồi lẩu và Tuấn bấm `1` lon bia, **Then** nồi lẩu chia `80.000đ/người` và bia chia Minh `50.000đ` / Tuấn `25.000đ` (đủ `3/3`).
  - **AC3 (Unclaimed & Counted Guard):** **Given** *"Khăn lạnh — 20.000đ"* có `U = 0` hoặc *"3 lon bia"* mới có Minh nhận `1/3 lon`, **When** Host bấm *Khóa hóa đơn*, **Then** hệ thống chặn khóa, liệt kê chính xác món chưa đủ và cung cấp nút 1 chạm *"Chia đều phần thiếu cho cả bàn"* hoặc *"Chuyển sang chia chung"*.

---

### Epic E4 — Proportional Allocation, Audit Lock & VietQR Settlement

#### `US-09` — Phân bổ `BigInt` Rational (Ship/Freeship, VAT, Voucher có trần) & 0đ Sai Số
- **Story:** Là **Host**, tôi muốn nhập phí ship/phí phục vụ, mã Freeship, VAT và mã giảm giá có trần để hệ thống chia tỷ trọng chính xác bằng phân số `BigInt` và khớp tổng hóa đơn 100%.
- **Ưu tiên:** `Must` · **Story Points:** `5` · **Traces:** `FR-14`, `FR-15`, `BR-03`
- **Acceptance Criteria:**
  - **AC1 (Capped voucher + equal ship + zero drift):** **Given** Ví dụ 1 trong `BR-03` (`S = 200k`, voucher `25%` trần `40k`, ship `20k` chia đều), **When** tính phân bổ `U = 1 VNĐ`, **Then** trả về chính xác Tuấn `78.667đ`, Minh `58.667đ`, Lan `42.666đ` (tổng = `180.000đ`, 0đ sai số) và hiển thị dòng `Điều chỉnh làm tròn`.
  - **AC2 (Real VN receipt flexibility & 1,000đ guard):** **Given** hóa đơn có mã Freeship trừ vào phí ship hoặc VAT tính trên cả phí phục vụ (hoặc `G = 588.060đ` không chia hết `1.000`), **When** Host cấu hình trên `S4`, **Then** hệ thống tính chính xác theo `BR-03` và tự khóa tùy chọn `1.000đ` khi `G % 1000 !== 0`.
  - **AC3 (100% voucher & zero-meal exclusion):** **Given** voucher giảm `100%` (`D == S`) hoặc có thành viên `0đ` trong phòng, **When** chạy engine, **Then** không phát sinh số âm (`-1đ`) và thành viên `0đ` không bị gánh phí ship chia đều.

#### `US-10` — Khóa hóa đơn chống xung đột & Mở khóa có sổ cái `confirmed_paid_vnd` + Audit Log
- **Story:** Là **Host**, tôi muốn khóa hóa đơn an toàn (không bị lệch nếu ai đó vừa chạm món ở giây cuối) và khi bắt buộc phải mở khóa sửa thì giữ nguyên tiền người đã trả để không ai chuyển trùng.
- **Ưu tiên:** `Must` · **Story Points:** `5` · **Traces:** `FR-16`, `FR-17`, `BR-04`, `BR-05`
- **Acceptance Criteria:**
  - **AC1 (Optimistic concurrency on lock):** **Given** Lan vừa chạm thêm món khiến `revision` tăng ngay lúc Host bấm *Khóa hóa đơn*, **When** server kiểm tra `expected_revision`, **Then** trả `409 Conflict` và yêu cầu Host rà soát lại bảng chia mới trước khi khóa sang `SETTLING`.
  - **AC2 (Unlock requires resolving `CLAIMED_PAID` & tracks Delta/Refund):** **Given** hóa đơn ở `SETTLING`, Minh đã `CONFIRMED` `100.000đ` cho Lan, **When** Host giải quyết hết `CLAIMED_PAID`, nhập lý do mở khóa (ghi `AuditLog`), sửa bill rồi khóa lại (`bill_version = 2`):
    - Nếu phần mới của Lan là `120.000đ` → trạng thái `PENDING_DELTA`, VietQR chỉ ghi **`20.000đ`**.
    - Nếu phần mới của Lan là `80.000đ` (hoặc `0đ`) → trạng thái **`REFUND_DUE`**, hiển thị Host cần hoàn lại `20.000đ` (hoặc `100.000đ`), không tự `CONFIRMED`.
    - Nếu phần mới vẫn là `100.000đ` → giữ nguyên `CONFIRMED`.

#### `US-11` — Phiếu giải trình từng đồng, VietQR EMVCo động, Báo sai sót & Đóng phòng tường minh
- **Story:** Là **Thành viên & Host**, tôi muốn xem bảng giải trình minh bạch kèm mã VietQR (NAPAS 247), báo đã chuyển hoặc báo sai sót, và Host xác nhận/đóng phòng tường minh.
- **Ưu tiên:** `Must` · **Story Points:** `5` · **Traces:** `FR-17`, `FR-18`, `BR-05`
- **Acceptance Criteria:**
  - **AC1 (EMVCo VietQR + breakdown):** **Given** phòng ở `SETTLING`, **When** Lan mở phiếu phần mình, **Then** hiển thị giải trình từng dòng (khớp `final_i`), mã VietQR sinh phía client theo quy cách EMVCo CRC-16 với memo `DS <ROOM6> <TEN>` (`≤ 25` ký tự ASCII), nút Copy STK/Số tiền, và nút *"Tôi đã chuyển"* (`CLAIMED_PAID`).
  - **AC2 (Dispute & resolution):** **Given** Lan thấy sai món và bấm *"Báo sai sót"* kèm ghi chú, **When** gửi thành công, **Then** trạng thái chuyển `DISPUTED` hiện nổi bật phía Host; nếu cả hai thống nhất miệng, Lan có thể chuyển thẳng `DISPUTED → CLAIMED_PAID`.
  - **AC3 (Explicit Close & Undo):** **Given** Host lỡ bấm nhầm *Xác nhận* cho Tuấn, **When** phòng vẫn ở `SETTLING`, **Then** Host có thể hoàn tác `CONFIRMED → PENDING`; khi 100% thành viên `CONFIRMED`, hệ thống hiện banner nổi bật để Host bấm **Đóng phòng (`CLOSED`)**.

---

### Epic E5 — Rolling Group Tab & Analytics *(Sprint 3)*

#### `US-12` — Sổ Cơm Trưa & Tối giản nợ tuần (`Min-Cash-Flow`)
- **Story:** Là **Thành viên nhóm ăn hằng tuần**, tôi muốn gộp nhiều bữa ăn vào Sổ Cơm Trưa và cuối tuần tối giản số lượt chuyển khoản để không phải chuyển lắt nhắt mỗi ngày.
- **Ưu tiên:** `Could` · **Story Points:** `8` · **Traces:** `FR-19`, `FR-20`
- **Acceptance Criteria:**
  - **AC1 (Net balance conservation):** **Given** nhóm 5 người ăn 4 bữa trong tuần với 3 người ứng trả khác nhau, **When** bấm *Tất toán tuần*, **Then** danh sách lệnh chuyển khoản tối giản có số giao dịch `≤ 4` (`N - 1`) và tổng thu/chi ròng của từng thành viên khớp `100%` (0đ sai số) với sổ gốc.
  - **AC2 (Smart rotation hint):** **Given** nhóm mở bữa ăn mới trong cùng `GroupTab`, **When** hệ thống tính số dư ròng hiện tại, **Then** gợi ý thành viên có số dư âm sâu nhất là người nên ứng trả hôm nay để tự cân bằng sổ.

---

## 3. Đánh Giá INVEST & Phân Bổ Theo Sprint

| Sprint | Release Tag | Phạm vi chính | Stories / Deliverables | Tổng Story Points |
|---|---|---|---|---:|
| **Sprint 0** | `v0.1.0-discovery` | Khởi tạo repo, Origin Story, BRD/SRS v1.1, Product Backlog, UX Context, Rà soát đặc tả | Setup + 4 BA/UX Docs + Spec Review + GitHub Milestones/Issues | `8` *(Discovery)* |
| **Sprint 1** | `v0.2.0-prototype` | **5 Sơ đồ kiến trúc/nghiệp vụ + Design System + Interactive 5-Screen Prototype + Figma Sync** | Prototype covering `US-01`..`US-11` + UX Review/Audit | `13` *(Design Gate)* |
| **Sprint 2** | `v0.5.0-mvp` | **Core Domain Engine (`BigInt` TDD, 0đ drift) + Next.js App Router Full-Stack MVP + UAT** | `US-01`..`US-11` (Production Code + Tests + Code Review) | `42` *(Core MVP)* |
| **Sprint 3** | `v1.0.0` | **Sổ Cơm Trưa (`US-12`: 8pt) + Analytics Quán Quen `FR-21`, Polish/Harden, Live Vercel Deploy & Portfolio Case Study (8pt)** | `US-12` + `FR-21` + Live Deploy + Portfolio Dossier | `16` *(Scale & Launch)* |

> **Kiểm tra INVEST:** Cả 12 stories đều độc lập theo lát cắt dọc (`Independent`), chi tiết giao diện được kiểm chứng linh hoạt qua Prototype ở Sprint 1 (`Negotiable`), mang giá trị trực tiếp (`Valuable`), ước lượng bằng Fibonacci (`Estimable`), gọn vừa trong Sprint (`Small` — `US-12` 8pt sẽ tách thành 2 sub-tasks khi vào Sprint 3), và có `Given-When-Then` đo được (`Testable`).
