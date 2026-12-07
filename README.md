# Ferah Lokanta

Açık renkli, sinematik bir restoran web sitesi. Gerçek, fotoğraftan taranmış 3D malzemeler (nar, limon, misket limonu, soğan, pirinç tencere, tahta kaşık) giriş ekranında havada süzülür; sayfayı kaydırdıkça her bölümde biri öne çıkar, rezervasyon bölümünde hepsi masaya iner.

Tek bir `index.html` dosyası: derleme adımı yok. three.js r170 ve fontlar CDN'den yüklenir.

## Çalıştırma

Klasörde yerel bir sunucu başlatın:

```bash
python -m http.server 5173
```

Sonra tarayıcıda `http://localhost:5173` adresini açın.

## Bölümler

- Giriş: "Taze, sade, ışıl ışıl."
- Bugün tezgâhta: nar, limon, bakır tencere
- Hikâyemiz: kaydırdıkça kelime kelime aydınlanan metin
- Menü: başlangıçlar, ana yemekler, tatlılar, içecekler (sekmeli)
- Rezervasyon ve ziyaret bilgileri
- Açık/kapalı durumu İstanbul saatine göre hesaplanır

## Canlıya almadan önce

- **Rezervasyon formu bir yere bağlı değil.** Gönderince yalnızca teşekkür mesajı gösterir. Bir rezervasyon sistemine veya form servisine bağlanmalı.
- İsim, adres, saatler, yemekler ve sosyal medya bağlantıları örnek içeriktir. Menüde fiyat yok.
- 3D modeller Poly Haven'ın sunucusundan yüklenir (toplam yaklaşık 8 MB). Canlı sitede dosyaları indirip kendi sunucunuzdan vermeniz önerilir.

## Krediler

3D modeller: [Poly Haven](https://polyhaven.com), CC0 lisanslı.
