# Iron Legion

Tarayıcıda oynanan, piksel sanatı tarzında taktiksel bir savaş oyunu. Lejyonunun komutanısın: kılıcınla ön safta savaş, askerlerine emir ver, mancınıkları yık ve kalenin bayrağını ele geçir.

**Oyna:** https://savukbatu9-svg.github.io/iron-legion/

Telefona uygulama gibi kurulabilir (PWA) ve kurulduktan sonra çevrimdışı da çalışır.

## Özellikler

- 10 bölge, 9 boss ve boss tanıtım ekranı (Buz Jarlı, Altın Han, Yeniçeri Ağası, Hain İmparator dahil)
- Boss yetenekleri: ok yağmuru, takviye çağırma, ateş, buz depremi, atlı akını, demir kalkan, gölge; final bossu hepsini sırayla kullanır
- Bombacı ve iri (brute) düşman birlikleri, bölgeye özel hava durumu ve zemin renkleri
- Kılıçlı, mızraklı, okçu, süvari, kalkanlı, şifacı ve suikastçı birimleri, karşı birim sistemi
- Takip / savun / hücum emirleri ve 4 diziliş
- Komutan yetenekleri: nara, atılma, darbe
- 7 millet, komutan özelleştirme, pazar, asker yükseltmeleri, kalıcı kaptanlar
- Başarımlar, en iyi süre kaydı, 3 zorluk seviyesi
- Tüm grafikler ve sesler kodla üretilir (harici görsel veya ses dosyası yok)

## Kontroller

| Tuş | İşlev |
|---|---|
| WASD / ok tuşları | Hareket |
| Shift | Koş |
| Boşluk / sol tık | Kılıç |
| 1 · 2 · 3 | Takip · Savun · Hücum |
| F | Diziliş değiştir |
| Q | Nara |
| E | Atılma (hasar almaz) |
| R | Darbe |
| Esc / P | Duraklat |

Dokunmatik ekranlarda sanal çubuk ve ekran butonları kullanılır.

## Geliştirme

Oyun tek bir `index.html` dosyasıdır. Yerelde denemek için:

```bash
python3 -m http.server 8000
# http://localhost:8000 adresini aç
```

Yeni sürüm yayınlarken `sw.js` içindeki `VERSION` değerini artır, böylece oyuncuların tarayıcısındaki eski önbellek silinir.

Planlanan geliştirmeler için [IYILESTIRMELER.md](IYILESTIRMELER.md) dosyasına bak.
