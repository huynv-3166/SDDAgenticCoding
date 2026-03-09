# Features & API Specification
# Expense Tracker — API Endpoints, Validation & UI Behavior

## Overview

Tài liệu này mô tả chi tiết từng feature: API endpoints, request/response format, Zod validation schemas, và hành vi UI tương ứng. Đây là tài liệu tham chiếu chính để sinh code (`/build`).

---

## Zod Validation Schemas (`lib/validations.ts`)

```typescript
import { z } from 'zod'

// --- Categories ---
export const categorySchema = z.object({
  name: z.string().min(1, 'Tên không được để trống').max(50, 'Tối đa 50 ký tự'),
  icon: z.string().min(1),
  color: z.string().regex(/^#[0-9a-fA-F]{6}$/, 'Màu không hợp lệ'),
  type: z.enum(['income', 'expense', 'both']),
})
export type CategoryInput = z.infer<typeof categorySchema>

// --- Transactions ---
export const transactionSchema = z.object({
  type: z.enum(['income', 'expense']),
  amount: z.number().int().positive('Số tiền phải lớn hơn 0'),
  category_id: z.string().uuid().nullable().optional(),
  description: z.string().max(500).nullable().optional(),
  transaction_date: z.string().regex(/^\d{4}-\d{2}-\d{2}$/, 'Ngày không hợp lệ'),
})
export type TransactionInput = z.infer<typeof transactionSchema>

// --- Filters ---
export const transactionFilterSchema = z.object({
  type: z.enum(['income', 'expense']).optional(),
  category_id: z.string().uuid().optional(),
  date_from: z.string().optional(),
  date_to: z.string().optional(),
  search: z.string().optional(),
  page: z.coerce.number().int().positive().default(1),
  limit: z.coerce.number().int().positive().max(100).default(20),
})
export type TransactionFilter = z.infer<typeof transactionFilterSchema>

export const dashboardFilterSchema = z.object({
  date_from: z.string().regex(/^\d{4}-\d{2}-\d{2}$/),
  date_to: z.string().regex(/^\d{4}-\d{2}-\d{2}$/),
})
export type DashboardFilter = z.infer<typeof dashboardFilterSchema>
```

---

## Feature 1: Authentication

### Pages

#### `/register` — Đăng ký
- **Form fields**: `email` (required, valid email), `password` (min 8 chars), `confirmPassword` (must match)
- **Submit**: POST tới Supabase Auth `signUp`
- **On success**: redirect `/` + tạo default categories cho user mới (gọi server action)
- **On error**: hiển thị lỗi inline dưới field tương ứng

#### `/login` — Đăng nhập
- **Form fields**: `email`, `password`
- **Submit**: POST tới Supabase Auth `signInWithPassword`
- **On success**: redirect `/`
- **On error**: toast "Email hoặc mật khẩu không đúng"

### Middleware (`middleware.ts`)
- Tất cả routes trong `(dashboard)` phải có session hợp lệ
- Nếu không có session → redirect `/login`
- Nếu đã login và truy cập `/login` hoặc `/register` → redirect `/`

---

## Feature 2: Categories

### API Endpoints

#### `GET /api/categories`
- **Auth**: required
- **Query params**: none
- **Logic**: Lấy tất cả categories của user hiện tại, sort theo `name ASC`
- **Response**:
```json
{
  "data": [
    { "id": "uuid", "name": "Ăn uống", "icon": "utensils", "color": "#f97316", "type": "expense", "created_at": "..." }
  ],
  "error": null
}
```

#### `POST /api/categories`
- **Auth**: required
- **Body**: `CategoryInput` (validated with `categorySchema`)
- **Logic**: Insert category với `user_id = auth.uid()`
- **Response**: `{ "data": { ...category }, "error": null }`
- **Errors**:
  - `409` nếu tên đã tồn tại: `{ "data": null, "error": "Tên danh mục đã tồn tại" }`
  - `400` nếu validation fail

#### `PUT /api/categories/[id]`
- **Auth**: required
- **Body**: `CategoryInput` (partial, chỉ các field cần update)
- **Logic**: Update category, kiểm tra `id` thuộc về user (RLS xử lý tự động)
- **Response**: `{ "data": { ...category }, "error": null }`
- **Errors**: `404` nếu không tìm thấy

#### `DELETE /api/categories/[id]`
- **Auth**: required
- **Logic**: Xóa category. Transactions liên quan tự SET NULL (DB constraint)
- **Response**: `{ "data": { "id": "..." }, "error": null }`
- **Errors**: `404` nếu không tìm thấy

### UI: `/categories`

**Layout**: Grid 2-3 cột, mỗi card hiển thị icon + màu + tên + badge loại

**Empty state**: "Chưa có danh mục nào. Tạo danh mục đầu tiên!"

**Add/Edit Dialog**:
- Field: Tên (input), Loại (select: Thu/Chi/Cả hai), Icon (select từ preset list), Màu (color picker hoặc preset swatches)
- Validation inline với React Hook Form + Zod
- Submit → POST/PUT → toast success/error → refetch list

**Delete**:
- Click xóa → confirm dialog: "Xóa danh mục này? Các giao dịch liên quan sẽ không còn danh mục."
- Confirm → DELETE → toast → remove khỏi list

---

## Feature 3: Transactions

### API Endpoints

#### `GET /api/transactions`
- **Auth**: required
- **Query params** (từ `transactionFilterSchema`):
  - `type`: `income` | `expense`
  - `category_id`: uuid
  - `date_from`: `YYYY-MM-DD`
  - `date_to`: `YYYY-MM-DD`
  - `search`: string (tìm trong `description`, case-insensitive)
  - `page`: number (default 1)
  - `limit`: number (default 20, max 100)
- **Logic**:
  - Query transactions kết hợp join category (select: `id,name,icon,color`)
  - Filter theo các params
  - Sort: `transaction_date DESC, created_at DESC`
  - Trả về kèm `total_count` để client tính pagination
- **Response**:
```json
{
  "data": {
    "transactions": [...],
    "total_count": 42,
    "page": 1,
    "limit": 20
  },
  "error": null
}
```

#### `POST /api/transactions`
- **Auth**: required
- **Body**: `TransactionInput`
- **Logic**: Insert với `user_id = auth.uid()`
- **Response**: `{ "data": { ...transaction }, "error": null }`

#### `GET /api/transactions/[id]`
- **Auth**: required
- **Logic**: Lấy single transaction với join category
- **Response**: `{ "data": { ...transaction, category: {...} }, "error": null }`
- **Errors**: `404` nếu không tìm thấy

#### `PUT /api/transactions/[id]`
- **Auth**: required
- **Body**: `TransactionInput` (partial)
- **Logic**: Update, RLS đảm bảo chỉ update của mình
- **Response**: `{ "data": { ...transaction }, "error": null }`

#### `DELETE /api/transactions/[id]`
- **Auth**: required
- **Response**: `{ "data": { "id": "..." }, "error": null }`
- **Errors**: `404` nếu không tìm thấy

### UI: `/transactions`

**Filter bar** (sticky top):
- Dropdown: Loại (Tất cả / Thu / Chi)
- Dropdown: Danh mục (Tất cả + list categories)
- Date range picker: từ ngày → đến ngày
- Search input: tìm kiếm theo ghi chú
- Button: "Xóa bộ lọc"

**Table columns**: Ngày | Loại (badge) | Danh mục (icon+tên) | Mô tả | Số tiền | Actions (edit/delete)

**Pagination**: hiển thị `Trang X / Y`, nút Prev/Next

**Add button**: mở Dialog form thêm mới

**Export button**: gọi `GET /api/export?...` với cùng filter hiện tại

**Add/Edit Form (Dialog hoặc page `/transactions/[id]`)**:
- Field: Loại (radio: Thu/Chi), Số tiền (number input, format VNĐ), Danh mục (select), Ngày (date picker), Ghi chú (textarea)
- Validation: amount > 0, date required, type required

**Delete**: inline confirm popover → DELETE → toast → remove row

### UI: `/transactions/[id]`
- Server Component fetch transaction by ID
- Render form điền sẵn dữ liệu
- Nút Lưu thay đổi / Hủy (back) / Xóa giao dịch

---

## Feature 4: Dashboard

### API Endpoints

#### `GET /api/transactions/summary`
- **Auth**: required
- **Query params**:
  - `date_from`: `YYYY-MM-DD` (required)
  - `date_to`: `YYYY-MM-DD` (required)
- **Logic**: Aggregate query tính tổng thu, tổng chi trong khoảng thời gian
```sql
SELECT
  SUM(CASE WHEN type = 'income' THEN amount ELSE 0 END) as total_income,
  SUM(CASE WHEN type = 'expense' THEN amount ELSE 0 END) as total_expense
FROM transactions
WHERE user_id = auth.uid()
  AND transaction_date BETWEEN date_from AND date_to
```
- **Response**:
```json
{
  "data": {
    "total_income": 5000000,
    "total_expense": 3200000,
    "balance": 1800000
  },
  "error": null
}
```

#### `GET /api/transactions/daily`
- **Auth**: required
- **Query params**: `date_from`, `date_to`
- **Logic**: Group by date, aggregate income/expense mỗi ngày
- **Response**:
```json
{
  "data": [
    { "date": "2026-03-01", "income": 0, "expense": 150000 },
    { "date": "2026-03-02", "income": 5000000, "expense": 200000 }
  ],
  "error": null
}
```

#### `GET /api/transactions/by-category`
- **Auth**: required
- **Query params**: `date_from`, `date_to`, `type` (default `expense`)
- **Logic**: Group by category, tính tổng amount
- **Response**:
```json
{
  "data": [
    { "category_id": "uuid", "category_name": "Ăn uống", "category_color": "#f97316", "total": 1200000 },
    { "category_id": null, "category_name": "Chưa phân loại", "category_color": "#94a3b8", "total": 300000 }
  ],
  "error": null
}
```

### UI: `/` (Dashboard)

**Date range selector** (top):
- Preset buttons: "Tháng này" | "Tháng trước" | "3 tháng" | "Năm nay"
- Custom: date range picker

**Summary cards** (3 cards):
- Tổng thu (màu xanh lá, icon TrendingUp)
- Tổng chi (màu đỏ, icon TrendingDown)
- Số dư (màu xanh dương, icon Wallet) — có thể âm

**Bar Chart** (Recharts `BarChart`):
- X-axis: ngày trong khoảng
- Y-axis: số tiền (format nghìn VNĐ)
- 2 bars: Thu (xanh lá) + Chi (đỏ)
- Tooltip hiển thị số tiền format đầy đủ

**Pie Chart** (Recharts `PieChart`):
- Chỉ hiển thị chi tiêu (expense) theo danh mục
- Legend bên phải: tên danh mục + % + số tiền
- Màu lấy từ `category.color`

**Recent Transactions** (5 giao dịch gần nhất):
- Bảng rút gọn: Ngày | Danh mục | Mô tả | Số tiền
- Link "Xem tất cả →" trỏ tới `/transactions`

---

## Feature 5: Export CSV

### API Endpoint

#### `GET /api/export`
- **Auth**: required
- **Query params**: cùng với `GET /api/transactions` nhưng không có `page`/`limit`
  - `type`, `category_id`, `date_from`, `date_to`, `search`
- **Logic**:
  1. Query tất cả transactions matching filter (không phân trang)
  2. Build CSV string với headers
  3. Return `Response` với headers:
     - `Content-Type: text/csv; charset=utf-8`
     - `Content-Disposition: attachment; filename="transactions-YYYY-MM-DD.csv"`
- **CSV Format**:
```csv
ID,Ngày,Loại,Danh mục,Mô tả,Số tiền (VNĐ)
uuid,2026-03-09,Chi,Ăn uống,Cơm trưa,85000
uuid,2026-03-08,Thu,Lương,Lương tháng 3,15000000
```
- **Response**: raw CSV text (không phải JSON)

### UI
- Button "Export CSV" trên trang `/transactions`
- Click → `window.location.href = '/api/export?' + currentFilters`
- Browser tự trigger download

---

## Acceptance Criteria Tổng hợp

### Auth
- [ ] User đăng ký được với email + password hợp lệ
- [ ] User đăng nhập được và được redirect về Dashboard
- [ ] Route `(dashboard)` redirect về `/login` nếu chưa auth
- [ ] Default categories được tạo tự động sau khi đăng ký

### Categories
- [ ] CRUD đầy đủ hoạt động (create, read, update, delete)
- [ ] Không thể tạo 2 categories trùng tên
- [ ] Xóa category không xóa transaction liên quan
- [ ] Empty state hiển thị khi chưa có category

### Transactions
- [ ] CRUD đầy đủ hoạt động
- [ ] Filter theo type, category, date range hoạt động đúng
- [ ] Search theo description hoạt động (case-insensitive)
- [ ] Pagination hoạt động đúng
- [ ] Amount hiển thị đúng format VNĐ

### Dashboard
- [ ] Summary cards hiển thị đúng tổng thu/chi/số dư
- [ ] Bar chart hiển thị đúng dữ liệu theo ngày
- [ ] Pie chart hiển thị đúng phân bổ chi tiêu
- [ ] Date range filter cập nhật toàn bộ Dashboard
- [ ] 5 giao dịch gần nhất hiển thị đúng

### Export
- [ ] CSV download được trigger khi click button
- [ ] CSV có đúng headers và data
- [ ] Filter hiện tại được áp dụng khi export

---

## Related Specs

- [01-product-overview.md](./01-product-overview.md) — Tổng quan sản phẩm
- [02-data-model.md](./02-data-model.md) — Schema database
