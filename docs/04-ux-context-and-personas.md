# 04. Phân Tích Ngữ Cảnh Sử Dụng ("Người Dùng Thường Ở Đâu?"), Personas & Kiến Trúc UX/UI

> **Mục tiêu:** Làm đầu vào trực tiếp cho **Sprint 1** (vẽ 5 sơ đồ hệ thống, xây Design System, dựng Interactive Prototype và đồng bộ Figma) để mọi quyết định về bố cục, vùng chạm, màu sắc và hành trình tương tác đều bám sát **môi trường vật lý thật** của người dùng.  
> **Phiên bản:** `1.1` *(Đã đồng bộ toàn bộ chỉnh sửa từ Audit Sprint 0)*  
> **Liên kết:** [01-origin-story-design-thinking.md](01-origin-story-design-thinking.md) · [02-brd-srs.md](02-brd-srs.md) · [03-product-backlog.md](03-product-backlog.md)

---

## 1. Người Dùng Thường Ở Đâu Khi Mở DineSync? (Context-of-Use Matrix)

Một sai lầm phổ biến khi thiết kế web app chia tiền là thiết kế như bảng tính trên laptop 15 inch, trong khi **85% thao tác thực tế diễn ra trên điện thoại cầm 1 tay trong điều kiện vội vã hoặc ồn ào**.

| # | Bối cảnh vật lý & Thời điểm | Thiết bị & Tư thế | Trạng thái tâm lý & Ràng buộc | Ràng buộc thiết kế UX/UI bắt buộc |
|---|---|---|---|---|
| **C1** | **11:15 AM — Tại bàn làm việc / Giảng đường** *(Nhận link trong Zalo / Slack)* | Điện thoại cầm 1 tay (hay mở trong **Zalo WebView**) hoặc tab nhỏ trên Desktop. | Đang bận họp/code, chỉ có **15–30 giây** chú ý; ngại phải nghĩ tên quán, sợ mất quyền phòng nếu đổi sang Safari/Chrome. | **Zero-login**, vào thẳng màn hình Veto chỉ **2–3 chạm**, có nhắc lưu *Link khôi phục Host*, đồng hồ 60s chỉ bắt đầu chạy khi người thứ 2 vào hoặc Host bấm Bắt đầu. |
| **C2** | **11:35 AM — Host đang đặt app giao hàng** *(ShopeeFood / Grab / Be / Gọi quán)* | Mobile, chuyển app liên tục (**App-Switching**). | Áp lực đặt nhanh trước khi hết mã giảm giá giờ trưa; dễ đặt thiếu ghi chú *"không hành / ít đá"*. | Tab **Phiếu Gom Đơn** tự gộp món giống nhau (`3x`), nút **Copy 1 chạm**, ô nhập nhanh phí ship (`15k`, `20k`), voucher và VAT (`0%`, `8%`, `10%`) tách bạch rõ ràng. |
| **C3** | **19:45 PM — Bàn ăn quán lẩu/nướng** *(Đang ăn hoặc vừa ăn xong)* | Mobile cầm **1 tay** (tay kia cầm đũa/ly nước), quán ồn, ánh sáng vàng/yếu. | Không muốn gõ bàn phím dài; cần **chạm nhanh món mình ăn** và kiểm tra rõ món chung vs món đếm số lượng (bia/nước). | **Thumb-Zone Bottom Bar** (tạm tính cá nhân & CTA chính ở đáy màn hình); nút chạm món tối thiểu **`44×44px`**, khoảng cách chip ≥ `8px`; độ tương phản chữ ≥ **`4.5:1`**; chữ số tiền dùng **`tabular-nums`**. |
| **C4** | **20:50 PM — Đứng dậy tính tiền / Ra bãi giữ xe** | Mobile, đang di chuyển, mạng 4G đôi khi chập chờn, chuyển sang app ngân hàng / Ví điện tử. | Muốn quét VietQR trả xong trong **10 giây** rồi cất điện thoại; ghét phải copy-paste tay 3 lần. | Thẻ **VietQR full-clarity** đặt ngay trên cùng của `S5` + nút **Lưu ảnh QR** & **Copy STK/Số tiền** dự phòng + CTA *"Tôi đã chuyển"* lớn ở vùng ngón cái; giữ nguyên QR sinh phía client cả khi rớt mạng tạm thời. |

---

## 2. Chân Dung Người Dùng (Personas)

### Persona 1 — Minh (26 tuổi, Senior BA / Team Lead) · *"The Reluctant Host"*
- **Hành vi:** Thường là người có ví điện tử / thẻ tín dụng sẵn tiền nên hay đứng ra đặt cơm trưa cho team 6–8 người hoặc trả trước bill lẩu cuối tuần.
- **Nỗi đau lớn nhất:** Tốn 20 phút gom đơn, hay bị lệch vài nghìn đồng khi chia voucher có trần, sợ lỡ mở khóa sửa bill làm bạn bè chuyển tiền 2 lần, và **cực kỳ ngại nhắn Zalo nhắc nợ 35.000đ**.
- **Câu nói đặc trưng:** *"Tôi không ngại trả trước, tôi chỉ ngại lúc ngồi chia tiền rồi phải mở miệng đòi từng người."*
- **Tiêu chí hài lòng:** Tạo phòng 5 giây, copy phiếu gom đơn 1 chạm, chia tiền 0đ lệch, nhìn 1 bảng biết ai đã chuyển mà không cần nhắn nhắc.

### Persona 2 — Lan (23 tuổi, Product Designer / Dev) · *"The Busy Collaborator"*
- **Hành vi:** Giữa trưa hay bận họp, thường trả lời *"sao cũng được"* nhưng thực tế có gu rõ ràng (không ăn đồ cay, ngân sách trưa **`≤ 50.000đ`** khớp thẻ `BUDGET_50K`, trà sữa luôn 30% đường ít đá).
- **Nỗi đau lớn nhất:** Bị đồng nghiệp gán nhầm món hoặc không hiểu vì sao phần mình lại ra con số `58.667đ` trong khi gọi hộp cơm `50.000đ`.
- **Câu nói đặc trưng:** *"Cho mình bấm cái gì mình không ăn trong 5 giây là được, và khi trả tiền cho mình thấy rõ từng dòng cộng trừ."*
- **Tiêu chí hài lòng:** Veto 2 chạm, bấm 1 chạm *"Món tủ"*, phiếu thanh toán giải trình từng đồng minh bạch.

### Persona 3 — Tuấn (25 tuổi, Bạn đại học đi ăn chung) · *"The Zero-Install Guest"*
- **Hành vi:** Lâu lâu tụ tập ăn tối với nhóm bạn cũ, không thích tải thêm app hay tạo tài khoản mới cho những thứ thỉnh thoảng mới dùng.
- **Nỗi đau lớn nhất:** Bị gửi link app bắt đăng ký email/OTP nên bỏ qua luôn, nhờ bạn tính giùm rồi quên chuyển tiền.
- **Câu nói đặc trưng:** *"Gửi link web hay QR đi, nhập tên xong chạm món rồi quét trả luôn cho gọn."*
- **Tiêu chí hài lòng:** Quét QR trên bàn → nhập tên `Tuấn` → chạm 3 món → quét VietQR xong trong dưới 1 phút.

---

## 3. Hành Trình Người Dùng: As-Is vs. To-Be (User Journey)

| Giai đoạn | **As-Is (Hiện tại — Zalo + Grab + Máy tính)** | **To-Be (Với DineSync)** | Điểm đổi mới UX |
|---|---|---|---|
| **1. Khởi tạo** | Nhắn vào group chat *"Trưa nay ăn gì?"* → chờ im lặng. | Host bấm **Tạo phòng (5s)** (gắn Nhóm quen `/g/{group_code}` nếu có) → gửi 1 Link/QR vào group. | Không cần tạo tài khoản, nhớ sẵn STK VietQR + Link khôi phục Host chống rớt phiên Zalo. |
| **2. Chọn quán** | 15–25 phút tranh luận, gợi ý trúng quán vừa ăn hôm qua, hòa phiếu không ai dám chốt. | **Lobby chờ người thứ 2 → Veto 5s + Cooldown 3 ngày + Đếm ngược 60s** → hòa thì chạy **Vòng quay công bằng**. | Tận dụng tâm lý loại trừ (Veto) với phạt mềm không bao giờ vào ngõ cụt. |
| **3. Chọn / Chia món** | Nhắn món rải rác trong chat (trôi tin nhắn) hoặc 1 Host gõ tay bill quán lúc về nhà. | **Dual-Mode:** Gom đơn + *Món tủ* 1 chạm (giao hàng) hoặc **Tự chạm `SHARED_POOL` / `COUNTED_UNITS`** (ăn quán). | Đảo ngược gánh nặng nhập liệu từ 1 Host sang N thành viên; chống tính thừa món đếm số lượng. |
| **4. Tính phí & Khóa** | Bấm máy tính tay, chia sai voucher có trần, tổng lệch 3k–7k. | Nhập Ship/Freeship/VAT/Voucher → **`BigInt` Largest Remainder (0đ lệch)** → **Khóa bill có `AuditLog`**. | Giải trình từng đồng công khai; chặn món thiếu/mồ côi trước khi khóa. |
| **5. Thanh toán** | Gửi STK dạng text → gõ tay số tiền lẻ → 3 ngày sau Host ngại đòi nợ. | **VietQR động EMVCo (chỉ thu phần chênh lệch nếu sửa bill)** + *"Tôi đã chuyển"* + Host xác nhận & bấm **Đóng phòng**. | Xóa ma sát xã hội; ghi Cooldown quán ngay khi khóa hóa đơn lần đầu. |

---

## 4. Kiến Trúc Thông Tin & Đặc Tả 5 Màn Hình Prototype (Sprint 1 Blueprint)

Đây là hợp đồng thiết kế trực tiếp cho **Sprint 1** (xây Design System, dựng Interactive Mobile-First Prototype và đồng bộ Figma):

### Nguyên tắc thị giác & tương tác
- **Chế độ bề mặt (*Operate Mode*):** Tập trung vào hoàn thành tác vụ tốc độ cao, quét thông tin trong 1 ánh nhìn, ít trang trí thừa; cá tính thương hiệu thể hiện qua khoảng trắng thoáng, bảng màu ẩm thực ấm áp và phản hồi tương tác sắc nét.
- **Không dùng Emoji thay icon chức năng:** Toàn bộ icon (đồng hồ, thích, bỏ qua, loại trừ, chia sẻ, QR, khóa, cảnh báo, xác nhận) dùng **SVG nét đồng nhất** (`20px–24px`, `stroke-width: 1.75–2px`).
- **Role Switcher riêng cho bản Prototype Sprint 1:** Thanh chuyển vai trò gọn trên cùng (chỉ xuất hiện trong bản Prototype) cho phép bấm chuyển nhanh góc nhìn giữa **Host (Minh)** ↔ **Thành viên (Lan)** ↔ **Khách (Tuấn)** để trải nghiệm trọn bộ tương tác nhiều người ngay trên 1 màn hình.

### Wireflow 5 Màn Hình Cốt Lõi & Các Sub-view Bắt Buộc (`S1` → `S5`)

1. **`S1` — Khởi tạo, Vào Phòng & Khôi phục (`Entry, Lobby & Join`)**
   - **Tạo phòng (Host):** Chọn chế độ (*Gom đơn giao hàng* / *Tự chạm ăn tại quán*), gắn/tạo **Nhóm quen (`/g/{group_code}`)**, bật/tắt vòng chọn quán (nếu tắt → hiện ô nhập tên quán ngay), Card VietQR lưu sẵn (hoặc chọn *"Thu tiền mặt"*), Instant Share Sheet (Link + QR + nút *Lưu Link/PIN 6 số khôi phục Host*).
   - **Vào phòng trực tiếp (`/r/{room_code}` — Guest):** Ô nhập tên ngắn + xử lý chống trùng tên (`Minh 2` / nhờ Host cấp link khôi phục) + chế độ *Chỉ đọc* khi phòng đã `SETTLING`/`CLOSED`/`CANCELLED`.

2. **`S2` — Phòng Chọn Quán 60 Giây (`Veto-First Picker & Fair Tie-Breaker`)**
   - **Trạng thái Lobby:** Hiện số thành viên đã vào + cấu hình thời gian (`60s / 90s / 120s`) + nút **Bắt đầu đếm ngược** (hoặc tự chạy khi người thứ 2 tham gia).
   - **Trạng thái Voting:** Sticky Countdown Header (`00:48` + nút Host *Chốt sớm*), Veto Tag Chips tối đa 2 thẻ (tự loại trừ giữa `≤ 50k` & `≤ 100k`), nút *Thêm quán mới* (modal nhập tên + mức giá + thẻ món), Danh sách Quán Quen có badge **Cooldown** (`Vừa ăn hôm nay / hôm qua`), bộ 3 nút SVG `44×44px` (**Thích +20 · Bỏ qua 0 · Loại -25**), Banner giải thích khi 100% quán có vi phạm Veto, và Modal **Fair Tie-Breaker Wheel** kèm hiển thị mã seed công khai khi hòa điểm.

3. **`S3` — Mặt Bàn Tương Tác Dual-Mode (`Order Pooling` / `Self-Claim Table`)**
   - **Mode A (Gom đơn):** Chip *"Món tủ lần trước"* 1 chạm, Form thêm món + giá dự kiến + ghi chú, nút Host *Đổi sang quán hạng 2* (nếu quán đóng cửa), quyền Host sửa giá thực tế / thêm món hộ, và Tab **Phiếu Gom Đơn** (`3x` tự gộp + nút Copy 1 chạm).
   - **Mode B (Ăn quán — Self-Claim):**
     - *Host Quick Bill Entry Drawer/Bar:* Form nhập nhanh từng dòng món (tên, số lượng, đơn giá, toggle `Chia chung` vs `Đếm số lượng`) + thanh đối chiếu `Tổng đã nhập` khớp hóa đơn giấy.
     - *Danh sách thẻ món chạm 1 tay:* Thẻ cao `≥ 64px`; chạm 1 lần để bật/tắt nhận món, hiện ngay **Avatar Chips** (`1/4 · 80.000đ/người`), bộ `+/-` cho món `COUNTED_UNITS` kèm badge tiến độ (`2/3 lon` màu cảnh báo nếu chưa khớp đủ), nhãn nổi bật cho món `Unclaimed`.
   - **Sticky Bottom Bar:** Hiện tên mình + **Tạm tính cá nhân nhảy real-time** (`tabular-nums`); với Host hiện CTA chính **Tiếp tục tính phí & Khóa bill** (kèm badge số lượng món thiếu/chưa nhận nếu còn).

4. **`S4` — Bảng Phí, Voucher & Khóa Hóa Đơn (`Allocation & Pre-Lock Guard`)**
   - **Pre-Lock Guard Banner:** Nếu còn món `Unclaimed` hoặc `COUNTED_UNITS` chưa đủ `U_j == quantity_j`, hiển thị ngay danh sách cần xử lý kèm nút 1 chạm *Chia đều phần thiếu cho cả bàn* / *Chuyển sang chia chung* / *Quay lại `S3`*.
   - **Cấu hình điều chỉnh:** Phí ship/phục vụ (`Chia đều` vs `Theo tỷ trọng`) + mã Freeship; VAT (`0% / 8% / 10%` + toggle *VAT tính cả phí phục vụ* + nhập tay số POS); Voucher (`Không / Cố định / % có trần`); Toggle làm tròn (`1 VNĐ` luôn bật / `1.000 VNĐ` chỉ bật khi `G % 1000 === 0`); Card chọn VietQR / *Thu tiền mặt* (inline nếu chưa nhập ở `S1`).
   - **Bảng Preview 0đ sai số:** Xem trước tiền từng người + badge xanh `Khớp 100% hóa đơn · 0đ sai số` + CTA **Khóa hóa đơn & Tạo VietQR** (có kiểm `expected_revision` chống xung đột).

5. **`S5` — Chốt Tiền VietQR, Đối Soát & Audit Log (`Settlement & Explicit Close`)**
   - **Góc nhìn Thành viên:** Thẻ **VietQR EMVCo** rõ nét (hiển thị đúng `net_due_i`; nếu là khoản bù sau sửa bill có badge `Chuyển bù +Xđ`; nếu `REFUND_DUE` hiện thẻ `Host cần hoàn lại |X|đ`), Accordion *Giải trình từng đồng* (Món riêng + Món chung + Ship/VAT − Voucher ± Làm tròn), nút *Lưu ảnh QR* & *Copy STK/Số tiền/Nội dung*, CTA *"Tôi đã chuyển khoản"* và nút *"Báo sai sót"* (modal ghi chú).
   - **Góc nhìn Host:** Thanh tiến độ `3/5 người đã hoàn tất`, danh sách ưu tiên nhóm `Báo sai sót` & `Đã báo chuyển` lên đầu với nút 1 chạm **Xác nhận** (và nút *Hoàn tác* nếu bấm nhầm), xử lý `REFUND_DUE`, nút *Mở khóa sửa (ghi Audit Log)*, nút *Cấp link khôi phục cho thành viên*, Drawer **Xem lịch sử Audit Log** công khai, nút *Hủy phòng* (khi chưa có ai xác nhận chuyển), và nút tường minh **Đóng phòng (`CLOSED`)** nổi bật khi đạt 100%.
