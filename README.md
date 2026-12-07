# Ümmî

Kur’an okumayı sıfırdan öğrenmek için mobil öncelikli, statik web uygulaması.

## Mimari
- Sunucu/backend, veritabanı veya API anahtarı gerektirmez.
- HTML, CSS ve JavaScript ile çalışır.
- İlerleme cihazdaki tarayıcının `localStorage` alanında saklanır.
- Service worker ile daha önce açılmış uygulama çevrimdışı kullanılabilir.
- GitHub Pages üzerinden yayınlanır.

## Yayınlama
1. Repository Settings → Pages bölümüne girin.
2. Build and deployment → Source alanında **GitHub Actions** seçin.
3. `.github/workflows/pages.yml` iş akışı `main` dalına gönderildiğinde otomatik yayın yapar.
4. Adres: https://fthlabz.github.io/ummi/

## Eğitim sırası
1. Bütün harfler ve Türkçe adları
2. Bütün harflerde üstün/esre/ötre (e/i/ü)
3. Harflerin başta, ortada ve sonda yazılışları
4. Uzatmalar (med)
5. İki üstün, iki esre, iki ötre (tenvin)
6. Birleştirmeler (terkip)
7. Cezm
8. Şedde ve devamındaki cüz konuları

Henüz tamamlanmamış dersler bilerek kilitlidir. İçerik, kullanıcının tarif ettiği cüz tertibine sadık kalınarak genişletilecektir.

## Geliştirme ilkesi
Eğitim sırası değiştirilmeyecek; alıştırmalar ders tertibinin yerine geçmeyecektir. İlerleme farklı cihazlar arasında otomatik eşitlenmez.
