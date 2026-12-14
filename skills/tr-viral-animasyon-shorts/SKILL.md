---
name: tr-viral-animasyon-shorts
description: >
  YouTube Türkiye'deki 90 saf animasyon kanalının 2.251 Shorts videosu ve aynı kanallardaki
  en çok patlayan vs en çok çakılan 28 videonun (OpenCV + Whisper) derin analiziyle çıkarılmış
  veri tabanlı Türkçe viral animasyon Shorts üretim skill'i. Senaryo, sürekli sinematik
  kamera geçişli (slayt olmayan!) 9:16 2D animasyon ve doğrudan sesli + SFX'li 1080x1920 MP4
  video render'ı üretmek için kullan.
---

# Türkçe Viral Animasyon Shorts Üretim Skill'i (v2 — Sinematik Geçiş + Otomatik MP4 Render)

Bu skill, YouTube Türkiye'deki **90 saf animasyon kanalından çekilen 2.251 Shorts videosu** (79'u 50.000 abone altı yükselen kanal) ve aynı kanallardan eşleştirilmiş **14 Kazanan (medyan ~1M izlenme) vs 14 Kaybeden (medyan ~1.7K izlenme)** videonun kare-kare görsel (OpenCV) ve ses transkripti (Whisper) analizinden türetilmiştir.

Kullanıcı bir konu verdiğinde (veya sıfırdan viral konu istediğinde) aşağıdaki **8 veri ve sinematografi kuralına eksiksiz uyarak** üretim yap.

---

## 1. Süre Kuralı — "Ölüm Vadisi"nden Kaçın

Veride süre dağılımı net bir **U-Eğrisi** oluşturur:
- **Mod A — Hızlı Vuruş (`16–25 sn`):** En yüksek viralite oranı (**%18,6**). Tek bir vurucu komedi anı, evrensel yaşanmışlık ("relatable") veya şok eden tek bilimsel gerçek için kullan.
- **Mod B — Hikaye / Twist (`52–72 sn`):** En yüksek medyan izlenme (**29.518**) ve beğeni oranı. Gerçek bir karakter, çatışma, somut detay ve son saniyede vurucu bir kırılma (twist) içeren mini öyküler için kullan.
- **YASAK BÖLGE (`30–45 sn` — Ölüm Vadisi):** Viralite **%10,4**'e, medyan izlenme **2.840**'a çöker. **Asla 32–45 saniyelik senaryo yazma.**

---

## 2. İlk 2.5 Saniye Kancası (Hook) — "In Medias Res" Kuralı

Kazanan videolarda konuşma ortalama **0.0–0.5 sn** içinde başlar ve ilk 3 saniyede görsel hareket enerjisi kaybedenlerden **%17 daha yüksektir**.

### 5 Kanıtlanmış Türkçe Kanca Şablonu (Birini Seç)
1. **Kırılan Rutin (613x kanıtlı):** `"[Kişi] [X] yıldır her sabah [saat/rutin] yapardı… bugün yapmadı."`
2. **Diyalogla Olayın Ortasına Düşme (0.0s Aksiyon):** `"— Hadi ayakkabıları çıkarın ayıp olmasın. — Anne, çorabım delik!"`
3. **Bildik Gerçeği Ters Yüz Etme (4–6 Kelime Şok):** `"Gökyüzü aslında mor olmalıydı."` / `"Futbol topu aslında küptü."`
4. **Şimdiki Zaman 3 Somut Eylem:** `"Genç bir kadın saçını kesiyor, adından tek bir harfi siliyor ve erkek kılığında yola çıkıyor."`
5. **İmkansız Görünen Somut Sayı/Paradoks:** `"Sadece 23 kişilik bir sınıfta iki kişinin doğum gününün aynı olma ihtimali %50'den fazla."`

### KESİNLİKLE YASAK AÇILIŞLAR
- `"Merhaba arkadaşlar, bugün sizlere..."`
- `"X hakkında şunu biliyor muydunuz?"` (Ansiklopedi girişi — kaybedenlerde 200x düşük performans!)
- İlk 2 saniyede sessizlik, sabit başlık kartı veya `"Part 2 / Tam hali kanalımda"` fragman girişi.

---

## 3. Senaryo ve Dil Kuralları (Somutluk + Doğal Tempo)

- **Konuşma Hızı:** **`1.9 – 2.1 kelime/saniye`** (Mod A `22 sn` = **38–46 kelime**; Mod B `60 sn` = **110–130 kelime**). Aşırı hızlı robotik okuma (`>2.35 kelime/sn`) kaybedenlerde yaygındır — cümleler kısa, vurgulu ve nefesli olmalı.
- **Somut Detay Kuralı (Show, Don't Lecture):** Soyut ansiklopedi açıklaması yerine spesifik saat, rakam, mekan, jest kullan (`07.12`, `8 dakika`, `9 kat`, `2.190 tane`).

---

## 4. Final Cümlesi Kuralı — Vaaz ve Zorlama CTA Yasak!

- **1–4 Kelimelik Tokat Gibi Punchline / Twist:** `"Beynin ortalamayı alıyor: Mavi."` / `"2.190 tane anne. Saydım."` / `"Oğlunuz gitmeyi seçmiş."`
- **İronik Döngü:** Başta söylenen iddiayı veya sözü son saniyede ters köşeyle kapat.
- **KESİNLİKLE YASAK:** `"Beğendiyseniz abone olmayı unutmayın"`, dev kırmızı `"TAKİP ET"` butonu, zorlama `"Yorumlara yaz"`, uzun ahlak dersi.

---

## 5. Sinematografi ve Sürekli Geçiş Kuralları (SLAYT GİBİ HARD-CUT YASAK!)

**EN KRİTİK GÖRSEL KURAL:** PowerPoint slaytı çevirir gibi her 2 saniyede bir ekranı `şak` diye bambaşka bir sahneye kesmek (**hard cut**) KESİNLİKLE YASAKTIR! Animasyon tek bir yaşayan 2D dünya içinde akmalıdır.

### Zorunlu 5 Sinematik Geçiş Tekniği (Her Sahne Arasında Kullan!)
Her iki sahne arasında **`0.45 – 0.75 saniyelik` bağlantılı sinematik köprü** kur:
1. **Dikey Kamera Yükselişi / İnişi (Vertical Camera Pan / Ascent):** Önceki sahneden yukarı/aşağı kayarak yeni katmana çık (ör. yerdeki çocuktan bulutları delip uzaya/Güneş'e yükselmek — tek sürekli dünya koordinatı!).
2. **Nesne Takip Çekimi (Tracking Shot):** Sahnedeki hareketli objeyi (foton, araba, kuş, mermi, kağıt) kamera takip ederek yeni mekana taşı (ör. Güneş'ten çıkan ışık demetini Dünya atmosferine kadar takip etmek).
3. **Makro Dalış / Geri Çekilme (Match-Cut Zoom-In / Pull-Back):** Önceki sahnedeki bir objenin içine sonuna kadar zoom yapıp yeni sahneyi onun içinden aç (ör. Dünya atmosfer çizgisine zoom yapıp `N₂/O₂` moleküllerine dalmak; ya da göz bebeğinden geri çekilip gökyüzüne çıkmak!).
4. **Şekil Dönüşümü (Visual Morph / Bridge):** Önceki sahnedeki çizgiler/parçacıklar kaybolmadan doğrudan yeni sahnenin elemanına dönüşsün (ör. saçılan 6 renkli ışık dalgalarının eğilip doğrudan 6 renkli bar grafiği sütunlarına dönüşmesi).
5. **Dairesel İris / Maske Açılışı (Organic Reveal):** Sahnedeki dairesel bir obje (göz bebeği, güneş, ay, ışık halkası) büyüyerek yeni sahneyi maske içinden açsın.

### Görsel Tempo, Renk Paleti ve Güvenli Alan (OpenCV Bulguları)
- **Görsel Ritim:** Her **`1.8 – 2.4 saniyede`** bir yeni görsel olay, kamera fazı veya anlatı adımı yaşansın (asla 3 saniye boyunca durağan resim kalmasın).
- **Dengeli Sinematik Renk Paleti (Neon Slop YASAK):** Veride kaybedenler aşırı neon (`Sat: 116`), kazananlar dengeli/sıcak sinematik palet (`Sat: ~80–98`) kullanır. Sıcak kitap illüstrasyonu / Kurzgesagt paleti seç.
- **Karakter Kalitesi:** Asla kaba çöp adam / düz dikdörtgen kullanma. Katmanlı vektör karakter (saç, göz kırpma, mimik, yumuşak gölge, paralaks bulut/parçacık).
- **9:16 Safe Zone:** Ana aksiyon `y = %18–%68`, büyük sarı-beyaz vurgulu Türkçe altyazı (`2–4` kelimelik parçalar) `y = %70–%78`, sağ kenar (`x > %84`) ve alt kısım (`y > %82`) YouTube Shorts arayüzü için boş.

---

## 6. Başlık ve Paketleme Kuralı (Veri Kanıtlı)

- **Kısa Başlık (`<40 karakter`):** 40 karakter altı başlıklar `>70` karakterden **5,8 kat** daha çok izlenir.
- **Başlıkta `#Hashtag` KOYMA:** Hashtagsiz başlıklar **2,4 kat** daha çok izlenir (hashtagleri sadece açıklamanın en altına 3–4 adet koy).
- **Soru (`?`) yerine Keskin İfade (`…` veya `!`):** Ünlem/yarım cümle başlıkları soru başlıklarından **2,1 kat** üstündür.

---

## 7. Teslimat ve Doğrudan MP4 Render Standardı

Kullanıcı *"Shorts animasyonu yap"* dediğinde, sadece HTML verip bırakma — **çalıştığın ortama göre doğrudan YouTube'a yüklenebilir video çıktısı sun**:

### A) Deterministik Animasyon Kodu (`shorts.html`)
Her zaman tek dosya `1080×1920` HTML5 Canvas animasyonu üret ve şu iki global kancayı mutlaka `window` üzerine ekle (otomatik MP4 render motoru bunları kullanır):
```javascript
window.__SHORTS_META = {
  duration: 22.0, // toplam saniye
  fps: 30,
  lines: [
    { start: 0.2, end: 2.0, text: "Gökyüzü aslında mor olmalıydı." },
    // ... tüm seslendirme satırları
  ],
  sfx: [
    { time: 2.0, type: "whoosh" },
    { time: 18.8, type: "boom" }
  ]
};
window.__renderFrame = function(t) {
  // t saniyesindeki tam 1080x1920 kareyi canvas'a deterministik olarak çizer!
};
```
Ayrıca HTML'in içinde tarayıcıdan izleyenler için `▶ Oynat` ve `⬇ Video kaydet (WebM)` butonları da bulunsun (oynatılırken/render edilirken tuval üzerinde hiçbir UI görünmez).

### B) Otomatik `1080×1920 MP4` Render (Claude Code / Antigravity / Terminal Ortamı)
Eğer terminal erişimin varsa, `shorts.html` dosyasını oluşturduktan hemen sonra bu skill ile gelen **`scripts/render_shorts.py`** scriptini çalıştırıp **gerçek Türkçe seslendirmeli (`edge-tts` veya kullanıcının kendi sesi) + organik SFX'li + altyazılı, YouTube'a doğrudan yüklenmeye hazır `.mp4` dosyasını** üret ve kullanıcıya teslim et!
```bash
python scripts/render_shorts.py shorts.html -o cikti_shorts.mp4
```
*(Kullanıcı kendi ses kaydını vermek isterse: `--voice kendi_sesim.wav`)*

---

## 8. Son Kontrol (Teslim Etmeden Önce)
- [ ] Süre `32–45 sn` Ölüm Vadisi'nden uzak mı (`16–25 sn` veya `52–72 sn`)?
- [ ] Sahne geçişleri **slayt gibi hard-cut değil**, kamera/nesne bağlantılı **sinematik geçişli** mi?
- [ ] İlk cümle yasaklı klişelerden arındırılmış ve `0.0–0.5 sn` içinde başlıyor mu?
- [ ] Final cümlesi `"abone ol/takip et"` değil, `1–4` kelimelik keskin punchline mı?
- [ ] Renk paleti aşırı neon değil, dengeli sinematik mi?
- [ ] `window.__SHORTS_META` ve `window.__renderFrame(t)` tanımlı mı, terminal ortamındaysan `.mp4` render alındı mı?
