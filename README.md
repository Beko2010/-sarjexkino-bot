# SARJEX KINO BOT

Telegram kino bot loyihasi.

## Fayllar
- `sarjex.py` — bot kodi
- `requirements.txt` — Python kutubxonasi
- `Procfile` — worker ishga tushirish buyrug'i
- `.gitignore` — maxfiy va vaqtinchalik fayllarni GitHub'ga yuklamaslik

## Muhim sozlamalar
1. BotFather orqali avval oshkor bo'lgan tokenni bekor qiling va yangi token oling.
2. Hosting panelida `BOT_TOKEN` nomli Environment Variable yarating va yangi tokenni qiymat sifatida kiriting.
3. `sarjex.py` ichidagi `ADMIN_IDS` ro'yxatiga kerakli adminlarning raqamli Telegram ID raqamlarini kiriting.

Tokenni GitHub kodiga yozmang.

## Lokal ishga tushirish
```bash
pip install -r requirements.txt
```

Linux/macOS:
```bash
export BOT_TOKEN='YANGI_BOT_TOKEN'
python sarjex.py
```

Windows PowerShell:
```powershell
$env:BOT_TOKEN='YANGI_BOT_TOKEN'
python sarjex.py
```

Hostingda `Procfile` worker jarayonini `python sarjex.py` buyrug'i bilan ishga tushiradi.
GitHub o'zi botni 24/7 ishlatmaydi; alohida worker hosting kerak.
