# Pul Hisobi

Kunlik kirim va chiqimlarni, qolgan pulni va oy oxirigacha yig'ish
maqsadini hisoblaydigan oddiy ilova (o'zbek tilida).

## Nima qiladi

- Kunlik kirim / chiqim yozish (kategoriya, izoh, sana bilan)
- Qolgan pul va bugungi kirim/chiqim
- Oy oxirigacha maqsad: qancha yig'ilgani, yana qancha ishlash
  kerakligi va kuniga o'rtacha qancha topish kerakligi
- Oy bo'yicha kirim / chiqim / qoldiq
- Pul nimaga ketgani (foizlari bilan)
- Yozuvlar tarixi, o'chirish
- Telefonda o'z ikonasi bilan ilovadek ochiladi, internetsiz ham ishlaydi
- Zaxira nusxa: yozuvlarni fayl qilib yuklab olish va tiklash

Ma'lumotlar telefonning o'zida saqlanadi (localStorage).

## GitHubga qo'yish

1. github.com da yangi repository oching, nomi: `pul-hisobi`
2. Shu papkadagi **hamma** faylni yuklang (`index.html`, `README.md`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`) — ikona va internetsiz ishlash shularga bog'liq
3. Repository → **Settings → Pages** → Branch: `main` → **Save**
4. Bir necha daqiqadan keyin ilova shu manzilda ochiladi:
   `https://<github-username>.github.io/pul-hisobi/`

## iPhonega ilova kabi o'rnatish

1. Yuqoridagi manzilni iPhoneda **Safari**da oching
2. Pastdagi **Ulashish** (kvadrat va strelka) tugmasini bosing
3. **"Bosh ekranga qo'shish"** (Add to Home Screen) ni tanlang
4. Endi bosh ekranda "Pul Hisobi" ikonasi chiqadi va ilovadek ochiladi

## Keyingi qadam (haqiqiy iOS ilova)

Haqiqiy App Store ilovasi uchun Apple Developer hisobi ($99/yil)
kerak. Kodni React Native (Expo) ga ko'chirish mumkin — shu dizayn
va hisoblash mantig'i tayyor turibdi.
