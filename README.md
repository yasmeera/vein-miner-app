# VEIN Miner — Mini App

Telegram Mini App untuk bot **VEIN Miner** (token VEIN, TON). Tampilan meniru
LOOT/LootVault: tema gelap, saldo 4 desimal yang naik live, progress bar level,
3 metrik (Per jam / Per hari / Boost), kartu League, bottom nav 5 tab,
klaim 2 langkah.

## Cara kerja

- Halaman statis (`index.html`, tanpa backend, tanpa rahasia).
- State awal dibaca dari **query param URL** yang dikirim bot saat membuka
  Mini App (saldo, hasil mining, rate, level, energi, referral, dsb).
- Saldo mining naik live di halaman (tick JS per detik, dibatasi cap 8 jam).
- Aksi user (klaim, tap, check-in, misi) dikirim kembali ke bot lewat
  `Telegram.WebApp.sendData` sebagai JSON — bot memprosesnya sebagai pesan
  `web_app_data` dan membalas hasilnya di chat.
- Tap bersifat optimistis di layar (langsung +1) tapi **server yang
  berwenang**: bot menerapkan cooldown 1 detik + energi lewat logika
  `mining.py`/`db.py`; tampilan disinkronkan ulang setiap kali Mini App
  dibuka (bot selalu mengirim state terbaru di URL).

## File

- `index.html` — seluruh Mini App (HTML + CSS + JS sebaris).
- `README.md` — file ini.

## Hosting

GitHub Pages: https://yasmeera.github.io/vein-miner-app/

## Keamanan

Tidak ada token, kunci, atau rahasia apa pun di repo ini. Bot tidak pernah
mempercayai angka dari klien: jumlah klaim dihitung ulang server
(`mining.passive_accrued`), energi/cooldown dicek server.
