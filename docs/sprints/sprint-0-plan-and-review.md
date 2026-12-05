# Sprint 0 Plan, Independent Audit & Review — DineSync (`v0.1.0-discovery`)

> **Sprint:** Sprint 0 — Product Discovery, Specifications & Backlog Setup  
> **Release Tag:** `v0.1.0-discovery` · **Ngày:** 2026-12-05  
> **Vai trò thực thi:** Product Owner & Business Analyst

---

## 1. Mục Tiêu Sprint 0 (Sprint Goal)
1. Khởi tạo repository công khai `phucdatphan/dinesync` và thiết lập lộ trình phát triển theo Agile/Scrum (Milestones, Labels, Backlog Issues).
2. Hoàn thiện bộ tài liệu gốc **Origin Story & Design Thinking**, **BRD/SRS**, **Product Backlog 12 User Stories (INVEST/Gherkin)** và **Phân tích Ngữ cảnh UX/UI ("Người dùng thường ở đâu?")**.
3. Thực hiện **kiểm chứng toán học tự động (0đ sai số)** và **rà soát phản biện đặc tả (comprehension & systems edge-case review)** để xử lý các lỗ hổng nghiệp vụ trước khi mở khóa **Sprint 1 (Diagrams + Design System + Interactive Prototype + Figma)**.

---

## 2. Kết Quả Bàn Giao (Delivered Artifacts)

| Hạng mục | Đường dẫn | Trạng thái |
|---|---|---|
| Origin Story & Design Thinking | `docs/01-origin-story-design-thinking.md` | ✅ Đã cập nhật sau Audit |
| Đặc tả BRD / SRS (`v1.1`) | `docs/02-brd-srs.md` | ✅ 22 FRs, 5 BRs, 3 ví dụ 0đ sai số |
| Product Backlog Agile/Scrum (`v1.1`) | `docs/03-product-backlog.md` | ✅ 5 Epics, 12 User Stories (INVEST/Gherkin) |
| Phân tích Ngữ cảnh UX/UI & Wireflow `S1`–`S5` | `docs/04-ux-context-and-personas.md` | ✅ 4 bối cảnh thực tế, 3 Personas, đủ sub-views |
| Repo Frontpage, License & Changelog | `README.md`, `CHANGELOG.md`, `LICENSE`, `.gitignore` | ✅ Sẵn sàng public |

---

## 3. Biên Bản Kiểm Định Độc Lập (Independent Audit & Resolution Ledger)

Trước khi đóng băng Sprint 0, bộ đặc tả đã được rà soát theo 2 góc nhìn độc lập (**BA Comprehension Review** — kiểm tra độ rõ ràng, thuật ngữ, truy vết chéo và **Systems & Edge-Case Review** — kiểm tra bảo mật, máy trạng thái, xử lý mở khóa bill và số học), kết hợp script Python kiểm chứng toán học chính xác (`fractions.Fraction`):

| Mã | Mức độ | Lỗ hổng phát hiện trong bản nháp v1.0 | Cách xử lý trong v1.1 |
|---|---|---|---|
| **AUD-01** | `Blocker` | **Mở khóa bill sau khi có người đã trả tiền** gây chuyển trùng qua VietQR hoặc xóa mất nghĩa vụ hoàn tiền khi giảm bill về `0đ`. | Bổ sung sổ cái `confirmed_paid_vnd_i`, tăng `bill_version` bất biến khi Lock, VietQR chỉ thu đúng phần chênh lệch `net_due_i`, bổ sung trạng thái `PENDING_DELTA` & `REFUND_DUE`, bắt giải quyết hết `CLAIMED_PAID` trước khi mở khóa. |
| **AUD-02** | `Blocker` | **Món đếm số lượng (`quantity > 1`)** như *"3 lon bia"* vượt qua Unclaimed Guard khi mới 1 người bấm `1 lon` (`U = 1 != 0`), âm thầm tính tiền cả 3 lon cho người đó. | Tách rõ `claim_mode` thành **`SHARED_POOL`** (`U_j >= 1`) và **`COUNTED_UNITS`** (mặc định khi `quantity > 1`, Pre-Lock Guard bắt buộc `U_j === quantity_j`). |
| **AUD-03** | `Blocker` | **Sai số dấu phẩy động IEEE-754 `float64`** có thể làm `floor(-1e-11) = -1đ` khi voucher 100% và phá vỡ mốc so sánh `1e-9` trên hóa đơn lớn; ngoài ra tie-break `member_id ASC` gây bất lợi vĩnh viễn cho Host. | Bắt buộc dùng **số học phân số chính xác `BigInt`** cho toàn bộ `BR-02`/`BR-03` và đổi tie-breaker sang **`SHA256(room_code + ":" + member_id) ASC`**. |
| **AUD-04** | `Blocker` | **Thiếu cơ chế định danh Nhóm (`group_id`)** trong MVP không đăng nhập cho Smart Cooldown & Món Tủ. | Bổ sung link nhóm nhẹ không đăng ký **`/g/{group_code}`** ở `FR-01`/`FR-05`/`FR-07`/`FR-09` (kèm fallback thiết bị cục bộ cho phòng lẻ). |
| **AUD-05** | `Blocker` | **Rủi ro chiếm phiên & mất phiên Zalo WebView** (1 chạm nhận tên trùng không xác thực; PIN 4 số dễ dò brute-force dẫn đến đổi STK VietQR). | Bỏ tự nhận tên trùng, cấp `member_secret` + Host cấp link khôi phục 1 lần; nâng cấp Host Recovery lên **Recovery Link / PIN 6 số khóa cứng sau 5 lần sai**; cảnh báo đỏ toàn phòng nếu STK đổi sau lần khóa đầu; ẩn PII STK sau 7 ngày đóng phòng. |
| **AUD-06** | `High` | **Mâu thuẫn trọng số `FR-06` (`+1/-2`) vs `BR-01` (`+20/-25`)** & đồng hồ 60s chạy ngay lúc Host chưa kịp dán link vào Zalo. | Đồng nhất 1 bảng điểm duy nhất (`+20 / 0 / -25 / -35 soft veto`), thêm `PICKING_LOBBY` (đếm ngược chỉ chạy khi người thứ 2 vào hoặc Host bấm Bắt đầu), chốt quán nguyên tử phía server + seed `SHA256` xác định. |
| **AUD-07** | `High` | **Không đồng nhất Enum trạng thái** (`SETTLED`, `LOCKED` vs `SETTLING`, `HOST_PAID`, tự đóng phòng vs nút Đóng phòng). | Thống nhất 1 Enum phòng duy nhất (`DRAFT → PICKING_LOBBY → PICKING → ORDERING/CLAIMING → SETTLING → CLOSED/CANCELLED`), ghi Cooldown ngay lần khóa đầu, đóng phòng bằng nút tường minh + cho Host hoàn tác nếu bấm nhầm xác nhận. |
| **AUD-08** | `Medium` | **Khớp biên lai thực tế Việt Nam & giới hạn VietQR NAPAS 247** (mã Freeship, VAT trên phí phục vụ, cắt ngắn nội dung chuyển khoản gây trùng tên). | Hỗ trợ `shipping_discount`, `vat_includes_fee`, nhập tay số POS; rút gọn memo VietQR thành `DS <ROOM6> <SHORT_NAME>` (15 ký tự tên + chống trùng hậu tố) và ghi rõ đầy đủ TLV EMVCo + cảnh báo `< 2.000đ`. |
| **AUD-09** | `Medium` | **Thiếu sub-views trên Wireflow `S1`–`S5`** (nhập bill Mode B, đổi quán hạng 2, báo sai sót, Audit Log drawer, icon SVG vs emoji). | Bổ sung đầy đủ vào `docs/04-ux-context-and-personas.md` v1.1 để Sprint 1 Prototype không bị thiếu màn hình. |

---

## 4. Bằng Chứng Kiểm Chứng (Verification Evidence)
- **Exact Rational Math Verification:** Đã chạy script kiểm chứng bằng `fractions.Fraction` trên cả 3 ví dụ trong `BR-03` + kịch bản biên (voucher 100%, `COUNTED_UNITS`, `net_due` / `REFUND_DUE`):
  - Ví dụ 1 (`U = 1 VNĐ`): Tuấn `78.667đ` + Minh `58.667đ` + Lan `42.666đ` = **`180.000đ`** (`0đ` lệch).
  - Ví dụ 2 (`U = 1 VNĐ`): Minh `174.960đ` + Hoa `155.520đ` + Tuấn `150.660đ` + Lan `106.920đ` = **`588.060đ`** (`0đ` lệch).
  - Ví dụ 3 (`U = 1.000 VNĐ`): Bình `47.000đ` + An `66.000đ` + Chi `37.000đ` = **`150.000đ`** (`0đ` lệch).

---

## 5. Definition of Done (DoD) — Sprint 0
- [x] Repo khởi tạo sạch với README, LICENSE, CHANGELOG và cấu trúc thư mục tài liệu rõ ràng.
- [x] Toàn bộ 4 tài liệu Discovery/BA/Backlog/UX hoàn chỉnh, truy vết chéo `BO ↔ FR ↔ BR ↔ US ↔ Screen`.
- [x] Kiểm chứng số học chính xác 0đ sai số trên toàn bộ ví dụ.
- [x] Kiểm định độc lập (BA Comprehension & Systems Edge-Case Review) hoàn tất và toàn bộ 9 nhóm lỗi High/Medium đã được giải quyết.
- [x] Public repository `phucdatphan/dinesync`, tạo đủ 4 GitHub Milestones, Backlog Issues và phát hành Release `v0.1.0-discovery`.

---

## 6. Sprint 0 Retrospective & Bàn Giao Sang Sprint 1
- **Điểm làm tốt (What went well):** Chạy audit độc lập ngay từ Sprint 0 đã chặn được 5 lỗi kiến trúc nghiêm trọng (đặc biệt là `COUNTED_UNITS`, `BigInt` rational và `REFUND_DUE` khi mở khóa bill) trước khi tốn công vẽ sơ đồ hay dựng UI.
- **Điểm cần chú ý ở Sprint 1 (Action items):**
  1. Trước khi dựng `prototype/index.html`, vẽ đủ **5 sơ đồ kiến trúc & nghiệp vụ (HTML/SVG/PNG)** phản ánh đúng Enum và quy tắc `v1.1` (đặc biệt có `PICKING_LOBBY`, `COUNTED_UNITS` và nhánh `REFUND_DUE`).
  2. Xây dựng Design System (`MASTER.md` & CSS tokens) để khóa bộ màu/font/spacing thống nhất giữa sơ đồ, Interactive Prototype và khung Figma.
  3. Prototype Sprint 1 bắt buộc có **Role Switcher** (`Host Minh ↔ Lan ↔ Tuấn`) để kiểm thử bằng mắt toàn bộ 5 màn hình trên viewport Mobile `390×844` trước khi sang Sprint 2 coding.
