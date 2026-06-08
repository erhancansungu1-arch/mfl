# MFL — Mood, Focus, League

Öğrencilerin duygu durumuna göre ders çalışmasını takip eden, oyunlaştırılmış motivasyon platformu.

## Özellikler

- **Giriş / Kayıt** — Öğrenci (5-8. sınıf) ve öğretmen rolü ile kayıt
- **Sınıfa Göre Dersler** — 5, 6, 7, 8. sınıf dersleri otomatik gelir
- **Sayaç (YPT)** — Mood seçimi + tam ekran odaklanma modu
- **Takvim** — Sınav, ödev, deneme ekleme + Off Day butonu
- **AI Asistan** — 7 farklı AI ile ders sohbeti (Matematik, Türkçe, Fen...)
- **Öğretmen Kodu** — Öğretmen kodu paylaşır, öğrenci girer, istatistikler görünür
- **Klan** — Klan ara, katıl, kur + canlı sohbet
- **Lig** — Şampiyonlar / Avrupa / Konferans Ligi sıralaması

## Kurulum

1. `index.html` dosyasına çift tıklayın
2. Kayıt olun veya giriş yapın
3. Veriler tarayıcıda `localStorage` ile saklanır

## GitHub Pages ile Yayınlama

1. GitHub'da yeni repo oluşturun
2. Tüm dosyaları push edin
3. Settings → Pages → Source: `main` branch
4. Site `https://kullaniciadi.github.io/mfl/` adresinde yayınlanır

## Dosya Yapısı

```
mfl/
├── index.html       Giriş / Kayıt (5-8. sınıf seçimi)
├── ogrenci.html     Ana sayfa + sayaç + öğretmen kodu
├── takvim.html      Takvim + Off Day + etkinlik ekleme
├── ai.html          AI asistan sohbeti
├── ogretmen.html    Öğretmen paneli + paylaşım kodu
├── klan.html        Klan ara/katıl/kur + sohbet
├── lig.html         Lig sıralaması
├── css/style.css
└── js/app.js
```

## Teknoloji

Saf HTML, CSS ve JavaScript. Backend gerektirmez.
