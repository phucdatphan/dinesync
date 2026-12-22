# 02. Đặc Tả Nghiệp Vụ & Hệ Thống (BRD / SRS) — DineSync

> **Tài liệu:** Đặc tả yêu cầu kinh doanh & phần mềm (BRD / SRS)  
> **Phiên bản:** `1.1` *(Đã qua rà soát nghiệp vụ & edge cases)*  
> **Liên kết ngược:** [01-origin-story-design-thinking.md](01-origin-story-design-thinking.md)  
> **Liên kết xuôi:** [03-product-backlog.md](03-product-backlog.md) · [04-ux-context-and-personas.md](04-ux-context-and-personas.md)

---

## 1. Bối Cảnh & Mục Tiêu Kinh Doanh (Business Objectives)

| Mã | Mục tiêu (Business Objective) | Thước đo định lượng (Target) |
|---|---|---|
| **BO-01** | Giảm thời gian tranh luận chọn quán ăn nhóm hằng ngày. | Chốt quán trong `≤ 60s` đếm ngược ở ≥ 85% phiên chọn quán. |
| **BO-02** | Giải phóng gánh nặng nhập liệu và chia bill khỏi 1 người Host duy nhất, không phụ thuộc hệ sinh thái giao hàng (Grab/ShopeeFood). | ≥ 80% dòng món ăn tại quán được chính thành viên tự chạm nhận (`Self-Claim`) qua link web không đăng nhập. |
| **BO-03** | Đảm bảo tính chính xác và minh bạch khi chia mọi tổ hợp phí/thuế/voucher và khi mở khóa sửa bill. | **0 VNĐ sai số** giữa tổng tiền các thành viên và tổng hóa đơn thực trả (`∑member_final_total === grand_total`), không chuyển trùng tiền khi mở khóa sửa. |
| **BO-04** | Rút ngắn ma sát thanh toán sau bữa ăn tại Việt Nam. | Sinh mã VietQR động đúng số tiền + nội dung trong `< 1s`; trạng thái đối soát minh bạch cho cả nhóm. |

---

## 2. Phạm Vi Hệ Thống (System Scope)

- **In-Scope (MVP — Sprint 0 đến Sprint 2):**
  - Tạo & tham gia Phòng Ăn (`MealRoom`) qua mã/link/QR không cần đăng nhập; định danh nhóm quen nhẹ không cần đăng ký qua đường dẫn `/g/{group_code}`; bảo mật phiên qua `host_token` + `member_secret` + Recovery Link / PIN 6 số.
  - Quản lý Danh bạ Quán Quen (`VenueDeck`) + Smart Cooldown 3 ngày (`Asia/Ho_Chi_Minh`) + Veto-First Picker 60s + Fair Tie-Breaker.
  - Hai chế độ bữa ăn: **Mode A (Order Pooling + Món tủ + Phiếu gom món + Host chốt giá thực tế)** và **Mode B (Interactive Self-Claim Table phân biệt `SHARED_POOL` & `COUNTED_UNITS`)**.
  - Bộ máy tính toán chính xác bằng số học phân số `BigInt` (`Allocation Engine` + `Largest Remainder` + hỗ trợ Freeship, VAT trên phí phục vụ, ghi đè biên lai POS).
  - Khóa hóa đơn sang `SETTLING` (lưu snapshot `bill_version`) + Mở khóa có `AuditLog`, sổ cái `confirmed_paid_vnd`, VietQR chỉ tính phần chênh lệch (`net_due`) & trạng thái hoàn tiền (`REFUND_DUE`).
  - Sinh VietQR động EMVCo / NAPAS 247 ngay tại client + Đối soát minh bạch + Đóng phòng tường minh (`CLOSED`).
- **In-Scope (Mở rộng — Sprint 3):**
  - Sổ Cơm Trưa (`GroupTab`) gộp nợ nhiều bữa & thuật toán tối giản dòng tiền (`Min-Cash-Flow`).
  - Lịch sử quán quen & thống kê chi tiêu nhóm (`VenueAnalytics`).
- **Out-of-Scope:** Trung gian giữ tiền (Escrow), tích hợp API đặt đơn trực tiếp vào Grab/ShopeeFood, AI OCR ảnh hóa đơn, mạng xã hội đánh giá quán.

---

## 3. Các Bên Liên Quan & Ma Trận RACI (Stakeholders)

| Vai trò | Mô tả | Tạo phòng & Chốt bill | Veto & Chạm món | Xác nhận tiền / Đóng phòng |
|---|---|---|---|---|
| **Host (Người đứng ra / Ứng tiền)** | Người tạo phòng, giữ `host_token`, đặt đơn hoặc nhập bill, quản lý thông tin VietQR, xác nhận tiền & đóng phòng. | **R / A** | **C / I** *(đồng thời là 1 thành viên)* | **R / A** |
| **Member (Thành viên quen)** | Đồng nghiệp / bạn thân dùng chung link nhóm `/g/{group_code}`, có lịch sử Quán Quen & Món Tủ. | **I** | **R** | **C** *(báo đã chuyển / xác nhận nhận hoàn)* |
| **Guest (Khách vãng lai)** | Người đi ăn chung ngẫu hứng 1 lần, vào bằng `/r/{room_code}` không cài app. | **I** | **R** | **C** *(báo đã chuyển)* |
| **System (DineSync Engine)** | Bộ máy xếp hạng Veto/Cooldown, tính toán phân số `BigInt`, sinh VietQR EMVCo và ghi Audit Log. | **R** *(tự động hóa)* | **R** *(đồng bộ & kiểm lỗi)* | **I** *(ghi log & khóa bất biến)* |

---

## 4. Yêu Cầu Chức Năng (Functional Requirements — MoSCoW)

### Module 1: Phòng Ăn, Nhóm Quen & Quyền Điều Phối (`Room, Group & Identity`)
- **FR-01 `[Must]`:** Host tạo `MealRoom` với: tên Host, chế độ bữa ăn (`ORDER_POOLING` hoặc `SELF_CLAIM`), tùy chọn bật/tắt vòng chọn quán (`enable_picking`; nếu tắt thì nhập tên quán trực tiếp), tùy chọn gắn với **Nhóm quen (`/g/{group_code}`)** hoặc tạo mã nhóm mới không cần đăng ký (nếu tạo phòng lẻ không gắn nhóm thì dùng bộ quán mẫu + lịch sử cục bộ trên thiết bị), và thông tin nhận tiền **VietQR** gồm Mã ngân hàng NAPAS (`bank_bin`, 6 chữ số), Số tài khoản (`account_no` — STK), Tên chủ tài khoản (`account_name`, tùy chọn hiển thị đối chiếu) — hoặc chọn chế độ *"Thu tiền mặt / Chưa nhập QR"*.
- **FR-02 `[Must]`:** Sinh `room_code` 6 ký tự dễ đọc (bảng chữ cái 31 ký tự, loại trừ `0/O`, `1/I/L`), đường dẫn `/r/{room_code}` và mã QR tham gia. Áp dụng giới hạn bảo vệ tài nguyên: tối đa **30 thành viên/phòng**, **100 dòng món/phòng**, **10 quán thêm mới/phòng**, đơn giá món `< 500.000.000 VNĐ`.
- **FR-03 `[Must]`:** Thành viên mở `/r/{room_code}` trong trạng thái `PICKING_LOBBY`, `PICKING`, `ORDERING`, hoặc `CLAIMING` chỉ cần nhập `display_name` (2–24 ký tự, loại bỏ khoảng trắng thừa) để tham gia và nhận `member_id` cùng `member_secret` lưu trong trình duyệt.
  - *Chống mạo danh:* Nếu trùng `display_name`, hệ thống **không** cho tự nhận danh tính chỉ bằng 1 chạm; hệ thống gợi ý tên mới (`Minh 2`) hoặc hướng dẫn nhờ Host cấp **Link khôi phục 1 lần** cho thành viên bị đổi trình duyệt (VD: chuyển từ Zalo WebView sang Safari/Chrome).
  - *Trong `SETTLING` / `CLOSED` / `CANCELLED`:* Không cho tạo thành viên mới; hiển thị **Chế độ Xem & Thanh toán (`Read-Only Settlement View`)** cho phép chọn tên mình để xem phiếu & quét VietQR (STK ẩn bớt chữ số giữa cho tới khi bấm xem), nhưng thao tác bấm *"Tôi đã chuyển"* / *"Báo sai sót"* đòi hỏi đúng `member_secret` (hoặc Host xác nhận hộ).
- **FR-04 `[Must]`:** Hệ thống cấp `host_token` (128-bit HTTP-only cookie/token) và **bắt buộc sinh 1 cơ chế khôi phục dự phòng** lúc tạo phòng (Link khôi phục Host 1 chạm để tự lưu hoặc PIN 6 số) nhằm tránh kẹt phòng khi dùng Zalo WebView. Mọi hành động khôi phục PIN bị giới hạn cứng **tối đa 5 lần sai → vô hiệu hóa PIN vĩnh viễn**, đồng thời **thu hồi `host_token` cũ** và ghi `AuditLog`.
- **FR-04b `[Must]` (Hủy phòng):** Host có thể hủy phòng (`CANCELLED`) khi tổng tiền đã xác nhận chuyển (`∑ confirmed_paid_vnd == 0`). Nếu đã có thành viên chuyển tiền thật (`> 0`), hệ thống chặn hủy trực tiếp và yêu cầu Host hoàn tiền/tất toán trước.

### Module 2: Chọn Quán 60 Giây (`Veto-First Smart Picker`)
- **FR-05 `[Must]`:** Hỗ trợ `VenueDeck` gồm: 3 bộ quán mẫu thực tế (*Cơm trưa văn phòng*, *Trà sữa chiều*, *Lẩu/Nướng tối*), danh sách quán quen lưu theo `group_code` (nếu có), và nút *Thêm quán mới* ngay trong phòng (bắt buộc chọn `price_tier` `≤50k / ≤100k / >100k` và gắn ít nhất 1 thẻ loại món để tham gia lọc Veto công bằng).
- **FR-06 `[Must]`:** Mỗi thành viên được chọn tối đa **2 thẻ Veto** từ danh sách thẻ quy định (`NO_SOUP` không đồ nước, `NO_SPICY` không cay, `BUDGET_50K` ≤ 50k, `BUDGET_100K` ≤ 100k, `DINE_IN_ONLY` ăn tại quán, `DELIVERY_ONLY` đặt giao hàng; trong đó `BUDGET_50K` và `BUDGET_100K` loại trừ lẫn nhau, còn `DINE_IN_ONLY`/`DELIVERY_ONLY` tự ẩn nếu mâu thuẫn chế độ phòng), và bình chọn nhanh cho từng quán: **`LIKE` (+20 điểm)**, **`SKIP` (0 điểm)**, hoặc **`VETO_VENUE` (-25 điểm)** (khớp với `BR-01`).
- **FR-07 `[Must]`:** Áp dụng **Smart Cooldown 3 ngày** (theo ngày lịch `Asia/Ho_Chi_Minh`, `UTC+7`) cho các quán có trong `VenueVisitLog` của `group_code` (hoặc lịch sử cục bộ khi tạo phòng lẻ).
- **FR-08 `[Must]`:** Phòng chọn quán khởi tạo ở `PICKING_LOBBY` và **chỉ bắt đầu đồng hồ đếm ngược** (`60s` mặc định; Host chọn được `60s / 90s / 120s`) khi **thành viên thứ 2 tham gia** hoặc **Host bấm *Bắt đầu đếm ngược*** (tránh hết giờ lúc Host đang gửi link sang Zalo). Hệ thống chấm điểm đóng vai trò **gợi ý xếp hạng**: khi hết giờ (hoặc Host bấm *Chốt sớm*), mặc định đề xuất quán cao điểm nhất (kích hoạt **Fair Tie-Breaker** xác định nếu hòa), nhưng **Host giữ quyền xác nhận hoặc đổi thủ công sang bất kỳ quán nào trong bảng xếp hạng (`#2`, `#3` hoặc quán khác trong deck)** ngay lúc chốt hoặc khi đang ở `ORDERING`/`CLAIMING` (VD: quán `#1` hết bàn/đóng cửa), đồng thời tự đồng bộ thực đơn và ghi `AuditLog`.

### Module 3: Hai Chế Độ Bữa Ăn (`Order Pooling & Self-Claim`)
- **FR-09 `[Must]` (Mode A — Order Pooling):** Thành viên thêm món (`name`, `unit_price` dự kiến, `quantity`, `note`) hoặc bấm 1 chạm **"Món tủ"** (lưu theo `(group_code, venue_id, display_name)` hoặc local device). Món do thành viên tạo mặc định gắn `u_{creator, j} = 1` (`SHARED_POOL`). **Quyền Host trước khi khóa:** Host được phép thêm món hộ thành viên đang họp, chỉnh lại đơn giá thực tế theo app giao hàng, hoặc xóa món hết hàng.
- **FR-10 `[Should]` (Mode A — Host Copy Sheet):** Màn hình **Phiếu Gom Đơn** tự động gộp các dòng có cùng `(normalized_name, normalized_note)` thành `3x Cơm sườn bì chả (Không hành)` kèm nút Copy 1 chạm vào clipboard.
- **FR-11 `[Must]` (Mode B — Host Quick Bill Entry):** Host nhập nhanh các dòng món trên hóa đơn (`item_name`, `quantity`, `unit_price` hoặc `line_total`, tự gán `claim_mode = COUNTED_UNITS` khi `quantity > 1` và `SHARED_POOL` khi `quantity == 1`, Host đổi qua lại được bằng 1 chạm), có hỗ trợ nhập nhanh theo mẫu và hiển thị đối chiếu tổng tiền món (`subtotal`) với hóa đơn giấy.
- **FR-12 `[Must]` (Mode B — Self-Claim tương tác):** Thành viên chạm 1 lần vào thẻ món để bật/tắt nhận món (`unit = 1`) hoặc dùng nút `+/-` để nhận nhiều phần nguyên (`u_{i,j} ∈ {0, 1, 2...}`, bị chặn không vượt quá `quantity_j` ở chế độ `COUNTED_UNITS`). Tạm tính cá nhân cập nhật ngay lập tức (`< 100ms` optimistic UI).
- **FR-13 `[Must]` (Unclaimed & Counted Guard):** Trước khi khóa hóa đơn, hệ thống chặn khóa nếu tồn tại:
  1. Bất kỳ dòng món `SHARED_POOL` nào có `U_j == 0` (*chưa ai nhận*), hoặc
  2. Bất kỳ dòng món `COUNTED_UNITS` nào có `U_j !== quantity_j` (*thiếu hoặc dư số lượng*, VD: mới nhận `1/3 lon bia`).
  Hiển thị cảnh báo rõ ràng ngay tại bước chốt cùng các nút sửa 1 chạm: *"Chia đều phần thiếu cho cả bàn"* hoặc *"Chuyển món này sang chia chung"*.

### Module 4: Phân Bổ Tiền, Khóa Hóa Đơn & VietQR (`Allocation & Settlement`)
- **FR-14 `[Must]`:** Host cấu hình điều chỉnh cấp hóa đơn trên `S4`:
  - `voucher` (giảm giá món): `NONE` | `FIXED` | `PERCENT` (có `max_cap` tùy chọn) + tùy chọn nhập thẳng số tiền giảm thực tế theo biên lai POS.
  - `shipping_or_service_fee` (`F ≥ 0`): chọn chế độ chia `EQUAL` (mặc định cho phí ship giao hàng) hoặc `PROPORTIONAL` (mặc định cho phí phục vụ nhà hàng), kèm tùy chọn `shipping_discount` (mã Freeship, tối đa `F`) để trừ trực tiếp vào `F` trước khi chia (`F_net = max(0, F - shipping_discount)`).
  - `vat_rate`: tỷ lệ `%` (gợi ý nhanh `0% / 8% / 10%`), tùy chọn `vat_base` (`AFTER_DISCOUNT` mặc định hoặc `BEFORE_DISCOUNT`), tùy chọn `vat_includes_fee` (`true` mặc định cho phí phục vụ nhà hàng, `false` mặc định cho phí ship), và tùy chọn nhập tay đúng số tiền VAT trên hóa đơn POS.
  - `rounding_unit`: `1` VNĐ (mặc định) hoặc `1000` VNĐ (chỉ bật khi `grand_total % 1000 === 0`).
  - `fee_split_member_ids`: tự động là tập `active_eaters` (`member_subtotal > 0`); riêng trường hợp biên `S == 0` nhưng `F_net > 0`, mặc định chọn tất cả thành viên đã tham gia phòng và cho phép Host tích chọn trên `S4`.
  - Bổ sung form nhập/chỉnh VietQR ngay tại `S4` (hoặc chọn *"Thu tiền mặt / Không dùng QR"*).
- **FR-15 `[Must]`:** Thực thi thuật toán phân bổ bằng **số học phân số `BigInt`** và làm tròn **Largest Remainder Method** (`BR-03`), xuất phiếu giải trình minh bạch từng dòng cho từng thành viên.
- **FR-16 `[Must]` (Lock, Concurrency & Unlock Audit):**
  - Khi Host bấm **Khóa hóa đơn**, request gửi kèm `expected_revision`; nếu có thành viên vừa chạm món trong cửa sổ đồng bộ 2 giây, server trả `409 Conflict` buộc Host xem lại số liệu mới trước khi khóa.
  - Khóa thành công: tăng `bill_version`, lưu snapshot bất biến, chuyển trạng thái sang `SETTLING`, ghi nhận `VenueVisitLog` cho Cooldown 3 ngày.
  - Mở khóa sửa (`UNLOCK`): **chặn mở khóa nếu đang có thành viên ở trạng thái `CLAIMED_PAID` chưa được Host xác nhận hoặc từ chối** (để tránh mất dấu tiền đang chuyển dở). Sau khi giải quyết hết `CLAIMED_PAID`, Host nhập lý do (`≥ 5 ký tự`), ghi `AuditLog` công khai và mở lại `ORDERING`/`CLAIMING`. Nếu Host đổi `bank_bin`/`account_no` sau lần khóa đầu tiên, hệ thống ghi `AuditLog` diff và hiện banner cảnh báo đỏ cho cả phòng.
- **FR-17 `[Must]` (Delta VietQR & Refund Tracking):**
  - Trên mỗi snapshot `bill_version`, tính `net_due_i = final_i - confirmed_paid_vnd_i`:
    - `net_due_i > 0`: sinh mã **VietQR EMVCo** cho đúng số tiền `net_due_i` (nếu `0 < net_due_i < 2.000đ`, cảnh báo giới hạn liên ngân hàng NAPAS 247 và gợi ý trả tiền mặt/bỏ qua).
    - `net_due_i == 0`: giữ `CONFIRMED` (không báo lệch giả).
    - `net_due_i < 0`: chuyển sang **`REFUND_DUE`** (không tự động `CONFIRMED` ngay cả khi `final_i == 0`), hiển thị `Host cần hoàn lại |net_due_i|đ`.
  - Hỗ trợ nút *Lưu ảnh QR*, *Copy STK*, *Copy số tiền*, *Copy nội dung*.
- **FR-18 `[Must]` (Đối soát & Đóng phòng):** Thành viên bấm *"Tôi đã chuyển"* (`PENDING` / `PENDING_DELTA` / `DISPUTED` → `CLAIMED_PAID`) hoặc *"Báo sai sót"* (kèm ghi chú → `DISPUTED`). Host bấm 1 chạm xác nhận (`CONFIRMED`) hoặc hoàn tác (`CONFIRMED → PENDING` nếu bấm nhầm khi phòng chưa đóng), và xác nhận đã hoàn tiền (`REFUND_DUE → CONFIRMED`). Khi 100% thành viên đạt `CONFIRMED`, hệ thống hiện banner nổi bật để Host bấm nút tường minh **Đóng phòng (`CLOSED`)**.

### Module 5: Sổ Cơm Trưa & Thống Kê (`Sprint 3 — Group Tab & Analytics`)
- **FR-19 `[Could]`:** Cho phép gắn nhiều `MealRoom` vào một `GroupTab` theo tuần/tháng, tính số dư ròng (`net_balance`) từng thành viên và gợi ý người có số dư âm sâu nhất ứng trả bữa kế tiếp.
- **FR-20 `[Could]`:** Thuật toán tối giản nợ **Min-Cash-Flow** rút gọn danh sách chuyển khoản xuống tối thiểu (`≤ N - 1` giao dịch, bảo toàn 100% dòng tiền ròng) và sinh VietQR tương ứng.
- **FR-21 `[Could]`:** Dashboard thống kê theo `group_code`: Top Quán Quen hay ăn nhất, tần suất tuần, mức chi trung bình/người và tỷ lệ tiết kiệm từ voucher.

---

## 5. Quy Tắc Nghiệp Vụ & Bảng Quyết Định (Deterministic Business Rules)

### BR-01: Thuật Toán Xếp Hạng Quán, Veto-First & Smart Cooldown

1. **Ánh xạ Thẻ Veto → Điều kiện Vi phạm (`VenueTags`):**

   | Thẻ Veto | Điều kiện quán `v` bị coi là vi phạm | Ràng buộc chọn thẻ |
   |---|---|---|
   | `NO_SOUP` | `v.tags` chứa `SOUP` (phở, bún, hủ tiếu, lẩu nước) | — |
   | `NO_SPICY` | `v.tags` chứa `SPICY` (mì cay, lẩu Thái, bún bò) | — |
   | `BUDGET_50K` | `v.avg_price_vnd > 50000` | Loại trừ lẫn nhau với `BUDGET_100K` |
   | `BUDGET_100K` | `v.avg_price_vnd > 100000` | Loại trừ lẫn nhau với `BUDGET_50K` |
   | `DINE_IN_ONLY` | `v.tags` không chứa `DINE_IN` | Tự ẩn nếu phòng ở chế độ `ORDER_POOLING` |
   | `DELIVERY_ONLY` | `v.tags` không chứa `DELIVERY` | Tự ẩn nếu phòng ở chế độ `SELF_CLAIM` |

2. **Công thức Tính điểm Quán (Soft-Weighted Veto — Zero Dead-End & Zero Whiplash):**
   Thay vì xóa cứng quán làm giao diện giật cục khi có 1 người bấm Veto ở giây thứ 58, mọi thẻ Veto áp dụng **phạt mềm nặng `-35` trên mỗi thành viên duy nhất** có ít nhất 1 thẻ Veto vi phạm quán `v` (một người chọn 2 thẻ cùng vi phạm quán `v` cũng chỉ tính 1 lượt `-35` để chống 1 cá nhân lạm quyền):
   ```text
   Score(v) = 50
            + 20 * count(LIKE trên v)
            - 25 * count(VETO_VENUE trên v)
            - 35 * count(unique_members_with_any_violated_veto_tag(v))
            - CooldownPenalty(days_since_last_visit)
   ```
   - Trên UI, các quán không vi phạm thẻ Veto nào của nhóm luôn xếp thành nhóm *"Phù hợp nhất"* phía trên; nếu **100% quán** đều có ít nhất 1 vi phạm Veto, hệ thống hiển thị banner *"Tiêu chí loại trừ hơi gắt — đang xếp các quán ít vi phạm nhất lên đầu!"* (không bao giờ trả về màn hình rỗng).

3. **Bảng Quyết định `CooldownPenalty` (Theo ngày lịch `Asia/Ho_Chi_Minh`, `UTC+7`):**

   | `days_since_last_visit` (`today_vn - visit_date_vn`) | Nhãn hiển thị trên UI | `CooldownPenalty` |
   |---|---|---:|
   | `0` ngày (Cùng ngày hôm nay) | `Vừa ăn hôm nay` | `-40` |
   | `1` ngày (Hôm qua) | `Vừa ăn hôm qua` | `-40` |
   | `2` ngày | `Ăn cách đây 2 ngày` | `-25` |
   | `3` ngày | `Ăn cách đây 3 ngày` | `-10` |
   | `> 3` ngày hoặc chưa từng ăn | *(Không gắn nhãn)* | `0` |

4. **Chốt quán nguyên tử & Fair Tie-Breaker xác định (Server-Side):**
   - Thực thi qua lazy evaluation nguyên tử trên server (`UPDATE rooms SET status = ... WHERE id = ? AND status = 'PICKING'`) khi `server_now >= picking_deadline_at` hoặc khi Host bấm *Chốt sớm*.
   - Tập ứng viên thắng = mọi quán đạt `Score(v) === max(Score)` (áp dụng thống nhất kể cả khi không có ai vote).
   - Nếu `m == 1` → chốt ngay quán đó.
   - Nếu `m >= 2`:
     1. Sắp xếp `m` quán hòa điểm theo `venue_id ASC`.
     2. Tạo chuỗi seed trên server: `seed = room_code + ":" + picking_deadline_at_utc_sec` *(với chốt sớm: thay bằng `finalized_at_utc_sec` do server sinh, định dạng ISO-8601 UTC chính xác tới giây `YYYY-MM-DDTHH:MM:SSZ`)*.
     3. Tính `hashHex = SHA256(seed)`.
     4. Chỉ số quán thắng: `winnerIndex = Number(BigInt("0x" + hashHex.slice(0, 16)) % BigInt(m))`.
     5. Lưu `tie_breaker_seed` & `tied_venue_ids` vào phòng để mọi thành viên kiểm chứng lại được.

---

### BR-02: Chia Món Chung (`SHARED_POOL`) vs Món Đếm Số Lượng (`COUNTED_UNITS`)

- Với mỗi dòng món `j` có thành tiền `L_j = quantity_j × unit_price_j` (số nguyên VNĐ `≥ 0`), `u_{i,j} ∈ Z_{≥ 0}` là số phần thành viên `i` nhận, và `U_j = ∑_i u_{i,j}`:
  - **Chế độ `SHARED_POOL`** *(mặc định khi `quantity_j == 1`, hoặc Host bật cho món ăn chung như "2 Đĩa bò Mỹ" chia cả bàn)*:
    - Điều kiện hợp lệ trước khi khóa: **`U_j >= 1`**.
  - **Chế độ `COUNTED_UNITS`** *(mặc định khi `quantity_j > 1`, VD: "3 lon bia Tiger — 75.000đ")*:
    - Điều kiện hợp lệ trước khi khóa: **`U_j === quantity_j`** (mỗi phần ứng đúng 1 đơn vị, chặn hoàn toàn lỗi 1 người bấm 1 lon rồi bị tính tiền cả 3 lon khi bạn quên bấm!).
    - Giới hạn nhập: `0 <= u_{i,j} <= quantity_j`.
- Phần tiền món của thành viên `i` trên món `j` được lưu dưới dạng **phân số tối giản `BigInt`** `(num, den)`:
  ```text
  item_share(i, j) = Rational(L_j * u_{i,j}, U_j)
  member_subtotal(i) = ∑_j item_share(i, j)   // Exact Rational
  S = ∑_j L_j                                  // Exact BigInt integer
  ```
- **Thành viên `0đ` và trường hợp biên `S == 0`:**
  - Mặc định tập chịu phí `fee_participants = active_eaters = { i | member_subtotal(i) > 0 }` (người chỉ vào xem link không bị tính phí ship chia đều).
  - Nếu `S == 0` và `F_net > 0`: không thực hiện phép chia `0/0`; chỉ cho phép `fee_mode = EQUAL` chia cho tập `fee_split_member_ids` (mặc định toàn bộ thành viên trong phòng, Host tùy chỉnh được trên `S4`).

---

### BR-03: Bộ Máy Phân Bổ `BigInt` Rational & Làm Tròn *Largest Remainder* (0đ Sai Số)

> **Yêu cầu cài đặt:** Toàn bộ bước tính trong `BR-02` và `BR-03` dùng **số học phân số chính xác `BigInt` (`{ num: bigint, den: bigint }`)**, không dùng số thực dấu phẩy động IEEE-754 `Number`. Cách này tránh lỗi `floor(-1e-11) = -1` khi voucher 100% và sai số `1e-9` trên hóa đơn lớn.

#### 1. Thứ tự tính Tổng hóa đơn (`Grand Total G`)
```text
1. Subtotal (S)              = ∑ L_j
2. Effective Food Discount(D)=
     - Nếu Host nhập tay override_discount_vnd → min(override_discount_vnd, S)
     - NONE    → 0
     - FIXED   → min(voucher_amount, S)
     - PERCENT → min(round_half_up(Rational(S * rate_bps, 10000)), max_cap ?? S)
3. Net Fee (F_net)           = max(0, fee_amount - min(shipping_discount, fee_amount))
4. Taxable Base              = (vat_base == AFTER_DISCOUNT ? (S - D) : S)
                             + (vat_includes_fee ? F_net : 0)
5. VAT Amount (V)            = override_vat_vnd ?? round_half_up(Rational(Taxable Base * vat_bps, 10000))
6. Grand Total (G)           = S - D + F_net + V     (số nguyên BigInt ≥ 0)
```
*(Ghi chú: `rate_bps` và `vat_bps` lưu theo basis points nguyên, VD `8% = 800 bps`, `25% = 2500 bps`.)*

#### 2. Phần chính xác `exact_i` (Exact Rational) của từng thành viên
Với mỗi thành viên `i ∈ active_eaters` có tỷ trọng món `w_i = member_subtotal(i) / S` (nếu `S > 0`):
- `discount_i = D * w_i`
- `fee_i = (fee_mode == EQUAL) ? Rational(F_net, N_active) : F_net * w_i`
- `vat_i = (vat_includes_fee && fee_mode == EQUAL) ? V * ((member_subtotal(i) - discount_i + fee_i) / TaxableBase) : V * w_i` *(khi `TaxableBase > 0`, bảo toàn `∑ vat_i == V`)*
- `exact_i = member_subtotal(i) - discount_i + fee_i + vat_i`  
  *(Bất biến đại số: `∑ exact_i === Rational(G, 1)`.)*

#### 3. Làm tròn *Largest Remainder* & Phá Hòa Không Thiên Vị Host
- Bước làm tròn `U ∈ {1, 1000}`: chỉ cho phép `U = 1000` khi `G % 1000n === 0n`; ngược lại khóa về `U = 1`.
- Với mỗi `i` có `exact_i = num_i / den_i` (`num_i >= 0n`):
  - `base_i = (num_i / (den_i * U)) * U` *(phép chia nguyên `BigInt` không bao giờ âm hay lệch float)*
  - `rem_i = exact_i - Rational(base_i, 1)` *(đại số chính xác, `0 <= rem_i < U`)*
- Số bước dư cần phân bổ: `K = (G - ∑ base_i) / U` (`0 <= K < N_active`).
- Sắp xếp thành viên theo thứ tự xác định 100% không thiên vị Host:
  1. `rem_i` **giảm dần** *(so sánh nhân chéo `BigInt`: `a.num * b.den` vs `b.num * a.den` — 0 sai số)*
  2. Nếu `rem_i` bằng nhau: `member_subtotal(i)` **giảm dần**
  3. Nếu vẫn bằng nhau: **`SHA256(room_code + ":" + member_id)` tăng dần** *(xác định 100% nhưng không dồn phần lẻ vĩnh viễn lên Host!)*
- Cộng `+U` cho đúng `K` người đứng đầu → `final_i`.
- Dòng giải trình làm tròn trên phiếu cá nhân: **`rounding_adj_i = final_i - exact_i`** (khi hiển thị phiếu `S5`, các dòng con có phân số hiển thị 2 chữ số thập phân kèm dòng `Điều chỉnh làm tròn` để mắt thường kiểm cộng ra khớp `final_i`).

#### 4. Ba Ví Dụ Tính Toán Minh Họa (Đã Kiểm Chứng Bằng `Fraction` Exact Math)

##### Ví dụ 1 — Đặt cơm trưa văn phòng (Voucher `%` có trần + Ship chia đều, `U = 1 VNĐ`)
- **Đầu vào:** Minh (`65.000đ`), Lan (`45.000đ`), Tuấn (`90.000đ`) → `S = 200.000đ`.  
  Voucher `25%` trần `40.000đ` → `D = 40.000đ`. Ship `F_net = 20.000đ` (`EQUAL` 3 người). VAT `0%`.  
  → **`Grand Total G = 180.000đ`**.

| Thành viên | Tiền món (`S_i`) | Giảm giá (`-D_i`) | Ship (`+F_i`) | Chính xác (`exact_i`) | Phần nguyên (`base_i`) | Dư (`rem_i`) | Bước `+U` | Điều chỉnh ròng (`final - exact`) | **Phải trả (`final_i`)** |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Tuấn | 90.000 | -18.000 | +6.666,67 | 78.666,67 | 78.666 | 2/3 | +1 | +0,33đ | **78.667đ** |
| Minh | 65.000 | -13.000 | +6.666,67 | 58.666,67 | 58.666 | 2/3 | +1 | +0,33đ | **58.667đ** |
| Lan | 45.000 | -9.000 | +6.666,67 | 42.666,67 | 42.666 | 2/3 | 0 | -0,67đ | **42.666đ** |
| **Tổng** | **200.000** | **-40.000** | **+20.000** | **180.000** | **179.998** | **K = 2** | **+2đ** | **0,00đ** | **180.000đ (0đ lệch)** |

##### Ví dụ 2 — Ăn lẩu tối 4 người (`SHARED_POOL` + `COUNTED_UNITS` bia 2+1=3 + Giảm 10% + VAT 8%, `U = 1 VNĐ`)
- **Đầu vào:** Nồi lẩu Thái `320.000đ` (`SHARED_POOL`, 4 người → `80k`), Đĩa bò Mỹ `150.000đ` (`SHARED_POOL`, Minh/Tuấn/Hoa → `50k`), 3 lon bia `75.000đ` (`COUNTED_UNITS`: Minh 2, Tuấn 1 → `2+1=3` hợp lệ), 2 trà đào `60.000đ` (`COUNTED_UNITS`: Lan 1, Hoa 1 → `1+1=2` hợp lệ).  
  `S = 605.000đ`; Giảm `10%` → `D = 60.500đ`; VAT `8%` (`AFTER_DISCOUNT`) → `V = 43.560đ`.  
  → **`Grand Total G = 588.060đ`** *(Do `G % 1000 !== 0`, hệ thống khóa `U = 1 VNĐ`)*.

| Thành viên | Tiền món (`S_i`) | Giảm 10% (`-D_i`) | VAT 8% (`+V_i`) | Điều chỉnh ròng | **Phải trả (`final_i`)** |
|---|---:|---:|---:|---:|---:|
| Minh | 180.000 | -18.000 | +12.960 | 0đ | **174.960đ** |
| Hoa | 160.000 | -16.000 | +11.520 | 0đ | **155.520đ** |
| Tuấn | 155.000 | -15.500 | +11.160 | 0đ | **150.660đ** |
| Lan | 110.000 | -11.000 | +7.920 | 0đ | **106.920đ** |
| **Tổng** | **605.000** | **-60.500** | **+43.560** | **0đ** | **588.060đ (0đ lệch)** |

##### Ví dụ 3 — Làm tròn đẹp `1.000 VNĐ` (Khi `G % 1000 === 0`)
- **Đầu vào:** An (`70.000đ`), Bình (`50.000đ`), Chi (`40.000đ`) → `S = 160.000đ`.  
  Phí phục vụ `F_net = 15.000đ` (`PROPORTIONAL`) − Voucher cố định `D = 25.000đ` → **`Grand Total G = 150.000đ`** (bật `U = 1.000 VNĐ`).

| Thành viên | Tiền món (`S_i`) | Chính xác (`exact_i`) | Phần nguyên nghìn (`base_i`) | Dư (`rem_i`) | Bước `+U` (`K = 2`) | Điều chỉnh ròng (`final - exact`) | **Phải trả (`final_i`)** |
|---|---:|---:|---:|---:|---:|---:|---:|
| Bình | 50.000 | 46.875 | 46.000 | **875** (#1) | +1.000 | +125đ | **47.000đ** |
| An | 70.000 | 65.625 | 65.000 | **625** (#2) | +1.000 | +375đ | **66.000đ** |
| Chi | 40.000 | 37.500 | 37.000 | **500** (#3) | 0 | -500đ | **37.000đ** |
| **Tổng** | **160.000** | **150.000** | **148.000** | **K = 2** | **+2.000đ** | **0đ** | **150.000đ (0đ lệch)** |

---

### BR-04: Máy Trạng Thái Phòng Ăn (`MealRoom State Machine`)

**Enum trạng thái duy nhất toàn hệ thống:** `DRAFT`, `PICKING_LOBBY`, `PICKING`, `ORDERING`, `CLAIMING`, `SETTLING`, `CLOSED`, `CANCELLED`. *(Ghi chú: "Khóa hóa đơn" là hành động chuyển trạng thái vào `SETTLING`, không phải trạng thái riêng tồn tại song song.)*

| Trạng thái hiện tại | Hành động / Sự kiện | Điều kiện chặn (Guard Condition) | Trạng thái mới | Tác dụng phụ (Side Effect) |
|---|---|---|---|---|
| `DRAFT` | Host tạo phòng (`enable_picking = true`) | `deck.length >= 2` | `PICKING_LOBBY` | Sẵn sàng chia sẻ link/QR; đồng hồ chưa chạy. *(Nếu `deck.length == 1`, tự bỏ qua chọn quán sang `ORDERING`/`CLAIMING`.)* |
| `DRAFT` | Host tạo phòng (`enable_picking = false`) | Đã có tên quán | `ORDERING` / `CLAIMING` | Vào thẳng bước gom món hoặc nhập bill. |
| `PICKING_LOBBY` | Thành viên thứ 2 vào phòng **HOẶC** Host bấm *Bắt đầu đếm ngược* | — | `PICKING` | Server thiết lập `picking_deadline_at = server_now + duration`. |
| `PICKING` | `server_now >= picking_deadline_at` **HOẶC** Host bấm *Chốt sớm* | Cập nhật nguyên tử `WHERE status = 'PICKING'` | `ORDERING` *(Mode A)* / `CLAIMING` *(Mode B)* | Lưu `selected_venue_id`, danh sách `runner_up_venues`, và `tie_breaker_seed` nếu hòa. |
| `ORDERING` / `CLAIMING` | Host bấm *Đổi quán (`#2`, `#3`...)* | Quán mới thuộc danh sách đề xuất của phòng | `ORDERING` / `CLAIMING` | Cập nhật `selected_venue_id`, đồng bộ menu/món gợi ý, ghi `AuditLog` và thông báo cho cả phòng. |
| `ORDERING` / `CLAIMING` | Host bấm **Khóa hóa đơn** (`expected_revision`) | `revision == expected_revision` **AND** `items.length > 0` **AND** mọi `SHARED_POOL` có `U_j >= 1` **AND** mọi `COUNTED_UNITS` có `U_j == quantity_j` **AND** đã cấu hình VietQR hoặc chọn *"Tiền mặt"* | `SETTLING` | Tăng `bill_version` (`+1`), lưu snapshot bất biến, tính `net_due_i = final_i - confirmed_paid_vnd_i`, sinh VietQR delta / `REFUND_DUE`; ghi `VenueVisitLog` ở lần khóa đầu tiên (`bill_version == 1`). |
| `SETTLING` | Host bấm **Mở khóa để sửa** | Không có thành viên nào đang ở `CLAIMED_PAID` **AND** nhập `unlock_reason` (`≥ 5` ký tự) | `ORDERING` / `CLAIMING` | Ghi `AuditLog` công khai; giữ nguyên `confirmed_paid_vnd_i` của các giao dịch đã xác nhận. |
| `SETTLING` | Host bấm **Đóng phòng** *(tường minh)* | 100% thành viên đạt trạng thái `CONFIRMED` (`net_due_i == 0` và không còn `REFUND_DUE`/`DISPUTED`) | `CLOSED` | Chuyển phòng sang chỉ đọc; bắt đầu đếm ngược 7 ngày tự động ẩn PII STK Host khỏi public API. |
| Mọi trạng thái ≠ `CLOSED` | Host bấm **Hủy phòng** | `∑ confirmed_paid_vnd_i == 0` | `CANCELLED` | Ghi `AuditLog`, thu hồi `VenueVisitLog` (nếu đã ghi ở lần khóa trước). |

---

### BR-05: Đặc Tả VietQR EMVCo (NAPAS 247) & Trạng Thái Đối Soát (`Settlement Lifecycle`)

1. **Đặc tả Payload VietQR sinh phía Client (EMVCo QRCPS / NAPAS 247):**
   - `Tag 00`: `"01"` (Payload Format Indicator)
   - `Tag 01`: `"12"` (Dynamic QR — có kèm số tiền cụ thể)
   - `Tag 38` (Merchant Account Info — VietQR):
     - Sub-tag `00`: `"A000000727"` (NAPAS AID)
     - Sub-tag `01`: Nested TLV gồm `00 = bank_bin` (6 chữ số, VD `970436` VCB, `970407` TCB, `970422` MB) và `01 = account_no` (6–19 ký tự)
     - Sub-tag `02`: `"QRIBFTTA"` (Chuyển nhanh NAPAS 247 đến số tài khoản)
   - `Tag 53`: `"704"` (VND) · `Tag 54`: `String(net_due_i)` (số nguyên dương, tối đa 13 ký tự) · `Tag 58`: `"VN"`
   - `Tag 62` → Sub-tag `08` (`add_info`): định dạng gọn **`DS <ROOM6> <SHORT_NAME>`** (tổng tối đa **25 ký tự** ASCII `[A-Z0-9 ]` không dấu → dành trọn **15 ký tự** cho tên thành viên; nếu cắt gọn bị trùng 2 người, tự thêm hậu tố `2`, `3` để tránh trùng nội dung sao kê).
   - `Tag 63`: Checksum **CRC-16/CCITT-FALSE** (`poly 0x1021`, `init 0xFFFF`, 4 ký tự hex in hoa).
   - *Ràng buộc thực tế NAPAS 247:* Nếu `0 < net_due_i < 2.000đ` (thường gặp ở khoản bù sau mở khóa), hiển thị cảnh báo giới hạn giao dịch tối thiểu liên ngân hàng và gợi ý trả tiền mặt hoặc Host bấm xác nhận bỏ qua.

2. **Enum Trạng thái Đối soát (6 trạng thái):**
   - `PENDING`: Chưa chuyển khoản (`net_due_i == final_i > 0`).
   - `PENDING_DELTA`: Cần chuyển bù sau khi Host mở khóa sửa bill (`0 < net_due_i < final_i`). VietQR chỉ chứa đúng **`net_due_i`**.
   - `CLAIMED_PAID`: Thành viên đã bấm *"Tôi đã chuyển"* (chờ Host kiểm tra sao kê).
   - `DISPUTED`: Thành viên bấm *"Báo sai sót"* kèm ghi chú. Hỗ trợ chuyển `DISPUTED → CLAIMED_PAID` nếu đã thống nhất miệng, hoặc Host mở khóa sửa bill.
   - `REFUND_DUE`: Host đã nhận thừa tiền sau khi mở khóa giảm bill (`net_due_i < 0`, bao gồm cả trường hợp `new_final_i == 0` nhưng trước đó đã trả `50.000đ`). Chuyển sang `CONFIRMED` khi Host xác nhận đã hoàn đủ `|net_due_i|đ` (cập nhật `confirmed_paid_vnd_i = final_i`).
   - `CONFIRMED`: Đã hoàn tất (`net_due_i == 0`). Chính Host mang cờ `is_host_payer = true` và các thành viên `0đ` (chưa từng chuyển tiền) mang cờ `is_zero_due = true` đều ở `CONFIRMED` ngay khi khóa. Khi phòng còn ở `SETTLING`, Host có nút **Hoàn tác xác nhận (`CONFIRMED → PENDING`/`PENDING_DELTA`)** phòng trường hợp bấm nhầm.

---

## 6. Yêu Cầu Phi Chức Năng (Non-Functional Requirements)

| Nhóm | Yêu cầu cụ thể |
|---|---|
| **Hiệu năng (Performance)** | Thời gian tải trang đầu (LCP) `< 1.5s` trên mạng 4G; phản hồi chạm món (`Self-Claim`) `< 100ms` (optimistic UI); đồng bộ giữa các thiết bị trong phòng `< 2s`. |
| **Khả năng truy cập & Di động (A11y & Mobile)** | Thiết kế **Mobile-First** (viewport mục tiêu `390×844px`, không cuộn ngang); vùng chạm nút tối thiểu `44×44px`, khoảng cách giữa các chip ≥ `8px`; độ tương phản chữ ≥ `4.5:1` (WCAG 2.1 AA); dùng `font-variant-numeric: tabular-nums` cho mọi cột số tiền; icon SVG đồng nhất. |
| **Bảo mật & Quyền riêng tư (Security & Privacy)** | Kiểm tra `host_token` phía server cho **toàn bộ** thao tác quản trị (`items`, `adjustments`, `vietqr`, `lock/unlock`, `confirm`, `cancel`, `close`); kiểm tra `member_secret` cho thao tác `CLAIMED_PAID`/`DISPUTED`; khóa PIN 6 số sau 5 lần sai; rate-limit theo IP trên `/r/{room_code}`; tự động ẩn (`redact`) `account_no` khỏi public GET API sau **7 ngày** kể từ khi `CLOSED` hoặc `CANCELLED`. |
| **Khả năng chịu lỗi (Resilience)** | Khi mất mạng tạm thời ở quán ăn/bãi xe, hiển thị banner trạng thái kết nối và giữ nguyên ảnh VietQR đã render client-side để hoàn tất thanh toán. |

---

## 7. Giả Định, Rủi Ro & Điểm Mở (Assumptions, Risks & Open Questions)

| Loại | Nội dung | Hướng xử lý / Giảm thiểu |
|---|---|---|
| **Giả định** | Host và thành viên sử dụng app ngân hàng/Ví điện tử hỗ trợ VietQR (phổ biến tại VN). | Luôn có nút Copy STK + Số tiền + Nội dung dự phòng và tùy chọn *"Thu tiền mặt"* ngay tại `S4`. |
| **Rủi ro 1** | Mất `localStorage` khi chuyển giữa Zalo WebView và Safari/Chrome. | Bắt buộc cấp Recovery Link / PIN 6 số cho Host ngay tại `S1`; với thành viên, Host có nút cấp Link khôi phục 1 lần trong phòng. |
| **Rủi ro 2** | Đổi STK VietQR gian lận hoặc mở khóa sửa bill sau khi có người đã chuyển khoản. | Khóa PIN 5 lần sai + thu hồi token cũ; cảnh báo đỏ toàn phòng nếu STK đổi sau lần khóa đầu; `BR-04`/`BR-05` dùng sổ cái `confirmed_paid_vnd` để chỉ tạo VietQR bù `net_due` hoặc `REFUND_DUE`. |
| **Điểm mở (đóng đầu Sprint 2)** | Cơ chế đồng bộ live trên Vercel (Smart Polling 2s vs Server-Sent Events vs Supabase Realtime). | Chốt trong tài liệu thiết kế kỹ thuật đầu Sprint 2 dựa trên hạ tầng triển khai thực tế. |
