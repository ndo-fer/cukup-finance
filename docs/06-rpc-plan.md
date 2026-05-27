# Backend RPC Plan

## Required RPC for MVP

### adjust_wallet_balance

Purpose:
Mengubah saldo confirmed wallet dan mencatat adjustment transaction.

Input:
- p_wallet_id
- p_new_balance
- p_reason
- p_source

Output:
- success boolean / inserted adjustment id

Why RPC:
Supaya update wallet dan pencatatan selisih saldo terjadi atomik.

---

### delete_user_data

Purpose:
Menghapus seluruh data user saat user delete account.

Input:
- none

Output:
- success boolean

Why RPC:
Data user tersebar di banyak tabel dan harus dihapus aman berdasarkan auth.uid().