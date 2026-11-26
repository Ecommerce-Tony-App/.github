<div align="center">

# 🛍️ E-Commerce Platform Ecosystem

**Nền tảng thương mại điện tử đa nhà bán hàng (Multi-Vendor Marketplace) kết hợp Social Commerce (Reels & Livestream)**

[![NestJS](https://img.shields.io/badge/NestJS-11-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)](https://nestjs.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![Redis](https://img.shields.io/badge/Redis-Cache_%26_Queue-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
[![LiveKit](https://img.shields.io/badge/LiveKit-WebRTC_Live-5A67D8?style=for-the-badge)](https://livekit.io/)
[![Stripe](https://img.shields.io/badge/Stripe-Payments-635BFF?style=for-the-badge&logo=stripe&logoColor=white)](https://stripe.com/)

</div>

---

## 🌐 Tổng quan hệ thống

Hệ thống **E-Commerce App** được xây dựng theo kiến trúc **Multi-Vendor Marketplace** hiện đại, kết hợp trải nghiệm mua sắm truyền thống với **Social Commerce** (Video Reels & Livestream bán hàng trực tiếp độ trễ thấp).

Toàn bộ hệ sinh thái gồm 3 thành phần chính giao tiếp qua REST API, WebRTC và Realtime Channels:

```mermaid
flowchart LR
    Store["🛒 Storefront Web/App\n(Khách hàng)"]
    Admin["🏪 Seller / Admin Portal\n(Nhà bán hàng & Quản trị)"]
    API["⚙️ Core Backend API\n(NestJS + Knex)"]
    DB[("🐘 PostgreSQL\n(Supabase / Directus Schema)")]
    Redis[("⚡ Redis\n(store:* & admin:* + BullMQ)")]
    LiveKit["📡 LiveKit Cloud\n(WebRTC Video & DataChannel)"]
    Realtime["🔔 Supabase Realtime\n& Storage"]
    Stripe["💳 Stripe\n(Checkout & Webhooks)"]

    Store -->|JWT aud:store| API
    Admin -->|JWT aud:admin| API
    Store <-->|WebRTC Subscribe + Data| LiveKit
    Admin <-->|WebRTC Publish + Data| LiveKit
    Store <-->|Realtime Events| Realtime
    Admin <-->|Realtime Events| Realtime

    API --> DB
    API --> Redis
    API --> LiveKit
    API --> Realtime
    API --> Stripe
```

---

## 📦 Các Repository trong tổ chức

> *Cập nhật link repo tương ứng của tổ chức vào bảng bên dưới.*

| Repository | Vai trò | Công nghệ chính |
| :--- | :--- | :--- |
| **`store-frontend`** | Giao diện mua sắm cho khách hàng (Storefront, Reels, Livestream, Checkout) | Next.js / React, TypeScript, LiveKit Client |
| **`admin-frontend`** | Cổng quản trị & Seller Center cho nhà bán hàng (Sản phẩm, Đơn hàng, Kho, Khuyến mãi, Live Studio) | Next.js / React, TypeScript, LiveKit Client |
| **`directus-knex-app`** | Core Backend API xử lý toàn bộ nghiệp vụ Store & Admin | NestJS 11, Knex, PostgreSQL, Redis, BullMQ, LiveKit, Stripe |

---

## ✨ Tính năng nổi bật

### 🛒 Trải nghiệm Khách hàng (Storefront)
- **Khám phá & Mua sắm:** Tìm kiếm, lọc đa tiêu chí, sắp xếp theo phổ biến / mới nhất / bán chạy / giá, xem trang cửa hàng (Shop Profile kèm ảnh bìa & nút **Follow Shop**).
- **Giỏ hàng & Mua ngay (Buy Now):**
  - Giỏ hàng đa nhà bán hàng (`cart-v2`) tự động gom nhóm theo từng shop, quản lý tồn kho giữ chỗ.
  - **Mua ngay (Stateless Direct Checkout)** đặt hàng trực tiếp trong 1 transaction nguyên tử có row-lock `FOR UPDATE` chống oversell, không làm ảnh hưởng giỏ hàng chính.
- **Thanh toán & Đơn hàng (`orders-v2`):** Hỗ trợ COD và thanh toán thẻ qua **Stripe Checkout + Webhooks**, tự động chia đơn con theo từng shop (`vendor_order`), cập nhật lượt bán & thông báo realtime.
- **Đánh giá sản phẩm:** Đánh giá theo sao, thống kê phân bổ rating, đính kèm hình ảnh, bình luận phản hồi và lượt "Hữu ích".
- **Social Commerce — Video Reels:** Feed video ngắn gắn sản phẩm, đếm lượt xem chống spam bằng Redis cooldown, thả tim, bình luận đa cấp và trạng thái follow shop ngay trên video.
- **Livestream bán hàng trực tiếp:** Xem live WebRTC độ trễ thấp (< 500ms) qua **LiveKit**, xem danh sách sản phẩm trong live, sản phẩm đang ghim realtime, chat trực tiếp, thả tim và đếm người xem realtime.
- **Xác thực linh hoạt:** Đăng ký / đăng nhập Email & mật khẩu, đăng nhập **Google (OAuth / Firebase ID Token)**, phân tách hoàn toàn JWT giữa `store` và `admin`.

### 🏪 Cổng Nhà bán hàng & Quản trị (Admin / Seller Center)
- **Xác minh nhà bán hàng (KYC):** Hỗ trợ 3 loại hình kinh doanh — Cá nhân (`individual`), Hộ kinh doanh (`household`), và Doanh nghiệp (`company`) kèm upload hồ sơ/giấy phép.
- **Quản lý Sản phẩm & Kho hàng:** Tạo/sửa sản phẩm đa biến thể (Options & Variants), quản lý nhiều kho hàng (`warehouses`), kho mặc định và đồng bộ tồn kho tự động.
- **Khuyến mãi & Chiến dịch:** Tạo đa dạng chương trình ưu đãi (Product Discount, Voucher shop, Coupon khách mới/khách quay lại, Mua nhiều giảm nhiều, Quà tặng kèm, Promo Code, Campaign).
- **Live Studio:** Tạo/lên lịch phiên live, phát video trực tiếp từ trình duyệt (WebRTC) hoặc OBS, gắn & ghim sản phẩm bán ngay trên màn hình người xem, chat tương tác realtime với khách.
- **Quản lý Đơn hàng & Thông báo:** Theo dõi và xử lý đơn hàng theo từng shop, nhận thông báo đơn mới realtime.

---

## 🛠️ Kiến trúc kỹ thuật & Tối ưu hiệu năng

- **Phân tách bảo mật JWT (`admin` vs `store`):** Sử dụng `aud` và secret độc lập cho Store và Admin, chống dùng chéo token giữa hai cổng.
- **Redis Namespacing & Cross-Namespace Invalidation:** Toàn bộ key được tách rõ thành nhóm `store:*` và `admin:*` để dễ giám sát trên RedisInsight; mọi thao tác cập nhật từ Admin tự động xóa cache tương ứng ở Store để dữ liệu luôn đồng bộ tức thì.
- **Truy vấn SQL tối ưu:** Sử dụng `LEFT JOIN LATERAL`, bulk insert loại bỏ N+1 trong xử lý đơn hàng, và `FOR UPDATE` row-level locking cho giao dịch mua ngay.
- **Dual-Channel Realtime cho Livestream:** Đẩy đồng thời sự kiện chat, ghim sản phẩm, lượt xem và thả tim qua **LiveKit DataChannel** và **Supabase Realtime** đảm bảo độ trễ thấp và độ tin cậy cao.

---

## 🚀 Hướng dẫn nhanh cho thành viên mới

1. **Clone các repository** cần thiết (`directus-knex-app`, `store-frontend`, `admin-frontend`).
2. **Cấu hình biến môi trường (`.env`)** theo file `.env.example` ở từng dự án:
   - PostgreSQL / Supabase (`DB_*`, `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`)
   - Redis (`REDIS_URL`)
   - JWT (`JWT_SECRET`, `ADMIN_JWT_SECRET`, `STORE_JWT_SECRET`)
   - Stripe (`STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`)
   - LiveKit (`LIVEKIT_URL`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET`)
3. **Chạy Backend API** tại cổng `3001` (Swagger docs có sẵn tại `/api` hoặc `/docs` tùy cấu hình) trước khi khởi động Store & Admin Frontend.

---

## 👥 Đóng góp & Quy ước làm việc

- Tạo nhánh theo quy ước: `feat/<ten-tinh-nang>`, `fix/<ten-loi>`, `refactor/<mo-ta>`.
- Kiểm tra `npx tsc --noEmit` và lint trước khi mở Pull Request.
- Không commit file `.env` hoặc các khóa bí mật (API keys, secrets) lên repository.

---

<div align="center">
  <sub>Built with ❤️ by the E-Commerce Platform Engineering Team</sub>
</div>
