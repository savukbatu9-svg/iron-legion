# Iron Legion – Geliştirme Listesi

Bu belge, Iron Legion'un kod ve oynanış incelemesinden çıkan geliştirme önerilerini içerir. Maddeleri tamamladıkça kutucukları işaretleyebilirsin (`[ ]` → `[x]`).

**Öncelik etiketleri:** **[ACİL]** önce yapılmalı · **[ÖNEMLİ]** kısa vadede · **[İYİ OLUR]** zaman buldukça

Hazırlanma tarihi: 11 Aralık 2026 · Son güncelleme: 11 Aralık 2026 (10 bölge ve yeni boss yetenekleri)

---

## 1. Teknik ve PWA

- [x] **[ACİL]** Service worker'ı kaydet: `index.html` içine `navigator.serviceWorker.register('sw.js')` ekle. Şu an `sw.js` hiç çalışmıyor, oyun çevrimdışı açılmıyor.
- [x] **[ACİL]** `sw.js` içindeki sabit `iron-legion-pwa-v1` önbellek adını her sürümde değiştir ya da `index.html` için önce ağdan getiren bir strateji kullan. Aksi halde güncellemeler oyunculara ulaşmaz.
- [x] **[ACİL]** `manifest.json` ile `manifest.webmanifest` dosyalarından birini sil. İkisi farklı ayarlar içeriyor.
- [x] **[ACİL]** İkonları tek klasörde topla. `icon-maskable-512.png` kök dizinde aranıyor ama orada yok.
- [x] **[ACİL]** Kök dizindeki 423 KB'lık `icon-512.png` dosyasını küçült ya da kaldır (`icons/` içindeki sürüm 9 KB).
- [x] **[ÖNEMLİ]** `<head>` bölümünü düzelt:
  - [x] Beyaz arka plan ayarlayan ilk `<style>` bloğunu sil.
  - [x] `<title>` ve `meta` etiketlerini `<head>` içine taşı.
  - [x] `charset=utf8` yazımını `utf-8` yap.
  - [x] `claude:search` meta etiketini kaldır.
- [x] **[ÖNEMLİ]** `<html lang="tr">` ekle.
- [x] **[İYİ OLUR]** Paylaşım önizlemesi için Open Graph etiketleri (`og:title`, `og:image`) ekle.
- [ ] **[İYİ OLUR]** GitHub Pages ile otomatik yayına alma ayarla.

## 2. Kod yapısı

- [ ] **[ÖNEMLİ]** 169 KB'lık tek dosyayı modüllere böl: `units`, `ai`, `render`, `ui`, `audio`, `levels`, `save`.
- [ ] **[ÖNEMLİ]** Vite gibi bir derleme aracı ekle. Kodu okunur yaz, küçültmeyi derleme aracı yapsın.
- [ ] **[ÖNEMLİ]** `p`, `g`, `F`, `IL` gibi tek harfli değişkenlere anlamlı isimler ver.
- [x] **[ÖNEMLİ]** İki kez tanımlanmış fonksiyonları ve tekrarlanan `onclick` atamalarını temizle (`buildLvs`, `drawSoldier`).
- [x] **[İYİ OLUR]** Oklardaki `cry>0?1:1` gibi işe yaramayan ifadeleri temizle.
- [x] **[İYİ OLUR]** Yetenekleri `sort(()=>Math.random()-.5)` yerine Fisher-Yates algoritmasıyla karıştır.
- [ ] **[İYİ OLUR]** Bölüm verilerini (`LEVELS`) ayrı bir JSON dosyasına taşı.
- [ ] **[İYİ OLUR]** Kayıt verisine sürüm numarası ekle. Kayıt formatı değişirse eski kayıtlar yeni formata çevrilebilsin.
- [ ] **[İYİ OLUR]** Sabit değerleri (hasar, hız, maliyet) tek bir ayar dosyasında topla.
- [ ] **[İYİ OLUR]** Savaş hesapları için birim testleri yaz (karşı birim çarpanı, kalkan, hasar).

## 3. Performans

- [ ] **[İYİ OLUR]** Birim çakışma hesabı tüm birim çiftlerini karşılaştırıyor. Büyük savaşlar için ızgara tabanlı yaklaşıma geç.
- [ ] **[İYİ OLUR]** `hud()` her 0,12 saniyede DOM'u güncelliyor. Sadece değer değiştiğinde yaz.
- [ ] **[İYİ OLUR]** Ok ve parçacık gibi sık oluşturulan nesneler için nesne havuzu (object pool) kullan.
- [ ] **[İYİ OLUR]** Düşük seviyeli telefonlar için parçacık ve hava efektlerini kısma ayarı ekle.

## 4. Arayüz ve kontroller

- [x] **[ACİL]** Emir ve asker alma butonlarının yazıları gizli (`.cmd,.rec{font-size:0}`). Yazıları geri getir ya da üzerine gelince açıklama çıkar.
- [x] **[ÖNEMLİ]** "KOMUTAN · KOMUTAN" tekrarını düzelt.
- [ ] **[ÖNEMLİ]** Kayıp ekranında güncel olmayan "2 mancınık" sayacını gizle.
- [x] **[ÖNEMLİ]** Mancınık atışının düşeceği yeri önceden yerde işaretle.
- [ ] **[ÖNEMLİ]** Nara ve atılma butonlarına bekleme süresini gösteren dairesel sayaç ekle.
- [ ] **[ÖNEMLİ]** Mobilde nara, atılma ve emir butonlarını başparmakla kolay ulaşılacak şekilde büyüt.
- [ ] **[İYİ OLUR]** Tuş atamalarını değiştirme imkânı sun.
- [ ] **[İYİ OLUR]** Gamepad desteği ekle (Gamepad API).
- [ ] **[İYİ OLUR]** Mini haritayı büyütme seçeneği ekle.
- [ ] **[İYİ OLUR]** Ses seviyesi için kaydırıcı ekle.

## 5. Oynanış ve denge

- [x] **[ACİL]** İlk bölüm çok zor, komutan yaklaşık 10 saniyede ölebiliyor. Düşman sayısını azalt ya da mancınıkları başta pasif yap.
- [x] **[ÖNEMLİ]** Düşmanlar ve mancınıklar komutanı fazla hedefliyor. Hedef seçimini askerlere de dağıt.
- [ ] **[ÖNEMLİ]** Bayrak alırken askerler de katkı sağlasın (bölgedeki her asker hızlandırsın).
- [ ] **[ÖNEMLİ]** Moral düşükken ekranda net bir uyarı göster.
- [ ] **[ÖNEMLİ]** "Savun" emri için oyuncu hedef nokta seçebilsin.
- [x] **[ÖNEMLİ]** Kodda olan zorluk ayarını (`meta.diff`) menüye ekle.
- [ ] **[İYİ OLUR]** Seviye atlama yeteneklerini çeşitlendir (okçu menzili, süvari hızı gibi asker odaklı yetenekler).
- [ ] **[İYİ OLUR]** Ekonomiyi gözden geçir: kendiliğinden gelen altın dakikada ~19, öldürme başına 6. Asker almak geç kalıyor.
- [ ] **[İYİ OLUR]** Milletlerin özelliklerini dengele (Moğol süvarisi +%35 hasar ile belirgin şekilde güçlü).

## 6. İçerik

- [x] **[ÖNEMLİ]** Bölüm sayısını 3'ten 8-10'a çıkar. (10 bölge)
- [ ] **[ÖNEMLİ]** Farklı görev tipleri ekle: savunma, kervan koruma, zamana karşı, boss savaşı.
- [ ] **[İYİ OLUR]** Yeni birimler ekle: mancınık operatörü, ağır zırhlı, atlı okçu.
- [ ] **[İYİ OLUR]** Yeni haritalar ekle: kar, çöl, ormanlık, nehir geçişi.
- [ ] **[İYİ OLUR]** Bölümler arasına kısa hikâye metinleri koy.
- [ ] **[İYİ OLUR]** Sonsuz mod (survival) ya da günlük meydan okuma ekle.
- [ ] **[İYİ OLUR]** Başarım sayısını artır (şu an 9).

## 7. Ses

- [ ] **[İYİ OLUR]** Bölüme özel kısa melodiler yaz (şu an rastgele pentatonik notalar).
- [ ] **[İYİ OLUR]** Boss girişi, zafer ve kayıp için ayrı müzik ekle.
- [ ] **[İYİ OLUR]** Birim türüne göre farklı ses efektleri kullan (süvari nal sesi, kalkan sesi).

## 8. Erişilebilirlik

- [ ] **[ÖNEMLİ]** Takımları renk körleri için sadece renkle değil şekil veya simgeyle de ayır.
- [ ] **[İYİ OLUR]** Ekran sarsıntısını kapatma seçeneği ekle.
- [ ] **[İYİ OLUR]** Yazı boyutunu büyütme seçeneği ekle (etiketler 8-10 piksel).
- [ ] **[İYİ OLUR]** Menüde klavye ile gezinmeyi ve odak sırasını test et.

## 9. Proje yönetimi

- [ ] **[ÖNEMLİ]** README yaz: oyunun tanımı, ekran görüntüleri, kontroller, oynama bağlantısı.
- [ ] **[ÖNEMLİ]** Açıklayıcı commit mesajları yaz ("Yeni surum" yerine "Mancınık hasarı düşürüldü").
- [ ] **[İYİ OLUR]** Sürümleri etiketle (v0.1, v0.2) ve CHANGELOG tut.
- [ ] **[İYİ OLUR]** Planlanan işleri GitHub Issues'da takip et.
- [ ] **[İYİ OLUR]** Lisans dosyası ekle.
- [ ] **[İYİ OLUR]** Oyunu itch.io'da yayınlayıp geri bildirim topla.

---

## Önerilen çalışma sırası

1. **Hızlı kazanımlar:** Tüm **[ACİL]** maddeler (PWA düzeltmeleri, buton yazıları, ilk bölüm dengesi).
2. **Altyapı:** Kodu modüllere böl ve derleme aracı ekle. Yeni içerikten önce yapmak en verimlisi.
3. **Arayüz ve denge:** **[ÖNEMLİ]** arayüz ve oynanış maddeleri.
4. **İçerik:** Yeni bölümler, görev tipleri, birimler ve haritalar.
5. **Cila:** Ses, erişilebilirlik ve proje yönetimi maddeleri.
