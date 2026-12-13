<p align="center"><img src="assets/banner.png" width="100%" alt="KIYAMET-HATTI Banner"></p>

# Kiyamet-Hatti: Digital HAM Station & Protocol Encyclopedia

<div align="center">

![Kiyamet-Hatti Banner](assets/banner.svg)

![Frequency](https://img.shields.io/badge/FREQUENCY-145.500_Mhz-red?style=for-the-badge&logo=rss)
![Mode](https://img.shields.io/badge/MODE-FM%2FDATA-blue?style=for-the-badge&logo=transmission)
![SWR](https://img.shields.io/badge/SWR-1.1_RESONANT-green?style=for-the-badge)
![Encryption](https://img.shields.io/badge/CRYPTOGRAPHY-SHA256-blueviolet?style=for-the-badge&logo=lock)
![License](https://img.shields.io/badge/LICENSE-MIT-orange?style=for-the-badge)

</div>

---

## 🇹🇷 TÜRKİYE'DE TELSİZCİLİK: 0'DAN ZİRVEYE REHBERİ
> *"Bu hobiye nasıl başlarım? Ehliyet şart mı? Hangi telsizi alayım?"*

Türkiye'de amatör telsizcilik, **Kıyı Emniyeti Genel Müdürlüğü (KEGM)** ve MEB işbirliği ile regüle edilir. "0'dan Zirveye" çıkmak isteyen bir aday için güncel yol haritası şöyledir:

### 1. Adım: Ehliyet ve Sınıf Seçimi
Telsiz kullanmak için **"Amatör Telsizcilik Belgesi"** şarttır. Lisanssız yayın yapmak 5809 sayılı kanuna göre suçtur.

*   **A Sınıfı (Alfa)**:
    *   **Puan**: Sınavdan **75-100** arası alanlar.
    *   **Yetki**: Tüm amatör bantlar (HF/VHF/UHF) ve yüksek çıkış gücü (max 400W/1000W).
    *   **Çağrı İşareti**: `TA` ön eki ile başlar (Örn: TA2AVP).
*   **B Sınıfı (Bravo)**:
    *   **Puan**: Sınavdan **60-74** arası alanlar.
    *   **Yetki**: VHF/UHF bantları serbest. HF bandında kısıtlı yetki (Sadece 7 MHz bandı, <5 Watt QRP).
    *   **Çağrı İşareti**: `TB` ön eki ile başlar (Örn: TB2XYZ).
*   **C Sınıfı (Charlie)**:
    *   **Puan**: 60 altı veya C sınıfı özel sınavını geçenler.
    *   **Yetki**: VHF/UHF bandında düşük güç limiti.
    *   **Çağrı İşareti**: `TB` serisinden verilir.

### 2. Adım: Sınav Başvurusu (e-Devlet)
Artık sınavlar **MEB e-Sınav** merkezlerinde yapılmaktadır.
1.  **e-Devlet**'e girin ve KEGM'nin "Amatör Telsizcilik Sınav Başvurusu" hizmetini kullanın.
2.  Sınav türünü seçin (MEB e-Sınav önerilir).
3.  Sınav ücretini yatırın (2025 yılı itibariyle değişkenlik gösterebilir, takribi 814 TL civarı).
4.  Size en yakın e-Sınav merkezinden randevu alın.

### 3. Adım: Belge ve Çağrı İşareti
Sınavı geçtikten sonra KEGM sisteminden lisans ücretini ödeyip **Çağrı İşareti** (Callsign) seçersiniz. Kartınız adresinize postalanır.

### 4. Adım: İlk İstasyonun Kurulması
*   **Giriş Seviyesi**: Baofeng UV-5R, Quansheng UV-K5 (Analog, VHF/UHF).
*   **Orta Seviye**: Yaesu FT-65, Wouxun KG-UV8D.
*   **İleri Seviye (HF)**: Icom IC-7300, Yaesu FT-DX10 (A Sınıfı gerektirir).

---

## 📡 MİSYON VE VİZYON
**Kiyamet-Hatti**, amatör telsizcilik (HAM Radio) prensiplerini modern yazılım mimarisiyle birleştiren, **"High-Fidelity" bir Dijital Haberleşme ve Sığınak Protokolüdür.** Proje, **Bahattin Yunus Çetin**'in "0'dan Zirveye Amatör Telsizcilik" serüveninin bir manifestosu niteliğindedir.

---

## 📚 BÖLÜM 1: MÜHENDİSLİK VE RADYO TEORİSİ

### 1.1 Elektromanyetik Yayılım (Propagation Physics)
Radyo dalgaları, Maxwell denklemlerine göre hareket eden fotonlardır.

*   **VHF/UHF (Görüş Hattı)**: 30 MHz - 3 GHz. Yayılım neredeyse optiktir.
    *   **Menzil Formülü**: $d \approx 3.57 (\sqrt{h_{TX}} + \sqrt{h_{RX}})$
    *   *Burada $d$ km cinsinden menzil, $h$ ise metre cinsinden anten yüksekliğidir.*
*   **HF (Skywave)**: 3-30 MHz. Dünya'nın iyonosferi (F1/F2 katmanları) tarafından kırılarak yüzeye geri döner. Bu sayede "ufuk ötesi" (DX) haberleşme mümkündür.

### 1.2 Anten Teyorisi (Antenna Physics)
Bir antenin rezonansa girmesi için boyu, kullandığı frekansın dalga boyu ($\lambda$) ile orantılı olmalıdır.

*   **Dalga Boyu Hesabı**: $\lambda (m) = \frac{300}{f (MHz)}$
*   **Dipol Anten Boyu**: Yarım dalga ($\lambda/2$) dipol için pratik formül:
    $$ L(feet) = \frac{468}{f(MHz)} \quad \text{veya} \quad L(m) = \frac{143}{f(MHz)} $$
    *Örn: 145 MHz için anten boyu yaklaşık 1 metredir.*

*   **Kazanç (Gain)**:
    *   **dBi**: İzotropik (küresel) antene göre kazanç.
    *   **dBd**: Dipol antene göre kazanç. ($0 dBd \approx 2.15 dBi$)
    *   *Yüksek kazançlı antenler enerjiyi dar bir huzmeye odaklar.*

*   **Polarizasyon**:
    *   **Dikey (Vertical)**: El telsizleri, araç antenleri. (FM modu için standart).
    *   **Yatay (Horizontal)**: Yagi antenler, dipoller. (SSB/CW modu ve DX için).
    *   *Not: Yanlış polarizasyon kullanılırsa (Biri Yatay, Biri Dikey), sinyal kaybı 20dB'i bulabilir.*

---

## � BÖLÜM 2: DİJİTAL MODLAR VE PROTOKOLLER

### 2.1 DMR (Digital Mobile Radio)
ETSI TS 102 361 standardına dayalı dijital ses ve veri protokolü.
*   **TDMA (Time Division Multiple Access)**: Tek bir 12.5 kHz kanalı zaman dilimlerine böler.
    *   **Slot 1 (TS1)**: Genellikle geniş alan / uluslararası.
    *   **Slot 2 (TS2)**: Genellikle yerel / bölgesel.
*   **TG (Talk Group)**: Sohbet odaları.
    *   **TG 286**: Türkiye Geneli.
    *   **TG 2860**: Türkiye Geneli (Alternatif).
    *   **TG 91**: Dünya Geneli (Brandmeister).

### 2.2 FT8 (Weak Signal Digital Mode)
Joe Taylor (K1JT) tarafından geliştirilen, insan kulağının duyamayacağı kadar zayıf sinyalleri işleyen mod.
*   **SNR**: -24 dB'e kadar sinyalleri çözebilir.
*   **Zamanlama**: Bilgisayar saatinin 1 saniye hassasiyetle senkronize olması gerekir.
*   **Mesaj**: 15 saniyelik paketler halinde çok az veri (Çağrı işareti + Lokasyon) taşır.

### 2.3 Kiyamet-Hatti Protokolü (JSON-Seal)
Bu depo, veri bütünlüğünü sağlamak için **SHA-256** (Secure Hash Algorithm 256-bit) kullanır.

```json
{
  "protocol": "KIYAMET-V6",
  "content": "COORDINATES: 41.0082, 28.9784 | STATUS: ALIVE",
  "seal": "a1b2c3d4e5f6...", 
  "meta": { "mode": "DIGITAL", "band": "2M", "encryption": "SHA-256" }
}
```

---

## �️ BÖLÜM 3: UZAY VE UYDU HABERLEŞMESİ (SATCOM)

### 3.1 Doppler Efekti
Uydu size doğru gelirken frekans artar, uzaklaşırken azalır (Tren sesi gibi).
*   **Uplink (Gönderim)**: Uydu yaklaşırken frekansı *düşürmelisiniz*.
*   **Downlink (Dinleme)**: Uydu yaklaşırken frekansı *yükseltmelisiniz*.

### 3.2 TLE (Two-Line Element) Örneği
Uydunun yörüngesini tanımlayan veri seti (ISS):
```text
ISS (ZARYA)
1 25544U 98067A   24358.12345678  .00016717  00000-0  10270-3 0  9993
2 25544  51.6416 147.0262 0005781 180.2039 285.4567 15.49786532431235
```

### 3.3 APRS (Automatic Packet Reporting System)
Uydular veya yer istasyonları (I-Gate) üzerinden konum ve telemetri paylaşımı.
*   **Frekans**: 144.800 MHz (Avrupa/Türkiye).
*   **ISS Frekansı**: 145.825 MHz (Uzaydan Paket Radyo).

---

## 🆘 BÖLÜM 4: AFET YÖNETİMİ VE ACİL DURUM

### 4.1 TRAC ve DAK (Doğal Afet Haberleşmesi)
Afet anında GSM ve İnternet çöktüğünde devreye amatörler girer.
*   **TRAC**: Türkiye Radyo Amatörleri Cemiyeti, AFAD çözüm ortağıdır.
*   **Kriz Masası**: Afet anında Valilikler ve AFAD merkezlerinde telsiz istasyonları kurulur.

### 4.2 Wilderness Protocol
*   **Frekans**: 146.520 MHz (VHF Simplex).
*   **Prosedür**: Her saatin başında (Örn: 08:00, 09:00) 5 dakika dinleme yapılır ve çağrı geçilir (Long Tone Zero - LiTZ).

### 4.3 72 Saatlik Haberleşme Çantası (Go-Kit)
*   [ ] HT Telsiz + Yedek Anten (SMA Uzatma).
*   [ ] Yüksek Kapasiteli Bataryalar (Dummy Battery + Çakmaklık Girişi).
*   [ ] Logbook + Kurşun Kalem.
*   [ ] Powerbank + Solar Panel.
*   [ ] Yerel Röle Frekans Listesi (Kağıt Baskı).

---

## 📟 BÖLÜM 5: REFERANSLAR

### 5.1 Q-Kodları (Kısaltılmış Liste)
| Kod | Anlamı |
| :--- | :--- |
| **QTH** | Konum/Lokasyon |
| **QRZ** | Beni kim çağırıyor? |
| **QSL** | Anlaşıldı / Onaylandı |
| **QSY** | Frekans değiştir |
| **QRT** | Kapanış / İstasyonu kapatıyorum |
| **QRM** | Parazit var (İnsan kaynaklı) |
| **QRN** | Parazit var (Doğal/Statik) |
| **QSO** | Telsiz görüşmesi (Temas) |

### 5.2 NATO Fonetik Alfabe
`Alfa, Bravo, Charlie, Delta, Echo, Foxtrot, Golf, Hotel, India, Juliett, Kilo, Lima, Mike, November, Oscar, Papa, Quebec, Romeo, Sierra, Tango, Uniform, Victor, Whiskey, X-ray, Yankee, Zulu.`

---

---

## 📡 BÖLÜM 6: TÜRKİYE REKANS PLANI (BAND PLAN)

Telsiz spektrumu bir otoyol gibidir; her şeridin bir amacı vardır. Yanlış şeride girmek kazaya (qrm) sebep olur.

### 6.1 2 Metre Bandı (VHF - 144 MHz)
Türkiye'de en yaygın kullanılan banttır (Şehir içi haberleşme).

| Frekans Aralığı (MHz) | Mod | Kullanım Amacı | Notlar |
| :--- | :--- | :--- | :--- |
| **144.000 - 144.100** | CW (Mors) | Sadece Mors | En temiz kısım. |
| **144.200** | SSB | SSB Çağrı Frekansı | Uzak mesafe (DX). |
| **144.800** | DATA | **APRS** (Konum) | Sesli konuşma yapılmaz! |
| **145.200 - 145.575** | FM | Simplex (Direkt) | Rölesiz görüşme. |
| **145.500** | FM | **S70 (Ortak Çağrı)** | İlk buluşma noktası. |
| **145.600 - 145.775** | FM | Röle Çıkışları | Shift: -600 kHz. |
| **145.800 - 146.000** | DATA | Uydu (Satellite) | ISS ve diğer uydular. |

### 6.2 70 Santimetre Bandı (UHF - 430 MHz)
Betonarme yapılardan (şehir içi) geçişi VHF'e göre daha iyidir, ancak menzili daha kısadır.
*   **430-432 MHz**: CW/SSB (Uydu haberleşmesi yoğunlukta).
*   **433.500 MHz**: UHF Ortak Çağrı Frekansı.
*   **446 MHz (PMR)**: Lisanssız (Halk) bandı. Amatör bant DEĞİLDİR.

---

## 🖥️ BÖLÜM 7: SDR (SOFTWARE DEFINED RADIO)

Geleneksel telsizler "donanım" ile çalışırken, SDR radyo sinyallerini "yazılım" ile işler. 

### 7.1 Waterfall (Şelale) Ekranı
Görünmez olanı görünür kılar. Spektrumda sinyaller yukarıdan aşağıya doğru akar.
*   **Renkler**: Mavi (Sessizlik/Gürültü tabanı) -> Sarı -> Kırmızı (Güçlü Sinyal).
*   **Kullanım**: Bir frekansı dinlerken, komşu frekanstaki hareketliliği gözle görebilirsiniz.

### 7.2 RTL-SDR
*   **Donanım**: Basit bir USB TV Tuner (RTL2832U çipli). Fiyatı uygundur.
*   **Yazılım**: SDR#, GQRX, SDR++ gibi yazılımlarla bilgisayarınızı 25 MHz - 1700 MHz arası çeken bir "Süper Telsiz"e dönüştürür.
*   **Yetenekler**:
    *   Uçak takibi (ADSB - 1090 MHz).
    *   Meteoroloji uyduları (NOAA - 137 MHz).
    *   Polis/Ambulans (Eğer şifresizse - Türkiye'de genelde şifrelidir: encrypted).

---

## ☀️ BÖLÜM 8: UZAY HAVASI (SPACE WEATHER)

Telsizcilik sadece Dünya ile değil, Güneş ile de ilgilidir. HF (Kısa Dalga) haberleşmesi Güneş'in keyfine bağlıdır.

### 8.1 SFI (Solar Flux Index)
Güneş'ten gelen radyo gürültüsü (10.7cm dalga boyunda). İyonosferin "şarj olma" durumunu gösterir.
*   **SFI < 70**: Kötü. (Bantlar kapalı).
*   **SFI 100+**: İyi. (HF DX mümkün).
*   **SFI 150+**: Mükemmel. (Dünya'nın öbür ucuyla konuşabilirsiniz).

### 8.2 K-Index (Planetary K-index)
Dünya'nın manyetik alanındaki bozulma (Jeomanyetik Fırtına).
*   **K < 3**: Sessiz. (Haberleşme temiz).
*   **K > 5**: Fırtına. (HF bantları gürültülü, "Aurora" haberleşmesi mümkün olabilir).

> *"Güneş lekeleri arttıkça, telsizcinin yüzü güler."*

---

## 🚀 KULLANIM (USAGE)

```bash
# Otomatik Simülasyon
python -m src.main

# Manuel Mesaj Gönderimi (TX)
python -m src.main --tx "CQ CQ CQ DE KIYAMET-HATTI"

# Dinleme Modu (RX)
python -m src.main --rx
```

---

<div align="center">

**Bahattin Yunus Çetin**  
*IT Architect & Amateur Radio Operator*  
Tüm hakları saklıdır. Frekanslar açıktır.  
**73**

</div>

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>Kiyamet-Hatti: Digital HAM Station &amp; Protocol Encyclopedia — SİSTEM TASARIMI</h3>

<p>
  <i>Disiplinler arası sistem düşüncesi ve ileri teknoloji odağında geliştirilen proje.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/Kiyamet-Hatti#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-S%C4%B0STEM%20TASARIMI-C8102E?style=for-the-badge" alt="PROJECT FOCUS: SİSTEM TASARIMI" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/Kiyamet-Hatti#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
