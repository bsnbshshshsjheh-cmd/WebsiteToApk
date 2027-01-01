# WebForge Telegram Bot — Pterodactyl

## Egg
Pilih **#19 Skylow Node.js Generic**. Upload seluruh isi folder ini ke server (atau unggah ZIP lalu ekstrak jika panel mendukungnya).

## Startup
Startup command: `npm start` (ikuti format startup egg). Jalankan `npm install` di console.

## Environment Variables
Wajib: `BOT_TOKEN`, `VERCEL_TOKEN`, `GITHUB_TOKEN`, `GITHUB_OWNER`, `GITHUB_REPO`. Opsional: `GITHUB_WORKFLOW=build-apk.yml`, `VERCEL_TEAM_ID`.

Buat bot via @BotFather. Buat Vercel token di https://vercel.com/account/tokens. Buat GitHub token dengan akses Actions: write dan Contents: read pada repo yang menyimpan workflow.

## GitHub
Upload folder `.github/workflows/build-apk.yml` ke repo GitHub yang sama dengan bot. Aktifkan Actions. Pastikan branch utama bernama `main`; jika berbeda, ubah `ref:'main'` di `bot.js`.

## Menu
`/start` → Hosting Website atau Buat APK. Hosting menerima HTML atau ZIP berisi `index.html` di root. APK: kirim URL HTTPS lalu pilih warna ikon. Nama APK diambil dari domain.

Catatan: ZIP hosting saat ini hanya mendukung file di root ZIP, bukan subfolder. APK berupa debug build. Bot perlu berjalan terus di panel. Jangan unggah token ke GitHub.
