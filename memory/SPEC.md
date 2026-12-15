# JK Products — Factory Order Management ERP (clone of github.com/anhad592/1.0.8)
Code copied unchanged from repo 1.0.8 (CRA/craco React frontend in /app/frontend, FastAPI monolith /app/backend/server.py).
Original repo notes: memory/PRD_original_1.0.8.md.

## Deviations from the original
- Fresh DB: seed creates ONLY `admin` (password from backend/.env ADMIN_INITIAL_PASSWORD). The original's `user`/`user123` and `JK1`/`jk1123` demo seeds were removed. Default products + 388 item SKUs still auto-seed (original behaviour).
- Login OTP emails go via Emergent managed email (backend/emailer.py, sender name "JK Products") instead of Gmail SMTP; recipient = backup settings send_to, else the user's email. OTP code is also logged server-side (original behaviour). Daily backup email still uses Gmail SMTP settings (unconfigured by default).
- AI chatbot uses EMERGENT_LLM_KEY (same as original).
- package.json gained `"dev": "craco start"` so supervisor's `yarn dev` runs CRA.

## Auth
POST /api/auth/login {email: email-or-username, password} → {token,user} or {otp_required, challenge_id}. Bearer token in localStorage `foms_token`. Roles admin/user with per-module page access + add/edit/delete permissions.
Routes: /login, dashboard, customers, products, orders, new order, dispatch, dispatch ledger, /reports/daily (Transport tab inside), ledgers, price lists, purchase center, admin users/settings (Backup & Restore).
