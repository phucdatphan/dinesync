# 01. Origin Story & Phân Tích Design Thinking — DineSync

> **Tài liệu:** Product Discovery & Problem Framing (Sprint 0)  
> **Vai trò:** Product Owner & Business Analyst  
> **Phiên bản:** `1.0` · **Ngày:** 2026-12-05

---

## 1. Câu chuyện khởi nguồn (Origin Story) — "45 phút tốn sức cho một bữa ăn 45.000đ"

Bất kỳ ai từng đi làm văn phòng hoặc học đại học tại TP.HCM đều quen thuộc với 3 khung cảnh lặp đi lặp lại mỗi tuần:

### Cảnh 1 — 11:15 trưa thứ Ba tại văn phòng ("Bẫy sao cũng được")
Minh mở nhóm chat 7 đồng nghiệp nhắn: *"Trưa nay ăn gì mọi người?"*.  
10 phút đầu trôi qua trong im lặng, kèm đúng 3 câu trả lời quen thuộc: *"Sao cũng được"*. Minh thử gợi ý bún bò thì 2 người lắc đầu *"Hôm qua mới ăn đồ nước rồi"*, 1 người bảo *"Quán đó giao lâu lắm"*. Đến 11:35 cả nhóm mới miễn cưỡng chốt quán cơm tấm. Minh mở app giao hàng, bắt đầu nhắn hỏi từng người ăn món gì, có lấy hành không, thêm trứng ốp la hay chả — đến 11:50 vẫn phải chờ 1 bạn đang họp chưa kịp rep. Khi bấm đặt thì mã giảm giá khung giờ trưa vừa hết hạn, đồ ăn giao đến lúc 12:30 đã nguội.

### Cảnh 2 — 19:30 tối thứ Sáu tại quán lẩu (Hóa đơn chung và giới hạn của App giao hàng)
6 người bạn cũ tụ tập ăn lẩu tại quán. Cả bàn gọi 2 nồi lẩu lớn (6 người ăn chung), thêm 1 đĩa bò Mỹ (chỉ 4 người ăn), 3 lon bia (chỉ 2 người uống, trong đó 1 người uống 2 lon), và 2 ly trà đào. Tổng hóa đơn có 8% VAT và giảm 10% thẻ thành viên là `1.148.000đ`. Quán ồn ào và bạn bè đang đứng dậy lấy xe nên Minh quẹt ví điện tử trả trước nguyên hóa đơn cho nhanh.

### Cảnh 3 — 22:00 tối cùng ngày ("Thuế Host" & Ma sát xã hội)
Về tới nhà, Minh chụp tờ hóa đơn mờ, mở máy tính bấm chia tay từng món, rồi ngồi tính tỷ trọng giảm giá và VAT. Chia xong cộng lại bị lệch `7.000đ` do làm tròn; gửi bảng tính và số tài khoản vào group chat thì 3 ngày sau vẫn còn 2 người quên chuyển khoản. Minh muốn nhắn nhắc nhưng **ngại mở miệng đòi vài chục nghìn đồng** vì sợ mang tiếng tính toán — cuối cùng đành bỏ qua hoặc tự gánh phần lệch.

---

## 2. Phân tích Gốc rễ theo Design Thinking (Empathize → Define)

### 2.1. Phân tích 5 Whys & Root Causes

| Nỗi đau bề mặt | Chuỗi nguyên nhân gốc rễ (Root Cause) | Tác động thực tế |
|---|---|---|
| **Hỏi "ăn gì" không ai trả lời** | **Blank-slate paralysis:** Con người mệt mỏi khi phải tự nghĩ và đề xuất từ trang trắng (và sợ bị chê nếu chọn dở), nhưng lại **cực kỳ nhanh khi "loại trừ" (Veto)** thứ mình không muốn. | Mất 15–30 phút mỗi trưa để chốt quán, đặt trễ giờ ăn. |
| **Lặp lại câu hỏi & gợi ý trùng quán cũ** | **Thiếu trí nhớ nhóm (Group Memory):** Nhóm ăn chung thường chỉ xoay quanh 8–15 quán ruột quanh văn phòng/trường nhưng không có hệ thống nhớ lịch sử vừa ăn 2–3 ngày gần đây và "món tủ" của từng người. | Vòng lặp tranh cãi lặp lại y hệt mỗi tuần. |
| **Grab Nhóm không giải quyết được thực tế đa kênh** | **Platform Lock-in & Host Tax:** App giao hàng trói người dùng vào 1 nền tảng (bắt mọi người cài app, có tài khoản), bỏ trống hoàn toàn cảnh ăn tại quán hoặc đặt app khác rẻ hơn; các app chia tiền rời thì bắt 1 người Host gõ tay toàn bộ hóa đơn. | Người dùng quay lại Excel/nhắn tay trên Zalo, gánh nặng dồn hết lên 1 Host. |
| **Chia sai tỷ trọng & ngại đòi tiền lẻ** | **Math & Social Friction:** VAT/phí ship/voucher có trần tối đa rất dễ chia sai gây lệch tổng; chuyển khoản lẻ phải gõ tay STK + số tiền lẻ (`58.667đ`) + nội dung; đòi tiền tạo áp lực tâm lý giữa bạn bè/đồng nghiệp. | Host mất tiền oan, ngại đứng ra tổ chức các bữa sau. |

### 2.2. Problem Statement (Point of View — POV)
> **Nhóm đồng nghiệp văn phòng và nhóm bạn trẻ đi ăn chung hằng tuần** cần một công cụ duy nhất giúp **chốt quán không tranh cãi trong 60 giây**, **gom đơn hoặc tách hóa đơn minh bạch không phụ thuộc nền tảng**, và **tất toán không ngại ngùng** — bởi vì các ứng dụng hiện nay hoặc bị khóa chặt trong một nền tảng giao hàng, hoặc dồn toàn bộ gánh nặng nhập liệu, tính toán và đòi tiền lên một người đứng ra (Host).

### 2.3. 4 Câu hỏi "How Might We..." (HMW)
1. **HMW-1 (Chọn quán):** Làm thế nào để cả nhóm chốt được quán ăn trong **≤ 60 giây** mà không bắt ai tự nghĩ quán từ đầu và không ai phải chịu trách nhiệm "chọn đại giúp"?
2. **HMW-2 (Tương tác nhận món):** Làm thế nào để đảo ngược gánh nặng nhập liệu từ **1 người Host** sang **N người tự chạm nhận món** trên cùng một link web mà không cần tải app hay đăng nhập?
3. **HMW-3 (Minh bạch kế toán):** Làm thế nào để chia món chung/riêng, phí ship, VAT và voucher có trần chính xác **0đ sai số** và giải trình rõ ràng từng đồng cho mỗi người?
4. **HMW-4 (Xóa ma sát xã hội):** Làm thế nào để biến việc trả tiền lẻ thành thao tác **10 giây qua VietQR động** để Host không bao giờ phải gõ tin nhắn nhắc nợ?

---

## 3. So sánh Khác biệt Thực chiến (Competitive Gap Analysis)

| Tiêu chí thực tế | GrabFood Nhóm | Bình chọn Zalo / Slack | Splitwise / Tricount | **DineSync** |
|---|---|---|---|---|
| **Giải quyết "Trưa nay ăn gì?"** | ❌ Không có | ⚠️ Phải tự gõ quán, hay kẹt hòa phiếu | ❌ Không có | ✅ **Veto-First 60s + Cooldown quán vừa ăn + Vòng quay công bằng** |
| **Dùng khi ăn tại quán (lẩu/nướng)** | ❌ Không hỗ trợ | ❌ Không hỗ trợ | ⚠️ 1 người gõ tay lâu | ✅ **Mặt bàn Self-Claim chạm món chung/riêng** |
| **Đặt ShopeeFood / Be / Gọi quán quen** | ❌ Khóa cứng trong Grab | ⚠️ Phải tự tổng hợp tin nhắn | ❌ Không gom đơn | ✅ **Platform-Agnostic + Phiếu gom món giống nhau 1 chạm** |
| **Khách tham gia không cần cài app / đăng nhập** | ❌ Bắt buộc app & tài khoản Grab | ⚠️ Phải chung group chat | ❌ Bắt đăng ký tài khoản | ✅ **1 link/QR web — nhập tên là vào ngay** |
| **Chia VAT, Ship & Voucher có trần (0đ lệch)** | ⚠️ Chỉ áp dụng trong đơn Grab | ❌ Không có | ⚠️ Khó cấu hình voucher có trần | ✅ **Allocation Engine + Largest Remainder (0đ sai số)** |
| **Thanh toán & đối soát tại Việt Nam** | ⚠️ Chỉ thanh toán nội bộ Grab | ❌ Gõ tay STK + số tiền lẻ | ❌ Không sinh VietQR | ✅ **VietQR EMVCo động + State Machine đối soát + Sổ cơm trưa** |

---

## 4. Phác thảo Tính năng & Lý do Hình thành (*Vì sao lại nghĩ ra như vậy?*)

Mỗi tính năng trong **DineSync** đều phải trả lời được câu hỏi: *"Nỗi đau thực tế nào sinh ra nó và hành vi tâm lý nào làm nó chạy được ngoài đời thật?"*

### F1. Phòng Ăn 1 Link Không Cần Đăng Nhập (*Zero-Friction Meal Room*)
- **Vì sao nghĩ ra:** Trong 1 nhóm 6 người đi ăn, chỉ cần 1 người không muốn tải app hoặc quên mật khẩu là toàn bộ luồng gãy và mọi người quay về Zalo.
- **Cách hoạt động:** Host tạo phòng trong 5 giây → nhận mã phòng ngắn (6 ký tự), Link và QR. Khách quét QR hoặc bấm link, nhập tên ngắn (hệ thống tự cấp `member_secret` cookie bảo vệ phiên) và vào thẳng đúng giai đoạn hiện tại của phòng. Nhóm ăn chung thường xuyên có thể lưu 1 link nhóm không đăng nhập (`/g/{group_code}`) để chia sẻ chung Danh bạ Quán Quen, Cooldown và Món Tủ; Host giữ quyền quản trị bằng `host_token` kèm mã khôi phục 6 số / Recovery Link dự phòng khi đổi trình duyệt (VD: chuyển từ Zalo WebView sang Safari/Chrome).

### F2. Chọn Quán 60 Giây — *Veto-First + Smart Cooldown + Fair Tie-Breaker*
- **Vì sao nghĩ ra:** Con người rất ngại nói *"Tôi muốn ăn quán A"* (sợ người khác không thích), nhưng bấm *"Hôm nay tôi không ăn đồ nước"* hoặc *"Ngân sách ≤ 50k"* chỉ mất 3 giây. Đồng thời nhóm văn phòng hay quên quán mình mới ăn hôm qua, và khi 2 quán hòa phiếu thì không ai muốn làm người "ép" cả nhóm.
- **Cách hoạt động:**
  - **Team Food Deck (Danh bạ Quán Quen):** Có sẵn danh sách mẫu theo bối cảnh (*Cơm trưa văn phòng*, *Trà sữa chiều*, *Lẩu/Nướng tối*) + cho phép nhóm lưu quán ruột.
  - **Smart Cooldown (Trí nhớ 3 ngày):** Quán vừa được nhóm chốt trong 3 ngày gần nhất (tính theo ngày lịch giờ Việt Nam `UTC+7`) bị gắn nhãn *"Vừa ăn hôm nay / hôm qua / X ngày trước"* và tự trừ điểm ưu tiên theo bậc thang thời gian.
  - **Veto 5 giây + Quick Vote:** Khi người thứ 2 vào phòng (hoặc Host bấm *Bắt đầu đếm ngược*), đồng hồ 60s mới chạy để tránh trôi hết giờ lúc đang gửi link Zalo. Mỗi người chọn tối đa 2 thẻ loại trừ (`Không đồ nước`, `Không đồ cay`, `Ngân sách ≤ 50k`, `≤ 100k`...) và bấm Thích / Bỏ qua / Loại quán nhanh. Thuật toán dùng **trọng số phạt mềm (Soft-Weighted Veto)** nên không bao giờ loại sạch quán gây ngõ cụt.
  - **Auto-Lock & Fair Tie-Breaker:** Hết đồng hồ đếm ngược (hoặc Host chốt sớm), quán điểm cao nhất thắng; nếu hòa điểm thì server chạy **Vòng quay công bằng minh bạch** (seed công khai từ mã phòng & thời điểm chốt) để máy đứng ra chọn thay.

### F3. Hai Chế Độ Bữa Ăn Thực Tế (*Dual-Mode: Order Pooling & Self-Claim Table*)
- **Vì sao nghĩ ra:** Hoạt động ăn nhóm hằng ngày chia làm đúng 2 tình huống vật lý: **(A) Đặt giao hàng** (chọn món *trước* khi có hóa đơn tổng) và **(B) Ăn tại quán** (có hóa đơn tổng *trước*, rồi tách món chung/riêng).
- **Cách hoạt động:**
  - **Mode A — Gom Đơn (Order Pooling):** Mỗi thành viên thêm món + giá dự kiến + ghi chú (*"ít đường 30%, không hành"*) hoặc bấm 1 chạm **"Món tủ"** (nhớ món gần nhất từng đặt ở quán đó). Host mở tab **Phiếu Gom Đơn**: hệ thống tự gộp món giống nhau (VD: `3x Cơm sườn bì chả — không hành`) kèm nút **Copy 1 chạm** để Host đặt trên ShopeeFood/Grab/Be hoặc gọi quán trực tiếp.
  - **Mode B — Mặt Bàn Tự Chạm (Interactive Self-Claim):** Host nhập nhanh các dòng món từ hóa đơn quán (tên món, đơn giá, số lượng). Cả nhóm mở link và **tự chạm vào món mình ăn**:
    - 1 người chạm → chịu 100%.
    - *k* người chạm (VD: nồi lẩu 4 người) → tự chia đều `1/k`.
    - Hỗ trợ phân biệt rõ **Món chia chung (`SHARED_POOL`)** và **Món đếm số lượng (`COUNTED_UNITS`)** (VD: 3 lon bia — Minh uống 2 lon, Tuấn uống 1 lon → hệ thống kiểm đúng `2 + 1 = 3` lon, chặn lỗi tính thừa cả 3 lon cho 1 người khi người kia quên chạm!).
    - **Unclaimed & Counted Guard:** Chặn khóa hóa đơn nếu còn món chưa ai nhận hoặc món đếm số lượng chưa khớp đủ tổng số lượng, kèm nút 1 chạm *"Chia đều phần còn lại cho cả bàn"*.

### F4. Bộ Máy Phân Bổ Tỷ Trọng & Làm Tròn 0 Sai Số (*Proportional Allocation & Largest Remainder*)
- **Vì sao nghĩ ra:** Nguyên nhân số 1 khiến người dùng mất niềm tin vào app chia tiền là: *(1) Voucher có trần bị chia đều thiếu công bằng*, và *(2) Cộng tổng từng người lại lệch vài nghìn đồng so với số tiền Host thực trả*.
- **Cách hoạt động:**
  - Hỗ trợ đầy đủ **Phí ship / Phí phục vụ** (chọn chia đều đầu người hoặc chia theo tỷ trọng món), **VAT** (mặc định tính trên giá sau giảm giá theo hóa đơn VN), và **Voucher giảm giá** (giảm cố định hoặc giảm `%` có trần tối đa `max_cap`).
  - Áp dụng số học phân số chính xác (`BigInt` rational) kết hợp thuật toán **Largest Remainder Method** (mặc định làm tròn đến `1 VNĐ` với 0đ sai số; hỗ trợ `1.000 VNĐ` khi tổng hóa đơn chia hết cho `1.000đ`) với quy tắc phá hòa công bằng (không thiên vị bất lợi cho Host), hiển thị công khai dòng `Điều chỉnh làm tròn` trên phiếu từng người.

### F5. Chốt Tiền Không Ngại (*Dynamic VietQR + Settlement State Machine + Audit Log*)
- **Vì sao nghĩ ra:** Chấm dứt nỗi ngại nhắn tin đòi tiền và sai sót khi nhập tay số tài khoản/số tiền lẻ lúc cả nhóm đang đứng dậy lấy xe.
- **Cách hoạt động:**
  - Host bấm **Khóa hóa đơn** (chuyển sang `SETTLING`) → đóng băng snapshot `bill_version` và ghi nhận `Cooldown` quán; mọi thao tác mở khóa để sửa lại đều bắt buộc nhập lý do, ghi vào **Audit Log** công khai, và khi khóa lại chỉ tạo VietQR cho **phần tiền chênh lệch (`net_due`)** hoặc đánh dấu **Host cần hoàn tiền (`REFUND_DUE`)** — tránh rủi ro người đã trả phải chuyển khoản 2 lần.
  - Mỗi thành viên nhận **Phiếu giải trình từng đồng** + mã **VietQR động (EMVCo)** điền sẵn ngân hàng, Số tài khoản (STK) Host, đúng số tiền cần trả và nội dung `DS <ROOM6> <TEN>`.
  - Thành viên quét xong bấm *"Tôi đã chuyển"* (`PENDING → CLAIMED_PAID`), Host đối chiếu biến động số dư bấm 1 chạm xác nhận (`CONFIRMED`, có hỗ trợ hoàn tác nếu bấm nhầm). Khi đủ 100%, Host bấm **Đóng phòng (`CLOSED`)**.

### F6. *(Sprint 3 — Mở rộng)* Sổ Cơm Trưa & Tối Giản Nợ (*Rolling Group Tab & Min-Cash-Flow*)
- **Vì sao nghĩ ra:** Nhóm đồng nghiệp ăn trưa chung 4–5 buổi/tuần không muốn ngày nào cũng thực hiện 6 giao dịch chuyển khoản `42.500đ` gây rác sao kê ngân hàng.
- **Cách hoạt động:** Cho phép gắn các Meal Room vào một **Group Tab**. Hệ thống cộng dồn số dư ròng từng người, gợi ý *"Hôm nay người đang âm nhiều nhất nên ứng trả để tự cân bằng"*, và cuối tuần chạy thuật toán **Min-Cash-Flow** tối giản số giao dịch chuyển khoản xuống tối thiểu (≤ `N - 1` lệnh VietQR).

---

## 5. Chỉ số Thành công (North Star & KPIs) & Phạm vi Loại trừ (Out-of-Scope)

### 5.1. North Star Metric & Product KPIs
- **North Star Metric:** *Tỷ lệ Meal Room hoàn tất trọn vòng (`PICKING → CLOSED`) trong dưới 15 phút kể từ lúc mở bill mà không cần chỉnh sửa thủ công ngoài app.*
- **Supporting KPIs:**
  - `Time-to-Decision` (thời gian chốt quán): **≤ 60 giây**.
  - `Time-to-Claim` (thời gian 1 thành viên tự chạm xong món): **≤ 20 giây**.
  - `Accounting Drift` (sai lệch giữa tổng từng người và hóa đơn thực): **0 VNĐ**.
  - `Manual Chasing Rate` (số tin nhắn nhắc nợ Host phải tự gõ): **0 tin nhắn** nhờ link trạng thái đối soát công khai.

### 5.2. Out-of-Scope & Anti-Goals (Kỷ luật cắt phạm vi MVP)
- **Không làm Ví giữ tiền / Thanh toán trung gian (Escrow / Payment Gateway riêng):** Tránh rào cản pháp lý giấy phép trung gian thanh toán tại Việt Nam; dùng trực tiếp giao thức **VietQR** liên thông 50+ ngân hàng & ví điện tử (MoMo, ZaloPay, VietQR).
- **Không làm AI OCR quét ảnh hóa đơn ở MVP (Sprint 1–2):** OCR ảnh hóa đơn nhiệt mờ trong quán ăn tối thường đọc nhầm số `0/8` hoặc dấu tiếng Việt, khiến Host mất nhiều thời gian sửa hơn nhập nhanh. Đưa vào *Future Backlog (v2.0)* sau khi luồng cốt lõi hoàn hảo.
- **Không xây mạng xã hội review quán ăn:** DineSync là công cụ tác nghiệp tốc độ cao (chế độ *Operate* — ưu tiên hoàn thành tác vụ nhanh, rõ ràng, ít trang trí thừa) cho nhóm đã quen nhau, không cạnh tranh với Foody/Google Maps.
