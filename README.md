# Tarjimon — Til tarjima vositasi

Bitta `index.html` fayl — HTML/CSS/JS barchasi ichida, hech qanday build kerak emas.

## API ulash

`index.html` ichida `translateText()` funksiyasini toping (script bo'limining boshida). U yerda 3 xil API uchun tayyor misol bor (izohda / comment holida):

1. **LibreTranslate** — bepul, o'z serveringizda ham ishlaydi
2. **Google Cloud Translation API**
3. **Microsoft Translator API**

Kerakli variantning izohini oching, `YOUR_API_KEY` (va kerak bo'lsa region) ni o'zingiznikiga almashtiring, so'ng eng pastdagi DEMO qismini o'chirib tashlang:

```js
// ---- DEMO REJIM (API ulanmaguncha) ----
await new Promise(r => setTimeout(r, 600));
throw new Error("DEMO_MODE");
```

## Sahifa tili (EN / UZ / KO)

Yuqori o'ng burchakdagi **EN / UZ / 한국어** tugmalari orqali sahifaning barcha matnlari (sarlavha, tugmalar, izohlar) shu 3 tilga almashadi. Yangi matn qo'shsangiz, `uiStrings` obyektiga (script bo'limida) har uch til uchun tarjimasini qo'shishni unutmang.

## Dasturchi rasmi

Sahifa pastida "Tojiboev Ikromjon" ismi va emaili bilan bitta rasm joyi bor. Rasm ko'rinishi uchun:

1. O'z rasmingizni `developer.jpg` deb nomlang (kvadratga yaqin, masalan 300x300px bo'lsa yaxshi ko'rinadi).
2. Uni `index.html` bilan bir xil papkaga (repo ildiziga) qo'ying.
3. Deploy qilganingizda rasm avtomatik chiqadi. Agar fayl topilmasa, o'rniga "TI" harflari bilan doira ko'rsatiladi — sayt buzilmaydi.

Boshqa nom bilan yuklamoqchi bo'lsangiz, `index.html` ichida `src="developer.jpg"` qatorini o'z fayl nomingizga almashtiring.

## GitHub orqali deploy (GitHub Pages)

1. Yangi repository yarating, `index.html` ni yuklang.
2. Repo **Settings → Pages** ga o'ting.
3. Source: **Deploy from a branch**, branch: `main`, folder: `/root`.
4. Bir necha daqiqadan so'ng `https://username.github.io/repo-nomi/` manzilida ishlaydi.

Eslatma: agar API kalitingiz maxfiy bo'lsa, uni to'g'ridan-to'g'ri frontendga yozmang — chunki u ochiq repo bo'lsa hammaga ko'rinadi. Bunday holda oddiy backend proxy (masalan, Cloudflare Worker yoki kichik Node/Express server) orqali kalitni yashiring va frontend shu proxyga so'rov yuborsin.
