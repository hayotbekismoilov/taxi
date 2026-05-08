# WB TAXI HUMO — Telegram Bot + Admin Panel (Django + React TS)
**Texnik topshiriq (TZ)**  
Sana: **2026-05-08**  
Versiya: **v1.0 (draft → implementatsiya uchun tayyor)**

---

## 1) Kirish
### 1.1 Maqsad
Haydovchilarni (hamda brendlash xizmatiga ariza beruvchilarni) Telegram bot orqali ro‘yxatdan o‘tkazish, hujjat/foto va forma ma’lumotlarini yig‘ish, ularni:
- **Admin panel (web)** orqali ko‘rish, tekshirish, status berish,
- **Telegram kanal(lar)i**ga xabarnoma sifatida yuborish,
- **Promokod/referral** (“++”) tizimi bilan kuzatish
imkonini beruvchi kompleks tizim yaratish.

### 1.2 Loyiha tarkibi (modullar)
- **Telegram Bot (aiogram 3.x)**: user onboarding, ariza topshirish, status kuzatish.
- **Backend API (Django + DRF)**: biznes logika, DB, ruxsatlar, admin API.
- **Admin panel (React + TypeScript)**: arizalarni ko‘rish/filtrlash, status/izoh, promokod boshqaruvi, statistika.
- **Telegram notifications**: kanal(lar)ga yuborish (media bilan).
- (Ixtiyoriy, tavsiya) **Celery + Redis**: background job (kanalga yuborish, og‘ir media operatsiyalar).

### 1.3 Glossary
- **Ariza**: foydalanuvchi topshiradigan anketalar to‘plami (driver/branding).
- **Promokod**: referral yoki marketing kodi.
- **Referral “++”**: promokod egasiga +1 hisoblanadigan bonus.
- **FSM**: bot state machine (qadam-baqadam form).

---

## 2) Rol va huquqlar (RBAC)
### 2.1 Rollar
- **Driver (User)**: ro‘yxatdan o‘tish, ariza yuborish, statusni ko‘rish.
- **Admin (Operator)**: arizalarni ko‘rish, status berish, izoh yozish, promokod yaratish/boshqarish.
- **Superadmin**: adminlarni boshqarish, global sozlamalar, integratsiya sozlamalari.

### 2.2 Huquqlar matritsasi (minimal)
| Amal | User | Admin | Superadmin |
|---|---:|---:|---:|
| Botda ro‘yxatdan o‘tish | ✅ | ✅ | ✅ |
| Ariza topshirish | ✅ | ✅ | ✅ |
| Arizani ko‘rish (hammasi) | ❌ | ✅ | ✅ |
| Status o‘zgartirish | ❌ | ✅ | ✅ |
| Promokod yaratish | ❌ | ✅ | ✅ |
| Admin userlarni boshqarish | ❌ | ❌ | ✅ |
| Sozlamalar (kanal, storage) | ❌ | ❌ | ✅ |

---

## 3) Texnologiyalar va talablar
### 3.1 Backend
- **Python 3.12+**
- **Django 5.x**, **Django REST Framework**
- DB: **PostgreSQL**
- Auth: adminlar uchun **JWT (refresh rotation)** yoki **session (httpOnly cookie)** — implementatsiyada tanlanadi
- Media storage: dev — lokal; prod — **S3-compatible** (MinIO/AWS S3)

### 3.2 Bot
- **aiogram 3.x**
- FSM: **StatesGroup**
- Polling (MVP) → webhook (prod)

### 3.3 Frontend (Admin panel)
- **React 18+**
- **TypeScript (strict)**
- Router: React Router
- Data fetching: TanStack Query (tavsiya)
- UI: Tailwind yoki MUI (stack tanlanadi, TZ’da UI agnostik)

### 3.4 Observability (tavsiya)
- Structured logging (JSON)
- Sentry (ixtiyoriy)

---

## 4) Business qoidalar
### 4.1 Promokod va referral (“++”)
- Bot `/start` da so‘raydi: **“Promokod bormi?”** → `Ha / Yo‘q`
- **Yo‘q**: ro‘yxatdan o‘tish odatiy oqimda davom etadi.
- **Ha**: user promokod kiritadi:
  - valid bo‘lsa → ro‘yxatdan o‘tish davom etadi, **promokod egasiga +1 referral** yoziladi
  - invalid bo‘lsa → xato va qayta urinish

**Qoidalar (anti-abuse):**
- Har bir user ro‘yxatdan o‘tishda **faqat 1 marta** promokod bog‘lay oladi.
- Promokod:
  - `is_active` bo‘lishi shart,
  - `expires_at` o‘tmagan bo‘lishi shart (agar qo‘yilgan bo‘lsa),
  - `max_uses` limitdan oshmasligi shart (agar qo‘yilgan bo‘lsa).
- Referral “++” **faqat ro‘yxatdan o‘tish yakunlanganda** commit qilinadi (yarim yo‘lda qolsa — hisoblanmaydi).

### 4.2 Ariza turlari
- **Driver Application**: haydovchilik uchun ariza (12 qadamli hujjatlar).
- **Branding Application**: mashinani brendlash uchun ariza.

### 4.3 Statuslar
Umumiy statuslar:
- `NEW` — yangi tushgan
- `IN_REVIEW` — ko‘rib chiqilmoqda
- `APPROVED` — tasdiqlandi
- `REJECTED` — rad etildi
- `NEED_MORE_INFO` — qo‘shimcha ma’lumot kerak

---

## 5) Telegram Bot UX va algoritmlar
### 5.1 Bot menyu
`/start` dan keyin:
- 📝 Ulanish uchun Ariza
- 🎨 Brend Ariza
- (Qo‘shimcha) 📌 Arizam holati
- (Qo‘shimcha) ℹ️ Yordam / FAQ

### 5.2 Ro‘yxatdan o‘tish algoritmi (promokod bilan)
**Kirish**: `/start`  
**Chiqish**: `UserProfile` yaratiladi (ism, telefon, referral link), user “main menu”ga o‘tadi.

**Pseudocode:**
1. Agar user mavjud bo‘lsa → main menu.
2. Aks holda:
   - “Promokod bormi?” (Ha/Yo‘q)
   - Ha → promokod kiritish → validate → `pending_referral = promocode_id`
   - Yo‘q → `pending_referral = null`
   - Ism familiya → telefon contact
   - Transaction:
     - user yaratish
     - agar `pending_referral` bo‘lsa:
       - promocode.used_count += 1
       - promocode.owner.referral_count += 1 (yoki ReferralEvent yozish)
       - user.referred_by = promocode.owner

### 5.3 Driver arizasi algoritmi (12 qadam)
**Maqsad:** foydalanuvchidan hujjatlarning **original** fotolarini ketma-ket yig‘ish va arizani yakunlash.

**Qadamlar:**
1) Full name (agar ro‘yxatda yo‘q bo‘lsa)
2) Phone (contact)
3) Ogohlantirish + “Davom etish”
4) Passport front (photo)
5) Passport back (photo)
6) Driver license front (photo)
7) Driver license back (photo)
8) Tech passport front (photo)
9) Tech passport back (photo)
10) Selfie (photo)
11) License (photo)
12) Car photos 4 sides: front/back/left/right (4 photo ketma-ket)
13) Car plate (regex validatsiya)
14) Yakun: “Ariza qabul qilindi”

**Validatsiya:**
- Har qadamda faqat kerakli kontent tipi qabul qilinadi:
  - text / contact / photo
- Car photos: aynan **4 ta** rasm to‘planguncha keyingi bosqichga o‘tmaydi.
- Car plate: `^[0-9]{2}[A-Z][0-9]{3}[A-Z]{2}$` (misol: 01A123BC)  
  - (ixtiyoriy) yangi formatlar bo‘lsa regex kengaytiriladi.

---

## 6) Diagrammalar (Mermaid)
> Admin panelda ham, GitHub’da ham diagrammalar ko‘rinsin uchun Mermaid ishlatiladi.

### 6.1 Bot: `/start` → promokod → ro‘yxatdan o‘tish (Flowchart)
```mermaid
flowchart TD
  A[/start/] --> B{User mavjudmi?}
  B -- Ha --> M[Main menu]
  B -- Yo'q --> C{Promokod bormi?}
  C -- Yo'q --> D[Ism Familiya so'ra]
  C -- Ha --> E[Promokod kiritish]
  E --> F{Validmi?}
  F -- Yo'q --> E2[Error + qayta urinish]
  E2 --> E
  F -- Ha --> D
  D --> G[Telefon contact so'ra]
  G --> H[User yaratish]
  H --> I{Promokod tanlanganmidi?}
  I -- Ha --> J[Referral ++, used_count++]
  I -- Yo'q --> K[Referral yo'q]
  J --> M
  K --> M
```

### 6.2 Driver arizasi: FSM state diagram (State Machine)
```mermaid
stateDiagram-v2
  [*] --> MENU
  MENU --> DRIVER_START: "Ulanish uchun Ariza"
  DRIVER_START --> WARNING
  WARNING --> PASS_FRONT: "Davom etish"
  PASS_FRONT --> PASS_BACK
  PASS_BACK --> DL_FRONT
  DL_FRONT --> DL_BACK
  DL_BACK --> TECH_FRONT
  TECH_FRONT --> TECH_BACK
  TECH_BACK --> SELFIE
  SELFIE --> LICENSE
  LICENSE --> CAR_PHOTOS
  CAR_PHOTOS --> CAR_PLATE: 4 photo received
  CAR_PLATE --> SUBMITTED: plate valid
  SUBMITTED --> MENU
  CAR_PLATE --> CAR_PLATE: invalid plate (retry)
```

### 6.3 Telegram → Backend → Admin Panel (Sequence)
```mermaid
sequenceDiagram
  autonumber
  participant U as User (Telegram)
  participant B as Bot (aiogram)
  participant API as Django API
  participant DB as PostgreSQL
  participant CH as Telegram Channel
  participant A as Admin Panel (React)

  U->>B: /start + promo flow
  B->>API: POST /users/register
  API->>DB: INSERT user + referral events
  API-->>B: 201 OK

  U->>B: Driver application steps + photos
  B->>API: POST /applications (draft)
  API->>DB: INSERT application
  loop har bir hujjat/foto
    B->>API: POST /applications/{id}/documents
    API->>DB: INSERT document metadata
  end
  B->>API: POST /applications/{id}/submit
  API->>DB: status=NEW, submitted_at
  API->>CH: sendMessage/sendMediaGroup (async tavsiya)
  API-->>B: Submitted OK

  A->>API: GET /applications?status=NEW
  API->>DB: SELECT ...
  API-->>A: list
  A->>API: PATCH /applications/{id}/status
  API->>DB: UPDATE status + INSERT history
  API-->>A: OK
```

### 6.4 Ma’lumotlar modeli (ERD)
```mermaid
erDiagram
  USER ||--o{ APPLICATION : submits
  APPLICATION ||--o{ APPLICATION_DOCUMENT : has
  APPLICATION ||--o{ APPLICATION_STATUS_HISTORY : changes
  PROMOCODE ||--o{ PROMOCODE_USE : used_by
  USER ||--o{ PROMOCODE : owns

  USER {
    bigint id PK
    bigint telegram_id UK
    string username
    string full_name
    string phone
    bigint referred_by_user_id FK
    int referral_count
    datetime created_at
  }

  PROMOCODE {
    bigint id PK
    string code UK
    bigint owner_user_id FK
    bool is_active
    int max_uses
    int used_count
    datetime expires_at
    datetime created_at
  }

  PROMOCODE_USE {
    bigint id PK
    bigint promocode_id FK
    bigint used_user_id FK
    datetime used_at
  }

  APPLICATION {
    bigint id PK
    bigint user_id FK
    string type
    string status
    string car_plate
    json fields
    datetime submitted_at
    datetime created_at
    datetime updated_at
  }

  APPLICATION_DOCUMENT {
    bigint id PK
    bigint application_id FK
    string doc_type
    string storage_key
    string telegram_file_id
    datetime created_at
  }

  APPLICATION_STATUS_HISTORY {
    bigint id PK
    bigint application_id FK
    string old_status
    string new_status
    bigint admin_id FK
    string comment
    datetime created_at
  }
```

---

## 7) Admin Panel (React/TS) — funksional talablar
### 7.1 Sahifalar (Routes)
- `/login`
- `/applications`
- `/applications/:id`
- `/promocodes`
- `/promocodes/new`
- `/stats/referrals` (ixtiyoriy)
- `/settings` (faqat superadmin, ixtiyoriy)

### 7.2 Arizalar ro‘yxati
- Filtr: status, type, date range
- Search: full_name / phone / car_plate
- Sorting: submitted_at desc
- Badge: status
- Quick actions: “Open”, “Mark In Review”

### 7.3 Ariza detail
- User info (telegram_id, name, phone)
- All documents gallery (preview/download)
- Status change dropdown + comment
- History timeline
- (ixtiyoriy) “Request more info” (botga yuborish)

### 7.4 Promokodlar
- CRUD: create/activate/pause/expire
- Show: used_count, max_uses, expires_at
- Owner: user/admin
- (ixtiyoriy) QR/link generator

---

## 8) Backend API (Django REST) — endpointlar
> Endpoint nomlari taklif, implementatsiyada `/api/v1` versiyalanadi.

### 8.1 Auth (admin)
- `POST /api/v1/auth/login`
- `POST /api/v1/auth/refresh`
- `POST /api/v1/auth/logout`
- `GET  /api/v1/auth/me`

### 8.2 Users (bot)
- `POST /api/v1/bot/users/register`
- `GET  /api/v1/bot/users/me` (telegram_id orqali)

### 8.3 Applications
- `POST /api/v1/bot/applications` (draft create)
- `POST /api/v1/bot/applications/{id}/documents` (upload metadata)
- `POST /api/v1/bot/applications/{id}/submit`

- `GET  /api/v1/admin/applications`
- `GET  /api/v1/admin/applications/{id}`
- `PATCH /api/v1/admin/applications/{id}/status`

### 8.4 Promocodes (admin)
- `GET  /api/v1/admin/promocodes`
- `POST /api/v1/admin/promocodes`
- `PATCH /api/v1/admin/promocodes/{id}`

### 8.5 Stats (admin)
- `GET /api/v1/admin/stats/referrals` (leaderboard)

---

## 9) Telegram kanalga yuborish (notification contract)
### 9.1 Yangi ariza xabari (template)
**Sarlavha:** `📝 Yangi haydovchilik arizasi`  
**Maydonlar:**
- Full name
- Phone
- Telegram ID
- Sana/vaqt
- Promokod (agar bo‘lsa) + kimga “++”
- Ariza ID + admin panel link

**Media:**
- Hujjatlar alohida tartibda
- Mashina 4 tomon: `sendMediaGroup` (album)

### 9.2 Status o‘zgarganda
Ixtiyoriy ravishda log kanalga:
- “Application #ID status changed: NEW → IN_REVIEW (admin: X)”

---

## 10) Xavfsizlik va data-protection
- Secretlar: `.env` (gitga kirmaydi)
- Admin auth: rate limiting + strong password
- Media: prod’da private bucket + signed URL (yoki admin-only proxy)
- Audit trail: status history, promocode use log
- PII: telefon va passport rasmlari maxfiy, faqat adminlarga ko‘rsatiladi

---

## 11) Qo‘shimcha bo‘limlar (mukammallashtirish)
### 11.1 Bot UX
- “⬅️ Orqaga” va “❌ Bekor qilish”
- Draft saqlash: user qaytib davom ettiradi
- “📌 Arizam holati” bo‘limi

### 11.2 Operator workflow
- Arizani admin’ga biriktirish (assignee)
- “Qo‘shimcha hujjat so‘rash” (bot orqali qayta so‘rov)

### 11.3 Export/Import
- CSV/XLSX eksport (arizalar, promokodlar)

---

## 12) Qabul qilish mezonlari (Acceptance Criteria)
- `/start` promokod oqimi ishlaydi (`Ha/Yo‘q`, valid/invalid).
- Promokod ishlatilganda:
  - `PROMOCODE_USE` yozuvi paydo bo‘ladi,
  - owner referral “++” +1 bo‘ladi,
  - `used_count` oshadi,
  - user `referred_by_user_id` bog‘lanadi.
- Driver ariza 12+ qadam media yig‘ishi to‘liq ishlaydi, car photos aynan 4 ta bo‘lmaguncha o‘tmaydi.
- Ariza backendda saqlanadi va admin panelda ko‘rinadi (rasmlar bilan).
- Yangi ariza Telegram kanalga media bilan yuboriladi.
- Admin statusni o‘zgartira oladi, status tarixi saqlanadi.

---

## 13) Milestone (ish rejasi)
- **MVP-1**: Bot (register + driver application) + DB + kanalga yuborish + Django admin (oddiy).
- **MVP-2**: DRF API + React admin panel (applications + status history).
- **MVP-3**: Promokodlar + referral stats + branding application + signed media.

---

## 14) Risklar va cheklovlar
- Telegram media limitlari (album, file size) → fallback: link + storage.
- Hujjat “original vs screenshot” avtomatik aniqlash MVP’da yo‘q (admin flag bilan).
- Production’da media storage va signed URL sozlash talab etadi.

