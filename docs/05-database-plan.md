# Database Plan

## Core Entities

1. profiles
2. wallets
3. categories
4. income_sources
5. transactions
6. recurring_bills
7. user_preferences
8. onboarding_progress

## wallets

Purpose:
Menyimpan dompet/sumber saldo user.

Fields:
- id
- user_id
- name
- type
- provider
- confirmed_balance
- estimated_balance
- confidence
- last_confirmed_at
- is_active
- created_at
- updated_at

## transactions

Purpose:
Menyimpan semua uang masuk/keluar.

Fields:
- id
- user_id
- wallet_id
- category_id
- income_source_id
- amount
- direction
- type
- merchant
- note
- source
- confidence
- occurred_at
- is_duplicate
- created_at
- updated_at

## categories

Purpose:
Menyimpan kategori pengeluaran dan pemasukan user.

Fields:
- id
- user_id
- name
- type
- icon
- is_income
- is_system
- budget_amount
- budget_period
- is_active
- created_at
- updated_at

## income_sources

Purpose:
Menyimpan sumber pemasukan user.

Fields:
- id
- user_id
- name
- type
- icon
- is_active
- created_at
- updated_at

## recurring_bills

Purpose:
Mendukung tagihan rutin manual.

Fields:
- id
- user_id
- wallet_id
- category_id
- amount
- type
- merchant
- note
- next_due_date
- interval
- interval_unit
- is_active
- created_at
- updated_at

## user_preferences

Purpose:
Menyimpan preferensi user. Sebagian besar di-handle oleh RLS dan default config, tapi tabel ini tersedia jika suatu saat perlu custom per-user setting.

Fields:
- id
- user_id
- currency
- date_format
- timezone
- notifications_enabled
- created_at
- updated_at

## onboarding_progress

Purpose:
Tracking milestone onboarding per user.

Fields:
- id
- user_id
- step
- completed_at
- created_at
- updated_at

## Schema Overview

```
profiles
  id (UUID) PK
  email
  name
  created_at

wallets
  id (UUID) PK
  user_id (FK to profiles.id)
  name
  type
  provider
  confirmed_balance
  estimated_balance
  confidence
  last_confirmed_at
  is_active
  created_at
  updated_at

transactions
  id (UUID) PK
  user_id (FK to profiles.id)
  wallet_id (FK to wallets.id)
  category_id (FK to categories.id)
  income_source_id (FK to income_sources.id)
  amount
  direction
  type
  merchant
  note
  source
  confidence
  occurred_at
  is_duplicate
  created_at
  updated_at

categories
  id (UUID) PK
  user_id (FK to profiles.id)
  name
  type
  icon
  is_income
  is_system
  budget_amount
  budget_period
  is_active
  created_at
  updated_at

income_sources
  id (UUID) PK
  user_id (FK to profiles.id)
  name
  type
  icon
  is_active
  created_at
  updated_at

recurring_bills
  id (UUID) PK
  user_id (FK to profiles.id)
  wallet_id (FK to wallets.id)
  category_id (FK to categories.id)
  amount
  type
  merchant
  note
  next_due_date
  interval
  interval_unit
  is_active
  created_at
  updated_at

user_preferences
  id (UUID) PK
  user_id (FK to profiles.id)
  currency
  date_format
  timezone
  notifications_enabled
  created_at
  updated_at

onboarding_progress
  id (UUID) PK
  user_id (FK to profiles.id)
  step
  completed_at
  created_at
  updated_at
```

## RLS POLICY OUTLINE

- Semua tabel user-owned: RLS enabled
- Schema di-set non-public, app mengakses lewat RLS policy
- Public schema hanya untuk metadata yang dibagikan antar-user (misal: list kategori default, data ikon, dsb)
- Auth-validated service role dipakai hanya via backend server

## Initial Sample Data

Supabase starter seed (public schema) must include:

- default income sources
- default categories (income & expense)
- default notification preferences
- onboarding checklist content
- default currency list

## MVP Database Requirements

- Wallet
- Transaksi (income / expense)
- Kategori
- Sumber pemasukan
- Riwayat transaksi
- User
- Onboarding progress
- Tagihan rutin (manual)
- User preferences (currency, date_format, notifications_enabled)
- UI states (empty, loading, error, success
