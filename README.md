# GEF_system

GEF_system — benzin, metan, propan va elektr stansiyalarini topish uchun Django
veb ilovasi. HTML, CSS, JavaScript va Python manba kodlari alohida fayllarga
ajratilgan. Ushbu papkani GitHub repository sifatida ishlatishingiz mumkin.

## Fayllar

| Fayl yoki papka | Vazifasi |
| --- | --- |
| `app.py` | Django backend: sozlamalar, modellar, API, autentifikatsiya, migratsiyalar, admin buyruqlari va testlar |
| `templates/index.html` | Saytning HTML tuzilishi |
| `static/css/style.css` | Dizayn, yorug‘/qorong‘i tema va telefon uchun moslashuv |
| `static/js/app.js` | Xarita, navigatsiya, interfeys, UZ/RU/EN matnlari va API bilan ishlash |
| `static/vendor/leaflet/` | Leaflet 1.9.4, xarita kutubxonasi va uning litsenziyasi |
| `requirements.txt` | Python kutubxonalari |
| `.env.example` | Maxfiy kalitlarsiz sozlamalar namunasi |
| `.gitignore` | GitHubga yuborilmaydigan ma’lumotlar ro‘yxati |

## Ishga tushirish

Python **3.10 yoki yangi versiya** kerak. ZIPni oching va terminalda `app.py`
joylashgan `GEF_system` papkasiga kiring.

Linux yoki macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
python3 app.py --demo --port 8011
```

Windows PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe app.py --demo --port 8011
```

Brauzerda **http://127.0.0.1:8011** ni oching. Standart lokal port **8011**;
8010-portda ishlayotgan eski saytga ta’sir qilmaydi. Boshqa port kerak bo‘lsa,
`--port` bilan belgilang. Serverni `Ctrl+C` bilan to‘xtatasiz.

`--demo` belgilangan namuna stansiyalarini qo‘shadi. Ularning narxlari va
manzillari haqiqiy ma’lumot emas. Admin orqali tekshirilgan stansiyalarni
qo‘shishingiz mumkin. Namunalar kerak bo‘lmasa `python3 app.py --port 8011`
buyrug‘ini ishlating.

HTMLni alohida ochish o‘rniga yuqoridagi Python serverini ishlating: login,
stansiyalar, sevimlilar va boshqa ma’lumotlar backend orqali saqlanadi. Leaflet
ZIP ichiga qo‘shilgan; xarita plitkalari, manzil qidiruvi va yo‘l marshrutlari
uchun internet kerak.

## Administrator va ma’lumotlar

Server ishlab turganda yangi terminal ochib, shu virtual muhit bilan:

```bash
python3 app.py createadmin
```

Hisob nomi va parolni terminalda o‘zingiz tanlaysiz. Tiklash kodini saqlang.
Saytdagi **Profil** sahifasida shu hisobga kiring va **Administrator** tugmasini
bosing. Windowsda yuqoridagi buyruqlarda `python3` o‘rniga
`.\.venv\Scripts\python.exe` ishlatishingiz mumkin.

Database va development server kaliti birinchi ishga tushishda `GEF_data/`
ichida yaratiladi. Ilovani qayta ochganda ma’lumotlar saqlanadi. Bu papkani
zaxiralang, GitHubga push qilmang.

Oldingi `GEF_system.py` bilan ishlagan ma’lumotlaringizni davom ettirish uchun
eski `GEF_data` papkasidan foydalaning: uni yangi loyiha ichiga ko‘chiring yoki
`.env` faylida `GEF_DATA_DIR`ga eski papkaning to‘liq yo‘lini yozing. Eski serverni
to‘xtatib, avval papka nusxasini saqlang. Database tuzilishi va migratsiya nomi
oldingi versiya bilan bir xil qolgan.

## Sozlamalar

Majburiy sozlama kiritmasdan development rejimida ishlatish mumkin. O‘zgartirish
kerak bo‘lsa `.env.example`dan `.env` nusxasini yarating:

```bash
cp .env.example .env
```

PowerShellda: `Copy-Item .env.example .env`.

`app.py` `.env`ni avtomatik o‘qiydi. Terminalda belgilangan qiymatlar ustunlik
qiladi. API kalitlarini `app.js` yoki HTMLga yozmang.

| Sozlama | Vazifasi |
| --- | --- |
| `GEF_DATA_DIR` | Database va development kaliti saqlanadigan papka; to‘liq yo‘l tavsiya etiladi |
| `GEF_PRODUCTION` | `1` bo‘lsa HTTPS va production cookie himoyalari yoqiladi |
| `GEF_SECRET_KEY` | Production uchun kamida 40 belgili maxfiy kalit |
| `GEF_ALLOWED_HOSTS` | Vergul bilan ajratilgan ruxsat etilgan domenlar |
| `GEF_CSRF_ORIGINS` | Masalan `https://gef.example.com` |
| `DATABASE_URL` | Bo‘sh bo‘lsa SQLite; PostgreSQL manzili ham qo‘llanadi |
| `GEF_CACHE_URL` | Bir necha worker uchun umumiy Redis keshi |
| `GEF_AI_URL`, `GEF_AI_KEY`, `GEF_AI_MODEL` | Ixtiyoriy AI provayderi; kalitsiz mahalliy yordamchi ishlaydi |
| `GEF_ROUTER_URL`, `GEF_GEOCODER_URL`, `GEF_CONTACT` | Yo‘l, manzil qidiruvi va provayder bilan aloqa sozlamalari |
| `GEF_TILE_LIGHT`, `GEF_TILE_DARK`, `GEF_TILE_ATTRIBUTION` | Xarita plitkalari va provayder attribution matni |

## AI camera queue integration

The local GEF AI laptop can publish queue readings to this cloud application
without a browser login. The camera endpoint is machine-to-machine and is
disabled until `GEF_CAMERA_API_KEY` is set to a random secret of at least
32 characters in the Railway environment.

- Endpoint: `POST /api/ai/queue`
- Header: `X-GEF-Camera-Key: <GEF_CAMERA_API_KEY>`
- Transport: HTTPS only in production.
- Body: JSON; images and video are not uploaded.

Example body (the server calculates `status`; clients send only the measured
car count):

```json
{
  "station_id": 12,
  "camera_id": "hicamera_01",
  "category": "fuel",
  "cars": 6,
  "captured_at": "2026-12-12T13:40:00+05:00"
}
```

The station must exist and have a product in the submitted category.
`station_id` is the numeric ID returned by `GET /api/stations?category=fuel`.
The `camera_id` should be a stable identifier for the laptop camera. The
timestamp must include a timezone.

Queue status thresholds are calculated server-side:

- `0–3` cars: `green`
- `4–6` cars: `yellow`
- `7+` cars: `red`

The latest reading is stored in the database and included in station/map API
responses. Public map markers and station cards use the current category's
queue status. By default, readings older than 75 seconds are treated as
`unknown` and are no longer shown as current. Change this with
`GEF_QUEUE_FRESH_SECONDS` (minimum 30 seconds).

Configure Railway variables:

```text
GEF_CAMERA_API_KEY=<same random secret as the laptop>
GEF_QUEUE_FRESH_SECONDS=75
```

Generate the key locally with:

```bash
python3 -c "import secrets; print(secrets.token_urlsafe(32))"
```

Do not commit the secret, put it in frontend JavaScript, or send it over
plain HTTP. The laptop should capture and analyze a frame locally every
20 seconds, then send only the JSON reading to this endpoint.


## GitHubga push qilish

GitHubda yangi **bo‘sh repository** yarating. Quyidagi buyruqlarni `app.py`
joylashgan papkada bajaring. `USERNAME` va `REPOSITORY`ni o‘zingizning hisob va
repository nomingizga almashtiring:

```bash
git init
git add .
git status
git commit -m "Add GEF_system source files"
git branch -M main
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
```

`.gitignore` `.env`, `GEF_data/`, virtual muhit va database fayllarini chetlab
o‘tadi. `git status`da HTML, CSS, JS, Python va kerakli sozlama fayllari ko‘rinadi.
ZIPning o‘zini emas, **ochilgan loyiha ichidagi fayllarni** push qiling.

GitHub kodni saqlaydi. [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)
statik HTML/CSS/JSni joylashtiradi; Django backendini ishga tushirish uchun
Pythonni qo‘llaydigan hosting yoki server kerak.

## Testlar

```bash
python3 app.py test
```

Testlar mustaqil xotira databaseida bajariladi. Ro‘yxatdan o‘tish, profil,
parol tiklash, admin, stansiyalar, sevimlilar, tashrif/rating, AI javoblari,
avatar va ajratilgan frontend fayllari tekshiriladi.
## Railway orqali deploy qilish

Loyiha Railway uchun to‘liq sozlangan (`railway.json`, `Procfile`, `start.sh`, `nixpacks.toml`).

1. GitHubga barcha o‘zgarishlarni push qiling:
   ```bash
   git add .
   git commit -m "Configure Railway & Vercel deployment"
   git push origin main
   ```
2. [Railway.app](https://railway.app) ga kiring:
   - **New Project** -> **Deploy from GitHub repo** -> `GEF_system` reposini tanlang.
3. **Sayt havolasini olish (Domain yaratish)**:
   - Railway servisga standart bo‘yicha avtomatik ommaviy domen bermaydi, shuning uchun havola ko‘rinmaydi.
   - Railway panelida servisingiz (`GEF_system`) ustiga bosing -> **Settings** bo‘limiga o‘ting.
   - **Networking** bo‘limida **Generate Domain** tugmasini bosing.
   - Shu zahoti `...up.railway.app` havolasi yaratiladi va sayt ochiladi.
4. **Administrator va sozlamalar (Variables)** (ixtiyoriy):
   - `GEF_ADMIN_USER` va `GEF_ADMIN_PASSWORD`: agar kiritilsa, admin hisobi avtomatik yaratiladi.
   - `DATABASE_URL`: PostgreSQL qo‘shilsa (Railway -> New -> Database -> PostgreSQL), Railway uni avtomatik bog‘laydi. Belgilanmasa SQLite ishlaydi.

## Vercel orqali deploy qilish

Loyiha Vercel serverless muhiti uchun ham moslashtirilgan (`vercel.json`).

1. GitHub reposini [Vercel.com](https://vercel.com) ga import qiling:
   - **Add New Project** -> `GEF_system`ni tanlang -> **Deploy**.
2. Vercelda fayllar tizimi serverless bo‘lgani uchun ma’lumotlar vaqtinchalik saqlanadi. Doimiy ma’lumotlar uchun tashqi PostgreSQL (masalan Neon yoki Supabase) ulab, Vercel **Environment Variables** ga `DATABASE_URL` qo‘shish tavsiya etiladi.

## Production server

Linux serverda Gunicorn o‘rnating:

```bash
python3 -m pip install gunicorn
```

`.env`da `GEF_PRODUCTION=1`, `GEF_SECRET_KEY`, haqiqiy `GEF_ALLOWED_HOSTS` va
`GEF_CSRF_ORIGINS`ni belgilang. PostgreSQL kerak bo‘lsa
`python3 -m pip install "psycopg[binary]>=3.2,<4"`, Redis kerak bo‘lsa
`python3 -m pip install redis` bilan tegishli kutubxonani qo‘shing.

```bash
python3 app.py migrate
gunicorn app:application --bind 127.0.0.1:8010 --workers 1
```

Oldiga HTTPS reverse proxy qo‘ying. O‘zingiz boshqaradigan proxy HTTPS
so‘rovlarni uzatsa `GEF_TRUST_PROXY=1` ni yoqing. Bir necha worker uchun umumiy
Redis keshi va productionga mos database sozlang. Backend statik fayllarni ham
beradi; reverse proxy orqali `/static/`ni `static/` papkasidan berish ham mumkin.

GPS HTTPS yoki localhostda ishlaydi. Yo‘l bo‘ylab kuzatish brauzer ochiq va
faol bo‘lganda ishlaydi; brauzer fon rejimida kuzatishni to‘xtatishi mumkin.
Qo‘lda boshlanish nuqtasi faqat marshrut uchun; tashrif va rating GPS bilan
tasdiqlanadi. Testdagi GPS simulyatsiyasi haqiqiy qurilmada haydash sinovi emas.
Ommaviy xarita/routing/geocoding provayderlari siyosati va trafik cheklovlariga
hostingga chiqishda rioya qiling.

## Uchinchi tomon kodi

`static/vendor/leaflet/` ichida Leaflet **1.9.4** saqlangan. Uning BSD-2-Clause
litsenziyasi shu papkadagi `LICENSE` faylida. Kutubxona litsenziyasini saqlang.
