---
name: tr-viral-animasyon-shorts
description: >
  YouTube Türkiye'deki 90 saf animasyon kanalının 2.251 Shorts videosu ve aynı kanallardaki
  en çok patlayan vs en çok çakılan 28 videonun (OpenCV + Whisper) derin analiziyle çıkarılmış
  veri tabanlı Türkçe viral animasyon Shorts üretim skill'i. Senaryo, saniye bazlı storyboard,
  seslendirme metni, başlık ve tek dosya HTML5/Canvas/SVG animasyon kodu veya AI görsel/video
  promptları üretmek için kullan.
---

# Türkçe Viral Animasyon Shorts Üretim Skill'i (Veri Destekli)

Bu skill, YouTube Türkiye'deki **90 saf animasyon kanalından çekilen 2.251 Shorts videosu** (79'u 50.000 abone altı yükselen kanal) ve aynı kanallardan eşleştirilmiş **14 Kazanan (medyan ~1M izlenme) vs 14 Kaybeden (medyan ~1.7K izlenme)** videonun kare-kare görsel ve ses transkripti analizinden türetilmiştir.

Kullanıcı bir konu verdiğinde (veya sıfırdan viral konu istediğinde) aşağıdaki **7 veri kuralına eksiksiz uyarak** üretim yap.

---

## 1. Süre Kuralı — "Ölüm Vadisi"nden Kaçın

Veride süre dağılımı net bir **U-Eğrisi** oluşturur:
- **Mod A — Hızlı Vuruş (`16–25 sn`):** En yüksek viralite oranı (**%18,6**). Tek bir vurucu komedi anı, evrensel yaşanmışlık ("relatable") veya şok eden tek gerçek için kullan.
- **Mod B — Hikaye / Twist (`52–72 sn`):** En yüksek medyan izlenme (**29.518**) ve beğeni oranı. Gerçek bir karakter, çatışma, somut detay ve son saniyede vurucu bir kırılma (twist) içeren mini öyküler için kullan.
- **YASAK BÖLGE (`30–45 sn` — Ölüm Vadisi):** Viralite **%10,4**'e, medyan izlenme **2.840**'a çöker. Ne hızlı döngüye girecek kadar kısa, ne de hikaye kuracak kadar uzundur. **Asla 32–45 saniyelik senaryo yazma.**

---

## 2. İlk 2.5 Saniye Kancası (Hook) — "In Medias Res" Kuralı

Kazanan videolarda konuşma ortalama **0.0–0.5 sn** içinde başlar ve ilk 3 saniyede görsel hareket enerjisi kaybedenlerden **%17 daha yüksektir**.

### 5 Kanıtlanmış Türkçe Kanca Şablonu (Birini Seç)
1. **Kırılan Rutin (En yüksek viralite — 613x kanıtlı):** Somut bir alışkanlık + onun bugün bozulması.
   - *Örnek yapı:* `"[Kişi] [X] yıldır her sabah [saat/rutin] yapardı… bugün yapmadı."`
2. **Diyalogla Olayın Ortasına Düşme (0.0s Aksiyon):** Açıklama yapmadan doğrudan utanç/gerilim/komedi diyaloğuyla başla.
   - *Örnek yapı:* `"— Hadi ayakkabıları çıkarın ayıp olmasın. — Anne, çorabım delik!"`
3. **Bildik Gerçeği Ters Yüz Etme (4–6 Kelime Şok):** Herkesin bildiği bir nesne veya olayı şok edici bir iddiayla kır.
   - *Örnek yapı:* `"Futbol topu aslında küptü."` / `"Japonya'da para verip tek gecede ortadan kaybolabilirsin."`
4. **Şimdiki Zaman 3 Somut Eylem:** Karakteri ilk 3 saniyede 3 görsel fiil yaparken yakala.
   - *Örnek yapı:* `"Genç bir kadın saçını kesiyor, adından tek bir harfi siliyor ve erkek kılığında yola çıkıyor."`
5. **İmkansız Görünen Somut Sayı/Paradoks:**
   - *Örnek yapı:* `"Sadece 23 kişilik bir sınıfta iki kişinin doğum gününün aynı olma ihtimali %50'den fazla."`

### KESİNLİKLE YASAK AÇILIŞLAR (Kaybedenlerde Ortak Hata)
- `"Merhaba arkadaşlar, bugün sizlere..."`
- `"X hakkında şunu biliyor muydunuz?"` (Klişe ders/ansiklopedi girişi — kaybedenlerde 200x düşük performans!)
- `"Miras davaları uzun sürer derler..."` gibi genel/soyut kompozisyon girişleri.
- İlk 2 saniyede sessizlik veya sadece arka plan müziğiyle yavaş açılış.
- `"Part 2 / Bölüm 5"` veya `"Tam hali kanalımda"` (Tanıtım/fragman hissi izlenmeyi 150x düşürür!).

---

## 3. Senaryo ve Dil Kuralları (Somutluk + Doğal Tempo)

- **Konuşma Hızı:** **`1.9 – 2.1 kelime/saniye`** (Mod A `20 sn` = **36–44 kelime**; Mod B `60 sn` = **110–130 kelime**). Aşırı hızlı robotik okuma (`>2.35 kelime/sn`) kaybedenlerde daha yaygındır — cümleler kısa, vurgulu ve nefesli olmalı.
- **Somut Detay Kuralı (Show, Don't Lecture):** Soyut kavram veya ansiklopedi tanımı (*"buna Zeigarnik etkisi denir"*, *"dünyayı kurtarmak için..."*) yerine **spesifik saat, rakam, mekan, jest** kullan (`07.12`, `2.190 tane`, `50.000 yen`, `parmağını kıvırıp penguen gibi yürüdün`).
- **Ters Köşe / Çatışma Akışı (Mod B `52–72 sn` için):**
  - `0–3 sn`: Kanca (olayın göbeği)
  - `3–15 sn`: Somut karakter + durumun kurulması (kısa diyalog veya şimdiki zaman)
  - `15–38 sn`: Gerilimin / engelin / absürtlüğün 2 kademe büyümesi
  - `38–55 sn`: Zirve yüzleşme veya ters köşe (twist)
  - `55–65 sn`: **1–5 kelimelik tokat gibi final cümlesi!**

---

## 4. Final Cümlesi Kuralı — Vaaz ve Zorlama CTA Yasak!

Kazananların son cümlesi izleyiciyi 1 saniye durdurup videoyu başa sardırır veya paylaşmaya iter:
- **1–4 Kelimelik Duygusal/Şok Punchline:** `"2.190 tane anne. Saydım."` / `"Oğlunuz gitmeyi seçmiş."` / `"Kocabıyık."`
- **İronik Döngü:** Başta verilen sözün sonunda ironik biçimde tekrarlanması.
- **Katılımcı Oyun CTA (Yalnızca konu doğal bir oyun yaratıyorsa):** `"Doğum gününü yorumlara yaz, ikizini bul."` (%3,09 yorum oranı — normalin 100 katı!).
- **KESİNLİKLE YASAK FİNALLER:**
  - `"Beğendiyseniz abone olmayı unutmayın."`
  - `"Sizce kim haklı? Yorumlara yazın."` (Konuda gerçek bir ikilem yoksa yapay durur.)
  - Uzun ahlak dersi / vaaz cümleleri.

---

## 5. Görsel Yönetim, Tempo ve Renk Paleti (OpenCV Bulguları)

- **Sahne Değişim Hızı:** Her **`1.5 – 2.1 saniyede`** bir görsel kesme, açı değişimi, karakter mimik geçişi veya kamera yakınlaştırması yap (Mod B duygusal diyalogda bile en fazla `3.0–3.5 sn` sabit kal).
- **İlk 3 Saniye Hareketi:** İlk kare asla hareketsiz slayt olmasın — anında karakter hareketi, kamera zoom/pan veya ekrana giren obje olsun.
- **Dengeli Sinematik Renk Paleti (Slop Karşıtı Kural):** Veride kaybedenlerin renk doygunluğu aşırı yüksek (`Sat: 115.7` — ucuz neon AI slop), kazananlarınki ise **dengeli ve sıcak (`Sat: ~80–98`, yüksek kontrast `~50–65`)** çıkmıştır.
  - Sıcak pastel/kitap illüstrasyonu, sinematik gece-kehribar veya temiz 2D çizgi-roman paleti kullan; göz yakıcı neon gradyanlardan kaçın.
- **9:16 Güvenli Alan (Safe Zone):**
  - Ana karakter ve aksiyon: `y = %18 – %72`
  - Kalın, yüksek kontrastlı Türkçe altyazı (2–4 kelimelik kısa gruplar, vurgu kelimesi sarı `#FACC15`): `y = %68 – %78`
  - Sağ kenar (`x > %84`) ve alt kısım (`y > %80`) YouTube Shorts arayüzü için boş bırakılır.

---

## 6. Başlık ve Paketleme Kuralı (Veri Kanıtlı)

- **Kısa Başlık (`< 40 karakter`):** Veride 40 karakter altı başlıklar **26.026** medyan izlenme alırken, 70+ karakter başlıklar **4.500**'de kalıyor (**5.8 kat fark**).
- **Başlıkta `#Hashtag` KOYMA:** Hashtagsiz başlıklar **14.997** medyan, hashtagliler **6.314** medyan (**2.4 kat fark**). Hashtagleri sadece açıklama kutusunun en altına (en fazla 3–5 tane) koy.
- **Soru (`?`) yerine Keskin İfade / Yarım Cümle (`…`) / Ünlem (`!`):** Ünlemli ve yarım bırakılmış merak cümleleri soru başlıklarından **2.1 kat** daha yüksek medyan izlenme alıyor.

---

## 7. Standart Çıktı Formatı (Her İstek İçin Üret)

Kullanıcı bir konu veya animasyon Shorts istediğinde her zaman şu **5 bloğu** eksiksiz üret:

1. **Format & Strateji Kararı:** Seçilen mod (`Mod A: 16–25 sn` veya `Mod B: 52–72 sn`), hedef kelime sayısı, seçilen kanca tipi ve renk paleti.
2. **3 Kısa Başlık Adayı:** Hepsi `<40` karakter, hashtagsiz, merak uyandıran.
3. **Seslendirme Metni (Sade, Doğal Türkçe):** Parantez içi sahne notu olmadan, doğrudan mikrofondan okunabilecek veya TTS'e verilebilecek temiz metin (hedef `1.9–2.1 kelime/sn`).
4. **Saniye Bazlı Storyboard Tablosu (`1.5–2.2 sn` dilimler):** Her dilim için `Zaman | Söz / Diyalog | Görsel Sahne & Kamera Hareketi | Ekrandaki Altyazı | Ses Efekti (SFX)`.
5. **Üretim Çıktısı (Kullanıcının seçimine göre — eğer kullanıcı "Shorts animasyon yap" derse varsayılan olarak Seçenek A'yı tek çalışan HTML dosyası olarak üret!):**
   - **Seçenek A — Tek Dosya Stüdyo Kalitesi 9:16 HTML5 Canvas/SVG Animasyon (`shorts.html`):**
     - **Çözünürlük & Çerçeve:** Tarayıcıda tam ortalı `9:16` dikey telefon sahnesi (`1080×1920` mantıksal koordinat, `devicePixelRatio` keskinliği, kenarda küçük "Oynat / Yeniden Başlat / Tam Ekran" butonları — video oynarken sahne üstünde hiçbir arayüz kalabalığı olmaz!).
     - **İllüstrasyon Kalitesi (Slop Karşıtı):** Asla kaba düz kutular veya basit çöp şekillerle geçiştirme! **Kurzgesagt / modern 2D editoryal çizgi film** kalitesinde: katmanlı vektör karakterler/objeler, yumuşak gölgeler, paralaks bulut/parçacık katmanları, ışın/parçacık efektleri, karakter göz kırpma/mimik hareketleri ve **her sahnede sürekli mikro kamera hareketi** (`easeInOutCubic` zoom/pan + sahne geçişlerinde hızlı `whoosh/wipe/zoom-cut`).
     - **Senkronize Seslendirme & SFX:**
       - `Web Audio API` ile her sahne değişiminde yumuşak hava geçişi (`filtered noise whoosh`), vurgu/twist anında sinematik bas vuruşu (`sub-bass thud`) ve konuya uygun hafif ortam/aksiyon efektleri sentezle (kullanıcı "Oynat"a bastığında sesler otomatik çalışsın).
       - Seslendirme zamanlamasıyla milisaniye senkronize **kalın, konturlu, 2–4 kelimelik sarı (`#FACC15`) vurgulu Türkçe altyazı** (`y = %70–%77` güvenli bölgede, kelime vurgusu canlı değişsin!).
     - **Ayrıca ekranda/kodun yanında:** Kullanıcının kendi sesiyle veya TTS ile seslendirebilmesi için temiz **saniye-saniye seslendirme metnini** ve **<40 karakter hashtagsiz 3 başlık adayını** da ver.
   - **Seçenek B — AI Görsel & Video Prompt Paketi:** Kullanıcı özellikle Midjourney/Runway/Veo/Kling promptu isterse; karakter tutarlılığı sabitlenmiş (`Character Sheet` tanımlı), her sahne için sinematik stil-tutarlı İngilizce promptlar üret.

---

## Son Kontrol (Teslim Etmeden Önce Kendini Denetle)
- [ ] Süre `32–45 sn` Ölüm Vadisi'nden uzak mı?
- [ ] İlk cümlede `"Merhaba"`, `"Biliyor muydunuz"`, `"Part X"` gibi yasaklı giriş yok mu?
- [ ] İlk 0.5 saniyede konuşma/aksiyon başlıyor mu?
- [ ] Metinde en az 2 somut detay (saat, sayı, spesifik nesne/jest) var mı?
- [ ] Final cümlesi `"abone ol"` veya vaaz değil, keskin bir punchline/twist mi?
- [ ] Başlık `<40` karakter ve hashtagsiz mi?
- [ ] Görsel plan her `~1.8–2.2` saniyede bir değişiyor ve renkler aşırı neon değil dengeli mi?
