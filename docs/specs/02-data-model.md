# Data Model Specification
# Expense Tracker — Database Schema & RLS Policies

## Overview

Toàn bộ dữ liệu lưu trên Supabase (PostgreSQL). Có 2 tables chính:
- `categories` — danh mục thu/chi do người dùng tạo
- `transactions` — giao dịch thu/chi của người dùng

Bảng `auth.users` được quản lý hoàn toàn bởi Supabase Auth, không cần tạo thêm bảng `profiles`.

---

## Entity Relationship Diagram

```
auth.users (managed by Supabase)
    │
    ├── categories (user_id FK)
    │       │
    └── transactions (user_id FK, category_id FK → categories.id)
```

---

## Table: `categories`

### Purpose
Lưu các danh mục thu/chi do từng người dùng tự tạo.

### Schema

| Column | Type | Constraints | Default | Description |
|--------|------|-------------|---------|-------------|
| `id` | `uuid` | PRIMARY KEY | `gen_random_uuid()` | ID danh mục |
| `user_id` | `uuid` | NOT NULL, FK → `auth.users(id)` ON DELETE CASCADE | — | Chủ sở hữu |
| `name` | `text` | NOT NULL | — | Tên danh mục (vd: "Ăn uống") |
| `icon` | `text` | NOT NULL | `'tag'` | Tên icon từ Lucide React |
| `color` | `text` | NOT NULL | `'#6366f1'` | Màu hex (vd: "#f97316") |
| `type` | `text` | NOT NULL, CHECK IN ('income','expense','both') | `'both'` | Áp dụng cho loại giao dịch nào |
| `created_at` | `timestamptz` | NOT NULL | `now()` | Thời điểm tạo |
| `updated_at` | `timestamptz` | NOT NULL | `now()` | Thời điểm cập nhật |

### Indexes
```sql
CREATE INDEX idx_categories_user_id ON categories(user_id);
```

### Business Rules
- Tên danh mục không được để trống, tối đa 50 ký tự
- `color` phải là chuỗi hex hợp lệ (pattern: `^#[0-9a-fA-F]{6}$`)
- Một user không được có 2 danh mục trùng tên (unique per user)
- Khi xóa category, transactions liên quan sẽ set `category_id = NULL`

### Unique Constraint
```sql
UNIQUE (user_id, name)
```

---

## Table: `transactions`

### Purpose
Lưu từng giao dịch thu (income) hoặc chi (expense) của người dùng.

### Schema

| Column | Type | Constraints | Default | Description |
|--------|------|-------------|---------|-------------|
| `id` | `uuid` | PRIMARY KEY | `gen_random_uuid()` | ID giao dịch |
| `user_id` | `uuid` | NOT NULL, FK → `auth.users(id)` ON DELETE CASCADE | — | Chủ sở hữu |
| `type` | `text` | NOT NULL, CHECK IN ('income','expense') | — | Loại giao dịch |
| `amount` | `integer` | NOT NULL, CHECK > 0 | — | Số tiền (VNĐ, luôn dương) |
| `category_id` | `uuid` | NULLABLE, FK → `categories(id)` ON DELETE SET NULL | `NULL` | Danh mục |
| `description` | `text` | NULLABLE | `NULL` | Ghi chú / mô tả |
| `transaction_date` | `date` | NOT NULL | `CURRENT_DATE` | Ngày giao dịch (không cần giờ) |
| `created_at` | `timestamptz` | NOT NULL | `now()` | Thời điểm tạo record |
| `updated_at` | `timestamptz` | NOT NULL | `now()` | Thời điểm cập nhật |

### Indexes
```sql
CREATE INDEX idx_transactions_user_id ON transactions(user_id);
CREATE INDEX idx_transactions_user_date ON transactions(user_id, transaction_date DESC);
CREATE INDEX idx_transactions_category_id ON transactions(category_id);
```

### Business Rules
- `amount` phải là số nguyên dương > 0 (đơn vị: VNĐ)
- `transaction_date` là ngày (type `date`), không lưu giờ/phút
- `description` tối đa 500 ký tự
- `category_id` có thể NULL (giao dịch chưa phân loại)
- `type` phải là `'income'` hoặc `'expense'`

---

## Row Level Security (RLS)

RLS **bắt buộc bật** trên tất cả tables. Mọi truy vấn phải qua `auth.uid()`.

### categories — RLS Policies

```sql
ALTER TABLE categories ENABLE ROW LEVEL SECURITY;

-- SELECT: chỉ xem của mình
CREATE POLICY "users can view own categories"
  ON categories FOR SELECT
  USING (auth.uid() = user_id);

-- INSERT: chỉ tạo cho chính mình
CREATE POLICY "users can insert own categories"
  ON categories FOR INSERT
  WITH CHECK (auth.uid() = user_id);

-- UPDATE: chỉ sửa của mình
CREATE POLICY "users can update own categories"
  ON categories FOR UPDATE
  USING (auth.uid() = user_id)
  WITH CHECK (auth.uid() = user_id);

-- DELETE: chỉ xóa của mình
CREATE POLICY "users can delete own categories"
  ON categories FOR DELETE
  USING (auth.uid() = user_id);
```

### transactions — RLS Policies

```sql
ALTER TABLE transactions ENABLE ROW LEVEL SECURITY;

-- SELECT
CREATE POLICY "users can view own transactions"
  ON transactions FOR SELECT
  USING (auth.uid() = user_id);

-- INSERT
CREATE POLICY "users can insert own transactions"
  ON transactions FOR INSERT
  WITH CHECK (auth.uid() = user_id);

-- UPDATE
CREATE POLICY "users can update own transactions"
  ON transactions FOR UPDATE
  USING (auth.uid() = user_id)
  WITH CHECK (auth.uid() = user_id);

-- DELETE
CREATE POLICY "users can delete own transactions"
  ON transactions FOR DELETE
  USING (auth.uid() = user_id);
```

---

## Auto-update `updated_at` Trigger

```sql
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = now();
  RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER update_categories_updated_at
  BEFORE UPDATE ON categories
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_transactions_updated_at
  BEFORE UPDATE ON transactions
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

---

## TypeScript Types

Các type này được dùng xuyên suốt codebase, định nghĩa trong `lib/types.ts`:

```typescript
export type TransactionType = 'income' | 'expense'
export type CategoryType = 'income' | 'expense' | 'both'

export interface Category {
  id: string
  user_id: string
  name: string
  icon: string
  color: string
  type: CategoryType
  created_at: string
  updated_at: string
}

export interface Transaction {
  id: string
  user_id: string
  type: TransactionType
  amount: number          // VNĐ, integer > 0
  category_id: string | null
  description: string | null
  transaction_date: string  // ISO date string: "YYYY-MM-DD"
  created_at: string
  updated_at: string
  // Joined fields (when queried with category)
  category?: Pick<Category, 'id' | 'name' | 'icon' | 'color'>
}

// Dashboard aggregates
export interface DashboardSummary {
  total_income: number
  total_expense: number
  balance: number
}

export interface DailyAggregate {
  date: string
  income: number
  expense: number
}

export interface CategoryAggregate {
  category_id: string | null
  category_name: string
  category_color: string
  total: number
}
```

---

## Seed Data (Default Categories)

Khi người dùng đăng ký lần đầu, tạo sẵn các danh mục mặc định:

| name | icon | color | type |
|------|------|-------|------|
| Ăn uống | `utensils` | `#f97316` | expense |
| Di chuyển | `car` | `#3b82f6` | expense |
| Mua sắm | `shopping-bag` | `#ec4899` | expense |
| Giải trí | `tv` | `#8b5cf6` | expense |
| Y tế | `heart-pulse` | `#ef4444` | expense |
| Hóa đơn | `receipt` | `#64748b` | expense |
| Lương | `banknote` | `#22c55e` | income |
| Thu nhập khác | `wallet` | `#10b981` | income |

---

## Migration File Naming

```
supabase/migrations/
  20260309000001_create_categories.sql
  20260309000002_create_transactions.sql
```

---

## Related Specs

- [01-product-overview.md](./01-product-overview.md) — Tổng quan sản phẩm
- [03-features-api.md](./03-features-api.md) — API endpoints sử dụng các tables này
