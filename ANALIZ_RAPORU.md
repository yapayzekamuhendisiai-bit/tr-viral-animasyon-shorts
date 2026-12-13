# YouTube Türkiye Animasyon Shorts Veri Analizi Raporu

**Veri Seti:**
- **Keşfedilen Aday Kanal:** 439 → **Ham Veri:** 111 kanal / 2.891 Shorts
- **Temizlenmiş %100 Saf Türkçe Animasyon Seti:** **90 kanal** (79'u `<50K` abone) / **2.251 Shorts** (**1.914** olgun `>=5 gün`)
- **Derin İçerik Analizi (OpenCV + Faster-Whisper):** Aynı **14 özgün animasyon kanalından** en çok patlayan **14 Kazanan** (medyan ~1M izlenme) vs en çok çakılan **14 Kaybeden** (medyan ~1.7K izlenme) — toplam **28 video** kare-kare ve kelime-kelime incelendi.

---

## Videoda Vurgulanacak 6 Çarpıcı Veri Bulgusu

1. **Süre "Ölüm Vadisi" (U-Eğrisi):**
   - `16–25 sn`: **%18,6 viral oranı** (Hızlı vuruş zirvesi)
   - `36–45 sn`: **%10,4 viral oranı**, medyan sadece **2.840** (**Ölüm Vadisi!**)
   - `66–75 sn`: **%17,0 viral oranı**, medyan **29.518** (Hikaye/twist zirvesi!)
2. **Başlık Efsaneleri Çöktü:**
   - **Kısa başlık (`<40 krk`):** `26.026` medyan vs **Uzun başlık (`>70 krk`):** `4.500` medyan (**5,8x fark!**)
   - **Başlıkta `#hashtag` YOK:** `14.997` medyan vs **VAR:** `6.314` medyan (**2,4x fark!**)
   - **Ünlem (`!`) VAR:** `12.543` medyan vs **Soru (`?`) VAR:** `5.916` medyan (**2,1x fark!**)
3. **Küçük Kanalda Milyon İzlenmek Mümkün:**
   - `Çizgi Hayat` (**6.990 abone**): `3.240.550` izlenme (**613x** kanal medyanı)
   - `Arca Studio0` (**4.660 abone**): `2.456.141` izlenme (**25,8x**)
   - `Anlatılmaya Değer` (**1.120 abone**): `1.438.657` izlenme (**236,8x**)
   - `günlükanimasyon` (**2.160 abone**): `1.264.010` izlenme (**116x**)
   - `Hikayedesin` (**189 abone!**): `224.085` izlenme (**52,1x**, **%3,09 yorum oranı**)
4. **Aynı Kanalda 613 Kat Fark Yaratan Senaryo Farkı:**
   - **Kazananlar:** 0.0–0.5 sn'de olayın göbeğine dalıyor (`"Elif, annem bugün gül atmadı."`, `"Futbol topu aslında küptü."`, `"Anne, çorabım delik!"`), somut detaylar veriyor (`07.12`, `2.190 tane`) ve **1–4 kelimelik tokat gibi punchline** ile bitiyor (`"Saydım."`, `"Kocabıyık."`, `"Oğlunuz gitmeyi seçmiş."`).
   - **Kaybedenler:** `"Biliyor muydun?"`, `"Part 5"`, `"Tam hali kanalımda"` diye başlıyor; ilk 3–9 saniye yavaş giriyor; `"Beğendiysen abone ol"`, `"Yorumlara yaz"` veya ahlak dersi/vaazla bitiyor.
5. **Görsel Tempo & "Neon Slop" Sürprizi (OpenCV):**
   - Kazananlarda sahne değişimi daha akıcı (**32,1 kesme/dk**, medyan **1,77 sn/plan**) ve ilk 3 sn hareket enerjisi **%17 daha yüksek** (`13,8` vs `11,8`).
   - **Sürpriz:** Kaybedenlerin renk doygunluğu çok daha yüksek (`Sat 115,7` — ucuz göz yoran neon AI slop), kazananlar ise **dengeli sinematik renk paleti** (`Sat 92,4`) kullanıyor.
6. **Konuşma Hızı & Gecikme (Whisper):**
   - Kazananlarda konuşma ort. **1,43 sn**'de (medyan **0,00 sn**), kaybedenlerde **3,29 sn**'de başlıyor.
   - Kazananlar aceleci değil (**2,09 kelime/sn**), kaybedenler boğucu robotik hızda (**2,28 kelime/sn**).

---

## Dosya Haritası
- **Hazır Claude / GPT Skill:** `skill/tr-viral-animasyon-shorts/SKILL.md`
- **Stüdyo Grafikleri (`1920×1080`):** `grafikler/01..05_*.png`
- **Ham & Temiz Veri:** `data/clean_channels.json`, `data/clean_shorts.json`, `data/deep_analysis_15v15.json`
