# Pong - Modern Edition

Satu game Pong, dua cara main:

## 📁 web-version/ — main langsung di browser

Tidak perlu install apa pun. Buka `index.html` dengan double-click,
langsung bisa main.

```
web-version/
├── index.html      # struktur halaman
├── css/style.css    # tampilan & styling
└── js/game.js      # seluruh logika game
```

## 📁 python-version/ — versi pygame-ce (untuk belajar)

Versi lengkap dengan OOP terpisah per class, dibuat untuk belajar
pemrograman game dari nol. Lihat `python-version/README.md` untuk
cara instalasi & menjalankan.

```
python-version/
├── assets/
├── src/
│   ├── main.py, game.py, paddle.py, ball.py,
│   │   ai.py, score.py, menu.py, settings.py, utils.py
├── gen_sounds.py
├── requirements.txt
└── README.md
```

## Kontrol (sama di kedua versi)

| Aksi       | Player 1 | Player 2 |
|------------|----------|----------|
| Atas       | W        | ↑        |
| Bawah      | S        | ↓        |
| Pause      | ESC      | ESC      |
| Konfirmasi | ENTER    | ENTER    |
