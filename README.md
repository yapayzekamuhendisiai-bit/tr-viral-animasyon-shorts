# 🎬 Türkçe Viral Animasyon Shorts Skill'i (`tr-viral-animasyon-shorts`)

YouTube Türkiye'deki **90 saf animasyon kanalının 2.251 Shorts videosu** (79'u 50.000 abone altı yükselen kanal) ve aynı kanallardaki **en çok patlayan 14 Kazanan (~1M medyan) vs en çok çakılan 14 Kaybeden (~1.7K medyan)** videonun OpenCV + Whisper derin analiziyle çıkarılmış, **Claude** ve **ChatGPT (GPT-6.3 Astra)** için hazır yapay zeka Skill paketi.

---

## ✨ v3 Özellikleri (Otonom Stüdyo İş Akışı)
1. **Önce 3 Farklı Görsel Tema Önerir:** Koda dalmadan önce konuya özel 3 farklı sanat yönetimi / renk paleti (görsel önizlemeli) sunar, siz seçersiniz.
2. **Sıfır Slayt — Sürekli Sinematik Geçişler:** PowerPoint gibi sahne kesmek yasaktır; kamera yükselişi, makro dalış, nesne takibi ve dairesel açılışlarla tek bir yaşayan 2D dünya kurar.
3. **Kendi Çizdiği Kareleri Gözüyle Denetler (Visual Self-QA):** `scripts/qa_contact_sheet.py` ile 9 kritik kareden YouTube Shorts safe-zone çizgili `qa_grid.png` çıkarır, **kendi gözüyle bakıp** taşma/tutarsızlık/çizim zayıflığı varsa kendi başına düzeltir.
4. **Doğrudan Sesli `1080×1920 MP4` Render:** Onaylanan animasyonu `scripts/render_shorts.py` ile Türkçe seslendirme (`edge-tts` veya `--voice kendi_sesin.wav`) + organik SFX + `-14 LUFS` mastering ile YouTube'a yüklemeye hazır MP4 olarak çıkarır.

---

## 🚀 Nasıl Kurulur ve Kullanılır?

### 1) Claude Code / Antigravity / Cursor (Tek Komutla — Tam Otonom MP4 + Visual QA!)
```bash
npx skills add yapayzekamuhendisiai-bit/tr-viral-animasyon-shorts
```
veya `skills/tr-viral-animasyon-shorts/` klasörünü doğrudan `~/.claude/skills/` dizinine kopyalayın.

Gerekli tek seferlik Python paketleri (Visual QA + MP4 render için):
```bash
pip install playwright edge-tts pillow
```
*(Skill otomatik olarak önce 3 tema önerir, seçiminize göre kodu yazar, `qa_contact_sheet.py` ile kendini gözüyle denetler ve `render_shorts.py` ile MP4'ü teslim eder.)*

### 2) Claude Web / Claude Desktop (Kod Yazmadan)
1. Bu repodaki [`tr-viral-animasyon-shorts.zip`](tr-viral-animasyon-shorts.zip) dosyasını indirin.
2. Claude'da **Settings → Capabilities → Skills** (veya yeni bir **Project → Project Knowledge**) bölümüne yükleyin.
3. Yeni bir sohbet açıp konunuzu yazın:
   ```text
   "Gökyüzü neden mavi?" konusunda Türkçe bir YouTube Shorts animasyonu yap.
   ```
   Claude önce 3 görsel tema önerecek, seçtiğiniz temayla sinematik animasyonu üretecektir. Tarayıcıdaki **⬇ Video kaydet** butonuyla videoyu indirebilirsiniz.

### 3) ChatGPT (GPT-6.3 Astra)
[`skills/tr-viral-animasyon-shorts/SKILL.md`](skills/tr-viral-animasyon-shorts/SKILL.md) dosyasını açıp içeriğini kopyalayın; yeni bir **Custom GPT (Talimatlar)** veya sohbetin ilk mesajına yapıştırıp konunuzu yazın.

---

## 📊 90 Kanal & 2.251 Shorts Analizinden Çıkan 5 Temel Bulgu

| Bulgu | Kazananlar | Kaybedenler | Fark |
|---|---|---|---|
| **Süre (U-Eğrisi)** | `16–25 sn` (%18,6 viral) & `56–75 sn` (29.5K med.) | `36–45 sn` Ölüm Vadisi (%10,4 viral, 2.8K med.) | **10x medyan farkı** |
| **Başlık Uzunluğu** | Kısa başlık (`<40 krk`): **26.026** medyan | Uzun başlık (`>70 krk`): **4.500** medyan | **5,8x** |
| **Başlıkta `#Hashtag`** | Hashtag **YOK**: **14.997** medyan | Hashtag **VAR**: **6.314** medyan | **2,4x** |
| **Konuşma Başlangıcı** | Ort. **1,43 sn** (medyan `0.00s`) | Ort. **3,29 sn** | **2,3x daha hızlı giriş** |
| **Renk Doygunluğu** | Dengeli sinematik palet (`Sat: 92`) | Aşırı neon "AI slop" (`Sat: 116`) | Göz yormayan renk kazanıyor |

### Analiz Grafikleri

![Süre Ölüm Vadisi](grafikler/01_sure_olum_vadisi.png)
![Başlık Efsaneleri](grafikler/02_baslik_efsanesi.png)
![Konu Performansı](grafikler/03_konu_performans.png)
![Küçük Kanal Patlama](grafikler/04_kucuk_kanal_patlama.png)
![Kazanan vs Kaybeden Video İçi Analiz](grafikler/05_kazanan_vs_kaybeden_icerik.png)

---

## 📂 Repo İçeriği
- `skills/tr-viral-animasyon-shorts/SKILL.md` — Ana Skill talimat dosyası
- `tr-viral-animasyon-shorts.zip` — Claude Web/Desktop için tek tıkla yüklenebilir paket
- `ANALIZ_RAPORU.md` — Tüm sayısal ve içeriksel araştırma özeti
- `grafikler/` — 5 adet `1920×1080` analiz grafiği

---

📺 **YouTube Kanalı:** Yapay Zeka Mühendisi
