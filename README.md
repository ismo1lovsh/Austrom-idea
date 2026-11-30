# Donishmand AI — ovozli huquqiy yordamchi

**Jamoa:** Austrom · Bojxona qo‘mitasi Bojxona instituti
**Yo‘nalish:** 2. Raqamli davlat, huquq va adolat
**Yutuq:** Lex Hackathon 2026 — 2-o‘rin

Donishmand AI — fuqarolar va kichik tadbirkorlar uchun sun’iy intellektli huquqiy yordamchi. Foydalanuvchi davlat organidan kelgan hujjatni (jarima, soliq xati, qaror) yoki shartnomani suratga oladi, savolini o‘zbek yoki rus tilida ovoz bilan beradi va 2 500 dan ortiq qonun moddasiga tayangan, **manbasi ko‘rsatilgan** sodda javob oladi.

**Demo:** [havola shu yerga qo‘yiladi] — kirish sahifasida «OneID orqali kirish (demo)» tugmasini bosing. Bepul serverda birinchi ochilish 1 daqiqagacha davom etishi mumkin.

## Imkoniyatlar

| Funksiya | Nima qiladi |
|---|---|
| Hujjatni tekshirish | Rasm yoki PDF’dan raqam, sana, summa va asos moddani o‘qiydi, kamchiliklarni qizil bilan belgilaydi |
| Ovozli savol-javob | O‘zbek (lotin/kirill) va rus tilida; har javob ostida «Asos»: modda va hujjat |
| Hisoblab ber | Davlat boji, sud va mediatsiya muddatlari, aliment (manbalari lex.uz bilan) |
| Ariza va shikoyat | Kerakli organni topadi, arizani Word formatida tayyorlaydi |
| Qo‘shimcha | Yangi qonun loyihalari, huquqiy savodxonlik darslari va testlari |

## Qanday ishlaydi

1. Savol qayta yoziladi va qonun bazasidan BM25 qidiruvi bilan 40 ta nomzod modda topiladi.
2. Claude eng mos moddalarni tanlaydi va faqat ularga tayanib javob yozadi — har iqtibos modda matnida tekshiriladi.
3. Hujjat rasmi Claude vision orqali tahlil qilinadi, topilgan ma’lumotlar bazadagi normalar bilan solishtiriladi.
4. Ovoz: VoiceLab (STT/TTS), zaxira — ElevenLabs va brauzer ovozi.

## Texnologiyalar

- **Backend:** Python, FastAPI, SQLite, python-docx
- **AI:** Anthropic Claude (tool-use, vision), o‘zimizning BM25 RAG
- **Frontend:** PWA (HTML/CSS/JS), Web Audio
- **Ma’lumot:** lex.uz’dagi kodekslar va qonunlar (2 500+ modda)

## O‘rnatish

```bash
git clone https://github.com/ismo1lovsh/Austrom-idea.git
cd Austrom-idea
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env    # ANTHROPIC_API_KEY va VOICELAB_API_KEY ni yozing
python backend/main.py  # http://127.0.0.1:8000
```

Kalitsiz ishga tushirilsa, ilova demo rejimida ishlaydi (namuna javoblar).

## Loyiha tuzilishi

```
backend/   main.py (API), rag.py (qidiruv), llm.py (Claude), voice.py, docgen.py, til.py
frontend/  index.html, app.js, i18n.js, style.css, sw.js
data/      qonun moddalari, stavkalar, darslar, tarjimalar
```

## Jamoa

- **Ismoilov Shohruhmirzo** — sardor, dasturchi · [@ismo1lovsh](https://t.me/ismo1lovsh)
- **Eshboyev Nursulton** — [@NursultonHusanovich](https://t.me/NursultonHusanovich)

> Donishmand AI yuristni almashtirmaydi: u qonunni tushuntiradi va manbani ko‘rsatadi. Murakkab ishlarda mutaxassisga murojaat qiling.
