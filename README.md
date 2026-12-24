# VetVaccine-Bot

Telegram tabanlı otomatik veteriner aşı takip sistemi. Veteriner kliniği personelinin sahip/hayvan kaydı oluşturmasını, aşı kaydı tutmasını, sonraki doz tarihini hesaplamasını ve Telegram üzerinden otomatik hatırlatma göndermesini sağlar.

## Teknoloji
- Node.js 22.5+
- Express
- React + Vite
- SQLite (node:sqlite)
- Telegram Bot API (Long Polling ve sendMessage)
- node-cron

## Kurulum
1. Node.js 22.5 veya üzerini yükleyin.
2. Proje klasöründe `npm ci` çalıştırın.
3. `.env.example` dosyasını `.env` olarak kopyalayın ve kendi değerlerinizi girin:
   ```env
   BOT_TOKEN=YOUR_TELEGRAM_BOT_TOKEN
   ADMIN_PASSWORD=CHOOSE_A_STRONG_PASSWORD
   SESSION_SECRET=USE_A_LONG_RANDOM_SECRET
   ```
4. Geliştirme için `npm run dev` komutunu çalıştırın.
5. Üretim için `npm run build` ardından `npm start` komutlarını çalıştırın.

Geliştirme arayüzü http://localhost:5173, API http://localhost:3001 adresindedir.

## Testler
`npm test`

## Güvenlik
Gerçek `.env`, Telegram bot token'ı, personel şifresi ve yerel veritabanı depoya eklenmemelidir. `.env.example` yalnızca boş örnek değişkenleri içerir. Yerel veritabanı ilk çalıştırmada oluşturulur.

## Proje kapsamı
E-posta yedek bildirimi (FR-09) bu dönem prototipinin dışındadır.
