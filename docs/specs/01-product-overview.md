# Product Overview Specification
# Expense Tracker — Ứng dụng quản lý chi tiêu cá nhân

## Overview

Expense Tracker là ứng dụng web giúp người dùng theo dõi thu nhập và chi tiêu cá nhân. Người dùng có thể tạo các giao dịch (Transaction) thuộc loại thu (income) hoặc chi (expense), phân loại theo danh mục (Category), và xem báo cáo tổng hợp theo ngày/tuần/tháng trên Dashboard. Ứng dụng hỗ trợ lọc, tìm kiếm giao dịch và xuất dữ liệu ra file CSV.

---

## Target Users

- Người dùng cá nhân muốn kiểm soát tài chính hàng ngày
- Không yêu cầu kiến thức kế toán — giao diện đơn giản, dễ dùng

---

## Core Features

| # | Feature | Priority |
|---|---------|----------|
| 1 | Đăng ký / Đăng nhập (email + password) | P0 |
| 2 | Quản lý danh mục chi tiêu (Categories) | P0 |
| 3 | Thêm / sửa / xóa giao dịch (Transactions) | P0 |
| 4 | Dashboard: tổng quan thu/chi theo khoảng thời gian | P0 |
| 5 | Lọc và tìm kiếm giao dịch | P1 |
| 6 | Export dữ liệu ra CSV | P1 |

---

## User Stories

### Auth
- Là người dùng mới, tôi muốn đăng ký tài khoản bằng email và mật khẩu để bắt đầu sử dụng ứng dụng
- Là người dùng đã có tài khoản, tôi muốn đăng nhập để truy cập dữ liệu của mình
- Là người dùng đang đăng nhập, tôi muốn đăng xuất khỏi ứng dụng

### Categories
- Là người dùng, tôi muốn tạo danh mục chi tiêu tùy chỉnh (ví dụ: Ăn uống, Di chuyển, Giải trí) để phân loại giao dịch
- Là người dùng, tôi muốn chỉnh sửa tên và màu sắc của danh mục
- Là người dùng, tôi muốn xóa danh mục không còn dùng đến
- Là người dùng, tôi muốn mỗi danh mục có icon và màu sắc để dễ nhận biết

### Transactions
- Là người dùng, tôi muốn thêm một giao dịch mới với: loại (thu/chi), số tiền, danh mục, ngày, ghi chú
- Là người dùng, tôi muốn xem danh sách tất cả giao dịch có phân trang
- Là người dùng, tôi muốn chỉnh sửa thông tin một giao dịch đã tạo
- Là người dùng, tôi muốn xóa một giao dịch
- Là người dùng, tôi muốn lọc giao dịch theo: loại (thu/chi), danh mục, khoảng thời gian
- Là người dùng, tôi muốn tìm kiếm giao dịch theo ghi chú

### Dashboard
- Là người dùng, tôi muốn xem tổng thu, tổng chi và số dư trong khoảng thời gian chọn (tháng này mặc định)
- Là người dùng, tôi muốn xem biểu đồ cột (bar chart) so sánh thu/chi theo ngày hoặc tháng
- Là người dùng, tôi muốn xem biểu đồ tròn (pie chart) phân bổ chi tiêu theo danh mục
- Là người dùng, tôi muốn xem danh sách 5 giao dịch gần nhất trên Dashboard

### Export
- Là người dùng, tôi muốn xuất toàn bộ giao dịch (hoặc sau khi lọc) ra file CSV để phân tích bên ngoài

---

## Screens / Pages

### 1. `/login` — Đăng nhập
- Form: email, password
- Link chuyển sang trang đăng ký

### 2. `/register` — Đăng ký
- Form: email, password, confirm password
- Sau đăng ký thành công → redirect về `/`

### 3. `/` (Dashboard) — Tổng quan
- Filter bar: chọn khoảng thời gian (tháng này / tháng trước / 3 tháng / tùy chỉnh)
- 3 thẻ số liệu: Tổng thu | Tổng chi | Số dư
- Bar chart: thu/chi theo ngày trong tháng
- Pie chart: chi tiêu theo danh mục
- Bảng: 5 giao dịch gần nhất

### 4. `/transactions` — Danh sách giao dịch
- Bảng giao dịch có phân trang (20 items/page)
- Filter: loại, danh mục, date range
- Search: tìm theo description
- Button: Thêm mới | Export CSV
- Mỗi row: icon sửa / xóa

### 5. `/transactions/[id]` — Chi tiết / Sửa giao dịch
- Form điền sẵn dữ liệu giao dịch
- Nút Lưu / Hủy / Xóa

### 6. `/categories` — Quản lý danh mục
- Grid danh mục (icon + tên + màu)
- Dialog thêm / sửa danh mục
- Xóa danh mục (confirm nếu có giao dịch liên quan)

---

## Out of Scope (v1)

- Xác thực 2 yếu tố (2FA)
- Đa tiền tệ
- Chia sẻ dữ liệu giữa nhiều người dùng
- Mobile app (native)
- Nhắc nhở / thông báo tự động
- Tích hợp ngân hàng

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 15+ (App Router), TypeScript |
| Backend | Next.js Route Handlers (API Routes) |
| Database | Supabase (PostgreSQL) |
| Auth | Supabase Auth |
| UI | shadcn/ui + Tailwind CSS v4 |
| Charts | Recharts |
| Forms | React Hook Form + Zod |
| Currency | Lưu integer (cents = VNĐ × 1), hiển thị format VNĐ |
| Date | Lưu ISO string (UTC), hiển thị với date-fns |

---

## Non-Functional Requirements

- Responsive: hoạt động tốt trên màn hình ≥ 768px
- Auth: tất cả routes trong `(dashboard)` đều yêu cầu đăng nhập
- Security: RLS bật trên tất cả tables — user chỉ thấy dữ liệu của mình
- Performance: trang Dashboard load < 2s với ≤ 1000 giao dịch

---

## Related Specs

- [02-data-model.md](./02-data-model.md) — Schema database chi tiết
- [03-features-api.md](./03-features-api.md) — Chi tiết từng feature và API endpoints
