# DineSync Design System (`MASTER.md`)

> **Phong cách:** Crisp FinTech Flat  
> **Typography:** `Be Vietnam Pro` (UI) + `JetBrains Mono` (Số tiền & Mã phòng)  
> **Nguồn chân lý token:** [`tokens.css`](tokens.css) · **Trang xem trước tương tác:** [`preview.html`](preview.html)

---

## 1. Định Hướng Thiết Kế & Gắn Kết Ngữ Cảnh (`C1`–`C4`)

DineSync là công cụ tác nghiệp tốc độ cao (`Operate Mode`), ưu tiên quét thông tin nhanh và giảm thao tác gõ tay trong 4 môi trường vật lý thực tế:

| Bối cảnh (`04-ux-context`) | Yêu cầu vật lý | Quyết định thị giác của *Crisp FinTech Flat* |
|---|---|---|
| **C1 — Bàn làm việc / Zalo WebView** *(15–30s chú ý)* | Vào thẳng không đăng nhập, bấm Veto trong 2–3 chạm. | Nền sáng `#F8FAFC` tách thẻ `#FFFFFF` bằng viền mảnh `#E2E8F0` (không đổ bóng nặng, không gradient), chip nút cao tối thiểu `44px`. |
| **C2 — Host chuyển app đặt giao hàng** | Đối chiếu số lượng món, copy phiếu, nhập ship/VAT/voucher. | Nhấn mạnh số lượng và tổng tiền bằng `JetBrains Mono`, tách bạch ô điều chỉnh phí/giảm giá với nhãn tương phản cao. |
| **C3 — Bàn ăn lẩu/nướng ánh sáng yếu** | Cầm điện thoại 1 tay, quán ồn, khó nhìn chữ nhạt. | Toàn bộ chữ và nút chính vượt ngưỡng tương phản **WCAG 2.1 AA (`≥ 4.5:1`)**; CTA chính cố định ở vùng ngón cái dưới đáy (`72px`). |
| **C4 — Đứng dậy tính tiền / Bãi xe** | Quét VietQR trên app ngân hàng trong 10 giây dưới mạng 4G. | Giữ khung VietQR nền trắng `#FFFFFF` (`16px` Quiet Zone) bất biến ngay cả khi xung quanh tối; tải nhanh vì dùng Flat CSS & SVG. |

---

## 2. Hệ Thống Màu & Tương Phản Đã Kiểm Chứng (WCAG 2.1 AA)

| Token (`tokens.css`) | Hex | Vai trò sử dụng | Tỷ lệ tương phản (đo trực tiếp) |
|---|---|---|---|
| `--ds-bg-canvas` | `#F8FAFC` | Nền trang chính | — |
| `--ds-bg-surface` | `#FFFFFF` | Thẻ món, bảng chia tiền, drawer, bottom sheet | — |
| `--ds-bg-subtle` | `#F1F5F9` | Nền phụ, pill chưa chọn, header bảng | — |
| `--ds-border-hairline` | `#E2E8F0` | Đường phân cách thẻ và dòng bảng | — |
| `--ds-border-interactive` | `#64748B` | Viền ô nhập liệu, checkbox, radio | `4.76:1` trên `#FFFFFF` (đạt `≥ 3.0:1`) |
| `--ds-ink-primary` | `#0F172A` | Tiêu đề, tên món, số tiền chính | `17.06:1` trên canvas · `17.85:1` trên trắng |
| `--ds-ink-secondary` | `#334155` | Văn bản phụ, nhãn bảng | `9.90:1` trên canvas |
| `--ds-ink-muted` | `#475569` | Ghi chú món, timestamp, hướng dẫn | `7.24:1` trên canvas · `7.58:1` trên trắng |
| `--ds-primary` | `#047857` | CTA chính (*Tạo phòng*, *Khóa hóa đơn*), viền focus | `5.48:1` với chữ `#FFFFFF` |
| `--ds-primary-hover` | `#065F46` | Trạng thái hover/active nút chính | `7.68:1` với chữ `#FFFFFF` |
| `--ds-primary-tint` / `--ds-primary-ink` | `#ECFDF5` / `#065F46` | Nền thẻ đang chọn (*Món tôi đã chạm*) | `7.29:1` |
| `--ds-danger-cta` | `#DC2626` | Nút hủy phòng, xóa món | `4.83:1` với chữ `#FFFFFF` |

---

## 3. Bản Đồ Màu Ngữ Nghĩa Cho 6 Trạng Thái Đối Soát & Nghiệp Vụ

Trong sản phẩm tài chính cá nhân, **màu sắc phải truyền đạt hướng dòng tiền** để Host không bấm nhầm xác nhận:

| Trạng thái / Nhãn | Ý nghĩa dòng tiền | Nền (`--ds-status-*-bg`) | Chữ (`--ds-status-*-ink`) | Viền (`--ds-status-*-border`) | Tương phản |
|---|---|---|---|---|---|
| `PENDING` | Thành viên chưa chuyển khoản | `#F1F5F9` | `#334155` | `#CBD5E1` | `9.45:1` |
| `PENDING_DELTA` | Cần chuyển bù `+Xđ` sau khi mở khóa sửa bill | `#E0F2FE` | `#075985` | `#7DD3FC` | `6.59:1` |
| `CLAIMED_PAID` / `Cooldown` / `Unclaimed` | Đã báo chuyển (chờ Host duyệt) hoặc cảnh báo món thiếu | `#FEF3C7` | `#92400E` | `#F59E0B` | `6.37:1` |
| `DISPUTED` / `Veto` | Báo sai sót hóa đơn hoặc thẻ loại trừ/cảnh báo đổi STK | `#FEE2E2` | `#991B1B` | `#FCA5A5` | `6.80:1` |
| `REFUND_DUE` | **Host nợ thành viên** (cần hoàn lại tiền thừa sau sửa bill) | `#E0E7FF` | `#3730A3` | `#818CF8` | `8.06:1` |
| `CONFIRMED` / `Khớp 0đ` | Đã xác nhận đủ tiền hoặc khớp tổng 0đ sai số | `#DCFCE7` | `#166534` | `#86EFAC` | `6.49:1` |

*(Ghi chú: Luôn đi kèm nhãn chữ và icon SVG phân biệt — không bao giờ dùng màu sắc làm tín hiệu duy nhất cho người mù màu.)*

---

## 4. Typography (`Be Vietnam Pro` + `JetBrains Mono`)

- **Google Fonts Import:**
  ```css
  @import url('https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@400;500;600;700&family=JetBrains+Mono:wght@500;600;700&display=swap');
  ```
- **Thang kích thước & Vai trò:**

| Cấp chữ | Font Family | Cỡ chữ | Trọng lượng | Line-height | Dùng cho |
|---|---|---|---|---|---|
| **Display / Money Hero** | `JetBrains Mono` | `28px` (`1.75rem`) | `700` | `1.25` | Tổng tiền phải trả trên thẻ VietQR (`42.666đ`) |
| **H1 (Screen Title)** | `Be Vietnam Pro` | `22px` (`1.375rem`) | `700` | `1.25` | Tên quán đã chốt, tiêu đề màn hình `S1–S5` |
| **H2 (Section Header)** | `Be Vietnam Pro` | `18px` (`1.125rem`) | `600` | `1.3` | Tiêu đề nhóm món, bảng đối soát |
| **Body** | `Be Vietnam Pro` | `16px` (`1rem`) | `400–500` | `1.5` | Tên món ăn, hướng dẫn người dùng |
| **Label / Control** | `Be Vietnam Pro` | `14px` (`0.875rem`) | `500–600` | `1.4` | Nút bấm, thẻ Veto, ghi chú món |
| **Caption / Meta** | `Be Vietnam Pro` | `12px` (`0.75rem`) | `500` | `1.4` | Badge trạng thái, nhãn Cooldown, timestamp |
| **Money Row / Code** | `JetBrains Mono` | `14px–16px` | `500–600` | `1.4` | Cột tiền từng người, mã phòng `K7P2M9`, nội dung CK |

- **Quy tắc số tiền (`tabular-nums`):** Mọi phần tử hiển thị VNĐ bắt buộc áp dụng class `.ds-money` (`font-variant-numeric: tabular-nums`) và căn phải trong bảng để các chữ số thẳng cột dọc.

---

## 5. Bố Cục Mobile-First, Khoảng Cách & Vùng Chạm

- **Khung hiển thị chính:** Thiết kế cho viewport di động **`390×844px`** (trên desktop căn giữa gọn trong `max-width: 430px` như khung thiết bị thực tế, không cuộn ngang).
- **Sticky Thumb-Zone Bottom Bar (`72px`):** Màn hình `S3` và `S4` giữ cố định thanh đáy hiển thị tạm tính cá nhân (bên trái) và CTA chính (bên phải) trong tầm ngón cái.
- **Kích thước vùng chạm (`Touch Target`):** Toàn bộ nút bấm, chip Veto, nút `+/-` số lượng và dòng món Self-Claim có chiều cao tối thiểu **`44px`** (`--ds-touch-min`), khoảng cách giữa các nút/chip tối thiểu **`8px`** (`--ds-chip-gap`).

---

## 6. Quy Tắc Component & Các Điều Cần Tránh

1. **Icon SVG đồng nhất — Không dùng Emoji làm icon giao diện:**  
   Dùng icon SVG nét mảnh đồng nhất (`20px–24px`, `stroke-width: 1.75px`). Không dùng emoji (`🔥`, `✅`, `💸`) thay cho icon nút bấm hay badge trạng thái.
2. **Bất biến vùng đệm trắng VietQR (Quiet Zone):**  
   Khung mã VietQR (`.ds-qr-frame`) luôn sử dụng nền trắng `#FFFFFF`, padding tối thiểu `16px` và module tối `#0F172A` bất kể môi trường nền xung quanh sáng hay tối, để đảm bảo camera ứng dụng ngân hàng đọc chính xác theo quy cách mã QR.
3. **Không hardcode mã màu Hex trong component:**  
   Mọi thành phần giao diện ở Prototype và ứng dụng Next.js chỉ gọi biến `--ds-*` từ `tokens.css`.
4. **Hỗ trợ điều hướng bàn phím & Giảm chuyển động:**  
   Mọi phần tử tương tác giữ `:focus-visible` (`2px solid #047857`, offset `2px`), không dùng hiệu ứng phóng/lật nặng, và tôn trọng `prefers-reduced-motion: reduce`.

---

## 7. Ánh Xạ Sang Tailwind CSS (Cho Giai Đoạn Code Sprint 2)

```ts
// tailwind.config (Sprint 2 reference — 1:1 mapping from tokens.css)
colors: {
  canvas: "var(--ds-bg-canvas)",
  surface: "var(--ds-bg-surface)",
  subtle: "var(--ds-bg-subtle)",
  ink: {
    DEFAULT: "var(--ds-ink-primary)",
    secondary: "var(--ds-ink-secondary)",
    muted: "var(--ds-ink-muted)",
  },
  primary: {
    DEFAULT: "var(--ds-primary)",
    hover: "var(--ds-primary-hover)",
    tint: "var(--ds-primary-tint)",
    ink: "var(--ds-primary-ink)",
  },
}
```
