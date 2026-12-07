<div align="center">

# ferah<span>.</span> lokanta

**Taze, sade, ışıl ışıl.**

Gerçek 3D malzemelerin havada süzüldüğü, açık renkli ve sinematik bir restoran web sitesi.

![Ferah Lokanta giriş ekranı](docs/screens/desktop-hero.jpg)

`Tek HTML dosyası` · `three.js r170` · `Derleme adımı yok` · `Mobil uyumlu` · `Türkçe`

</div>

---

## Ne yapıyor?

Sayfanın yıldızları gerçek nesnelerden fotoğrafla taranmış 3D modeller: **nar, limon, misket limonu, soğan, pirinç tencere ve tahta kaşık.** Krem rengi bir zeminde, gün ışığıyla aydınlatılıp yumuşak gölgelerle sunuluyorlar.

- **Giriş ekranında** malzemeler bir natürmort gibi dizilip masanın hemen üzerinde hafifçe süzülür.
- **Aşağı kaydırdıkça** havalanıp yer değiştirirler. Her bölümde bir malzeme öne, büyük ve net olarak gelir; diğerleri arkada, ışıklı bir buğunun içinde yüzer.
- **Rezervasyon bölümünde** hepsi masaya geri iner: sofra kurulmuştur.
- **Fareyle** sahne hafifçe kayar (gerçek 3D paralaks). Bir malzemenin üzerine gelince ya da dokununca küçük bir zıplayıp döner.

## Ekran görüntüleri

### Bugün tezgâhta

Her bölümde bir malzeme sahneye çıkar: önce nar, sonra limon, sonra bakır tencere.

| | |
|---|---|
| ![Nar bölümü](docs/screens/desktop-nar.jpg) | ![Limon bölümü](docs/screens/desktop-limon.jpg) |
| **01 · Nar:** "Nar ekşisini kendimiz kaynatırız." | **02 · Limon:** "Her tabağın son dokunuşu." |

![Bakır tencere bölümü](docs/screens/desktop-bakir.jpg)
<p align="center"><b>03 · Bakır tencere:</b> "Kısık ateş, acelesiz tencere."</p>

### Hikâyemiz

Metin, siz kaydırdıkça kelime kelime aydınlanır; malzemeler kenarlarda süzülmeye devam eder.

![Hikâyemiz bölümü](docs/screens/desktop-hikaye.jpg)

### Menü

Sekmeli menü: başlangıçlar, ana yemekler, tatlılar ve içecekler. Vegan, vejetaryen ve acılı etiketleriyle. Kart buzlu cam gibi; arkasından geçen malzemeler bulanık görünür.

![Menü bölümü](docs/screens/desktop-menu.jpg)

### Rezervasyon ve ziyaret

Tarih, saat, kişi sayısı, ad ve telefonla masa ayırtma formu. Malzemeler bu bölümde masaya iner.

![Rezervasyon bölümü](docs/screens/desktop-rezervasyon.jpg)

### Kapanış

![Alt bilgi](docs/screens/desktop-footer.jpg)

### Mobilde

Telefonda öne çıkan malzeme ekranın üst yarısına geçer, metin altta buzlu bir kartın içinde okunur.

| Giriş | Nar | Bakır tencere | Menü |
|---|---|---|---|
| ![Mobil giriş](docs/screens/mobile-hero.jpg) | ![Mobil nar](docs/screens/mobile-nar.jpg) | ![Mobil bakır tencere](docs/screens/mobile-bakir.jpg) | ![Mobil menü](docs/screens/mobile-menu.jpg) |

## Öne çıkan ayrıntılar

- **Canlı açık/kapalı durumu:** İstanbul saatine göre hesaplanır ("Şu an açığız" / "Bugün kapalıyız · Salı 12:00").
- **Akıllı form:** geçmiş tarihler seçilemez, kapalı olunan pazartesi günü kabul edilmez.
- **Yükleme ekranı:** modeller inerken ilerleme çubuğu gösterir; malzemeler yukarıdan sırayla sahneye düşer.
- **Erişilebilirlik:** klavyeyle gezilebilen menü sekmeleri, görünür odak çizgileri, "Menüye geç" bağlantısı. Hareket azaltma tercihi açık olan cihazlarda animasyonlar durur, içerik hemen görünür.
- **Dayanıklı:** WebGL çalışmazsa ya da modeller yüklenemezse sayfa yine de eksiksiz okunur.

## Çalıştırma

Klasörde yerel bir sunucu başlatın:

```bash
python -m http.server 5173
```

Sonra tarayıcıda `http://localhost:5173` adresini açın.

İnternette yayınlamak için **GitHub Pages** yeterli: depoda **Settings → Pages** bölümünden kaynak olarak `main` dalını ve `/ (root)` klasörünü seçin.

## Teknik

| | |
|---|---|
| Yapı | Tek `index.html`: HTML, CSS ve JavaScript bir arada |
| 3D | [three.js](https://threejs.org) r170, glTF modeller, VSM yumuşak gölgeler, ortam aydınlatması |
| Yazı tipleri | Fraunces (başlıklar) ve Inter (metin), Google Fonts |
| Animasyon | Kaydırmaya bağlı sahne geçişleri, yumuşatılmış hareket, bölüm bazlı yerleşim (masaüstü ve mobil ayrı) |
| Boyut | Sayfa yaklaşık 60 KB; 3D modeller toplam yaklaşık 8 MB |

## Canlıya almadan önce

- **Rezervasyon formu bir yere bağlı değil.** Gönderince yalnızca teşekkür mesajı gösterir; talep hiçbir yere gitmez. Bir rezervasyon sistemine veya form servisine bağlanmalı.
- **İçerik örnektir:** isim, adres, saatler ve yemekler. Menüde fiyat yok; Instagram ve harita bağlantıları henüz bir yere gitmiyor.
- **3D modeller Poly Haven'ın sunucusundan yükleniyor.** Canlı sitede dosyaları indirip kendi sunucunuzdan vermeniz önerilir.

## Krediler

3D modeller: [Poly Haven](https://polyhaven.com), CC0 lisanslı (nar, limon, misket limonu, soğan, pirinç tencere, tahta kaşık).
