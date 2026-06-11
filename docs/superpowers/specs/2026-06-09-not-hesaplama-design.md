# Üniversite Not Hesaplama Uygulaması — Tasarım Spec

**Tarih:** 2026-06-09  
**Platform:** Tek HTML dosyası (vanilla JS + CSS, sıfır dependency)  
**Depolama:** Browser LocalStorage  

---

## 1. Amaç

Üniversite öğrencilerinin dönem bazlı derslerini ve notlarını kaydedebileceği; YANO ve GANO hesaplayabileceği; hedef GPA takibi ve istatistik görüntüleyebileceği offline-first web uygulaması. Mevcut 5 dönemin verisi başlangıçta HTML'e gömülü gelir.

---

## 2. Veri Modeli

### LocalStorage Anahtarı: `not-hesaplama-data`

```json
{
  "semesters": [
    {
      "id": "uuid-string",
      "name": "2023-2024 Güz Yarıyılı",
      "courses": [
        {
          "id": "uuid-string",
          "code": "3311151",
          "year": 2024,
          "name": "MATEMATİK-1",
          "credits": 6,
          "grade": "BB",
          "exempt": false
        }
      ]
    }
  ]
}
```

### Not Tablosu

| Harf | Katsayı | Hesaba Katılır |
|------|---------|----------------|
| AA   | 4.0     | Evet           |
| BA   | 3.5     | Evet           |
| BB   | 3.0     | Evet           |
| CB   | 2.5     | Evet           |
| CC   | 2.0     | Evet           |
| DC   | 1.5     | Evet           |
| DD   | 1.0     | Evet           |
| FF   | 0.0     | Evet           |
| G    | —       | Hayır (Geçer)  |
| Muaf | —       | Hayır (Muaf)   |

### Özel Not Durumları

- **G (Geçer):** Sadece staj/pratik derslerde kullanılır. Kredi ve katsayısı GANO hesabına dahil edilmez (ne bölünene ne bölene eklenir).
- **Muaf:** Dışarıdan tanınan ders. GANO hesabına dahil edilmez.

### Tekrar Edilen Ders Kuralı

Aynı ders kodu birden fazla dönemde görünüyorsa (örn. MATEMATİK-2: 2023-2024 Bahar FF, 2024-2025 Bahar BB):
- Yalnızca **en son alınan dönemin notu** GANO hesabına katılır
- Önceki dönemdeki eski not ve kredisi GANO hesabından **tamamen çıkarılır**
- Eski not yine o dönemin listesinde görünür (görsel kayıt olarak), ancak hesapta `excluded: true` işaretlenir

Veri modelindeki `excluded` alanı bu durumu temsil eder:
```json
{ "code": "3311251", "grade": "FF", "excluded": true }
```

Tekrar tespiti: Tüm dönemler taranarak aynı `code` değerine sahip birden fazla ders varsa, kronolojik olarak en son olanı geçerli kabul edilir, öncekiler `excluded: true` yapılır.

### Hesaplama Formülleri

- **YANO** = Σ(kredi × katsayı) / Σkredi — `excluded: false` ve `grade` hesaba katılır (G ve Muaf hariç) dersler dahil
- **GANO** = Σ(tüm dönem: kredi × katsayı) / Σ(tüm dönem kredileri) — aynı kural (`excluded: false`, G ve Muaf hariç)

### Tablo Sütunları (uygulama arayüzü)

| Ders Kodu | Yıl | Ders Adı | Kredi | Harf | Katsayı |
|-----------|-----|----------|-------|------|---------|

Katsayı sütunu otomatik hesaplanır, düzenlenemez.

---

## 3. Başlangıç Verisi (Gömülü)

Uygulama ilk açıldığında LocalStorage boşsa aşağıdaki veri yüklenir.

### 2023-2024 Güz Yarıyılı — YANO: 2.63

| Kod     | Yıl  | Ders Adı                                  | Kredi | Harf |
|---------|------|-------------------------------------------|-------|------|
| 3311151 | 2024 | MATEMATİK-1                               | 6     | BB   |
| 3311152 | 2024 | FİZİK-1                                   | 6     | BB   |
| 3311153 | 2024 | TÜRK DİLİ 1                               | 2     | BB   |
| 3311154 | 2024 | ATATÜRK İLKELERİ VE İNKILAP TARİHİ-1     | 2     | CB   |
| 3311155 | 2024 | YABANCI DİL-1                             | 2     | CB   |
| 3311156 | 2024 | BİLGİSAYAR MÜHENDİSLİĞİNE GİRİŞ          | 4     | DC   |
| 3311157 | 2024 | İŞ SAĞLIĞI VE GÜVENLİĞİ-1                | 2     | BB   |
| 3311158 | 2024 | LİNEER CEBİR                              | 6     | CB   |

### 2023-2024 Bahar Yarıyılı — YANO: 2.43

| Kod     | Yıl  | Ders Adı                                  | Kredi | Harf |
|---------|------|-------------------------------------------|-------|------|
| 3311251 | 2024 | MATEMATİK-2                               | 6     | FF   |
| 3311252 | 2024 | FİZİK-2                                   | 6     | BB   |
| 3311253 | 2024 | TÜRK DİLİ 2                               | 2     | BB   |
| 3311254 | 2024 | ATATÜRK İLKELERİ VE İNKILAP TARİHİ 2     | 2     | BB   |
| 3311255 | 2024 | YABANCI DİL 2                             | 2     | BB   |
| 3311256 | 2024 | PROGRAMLAMA DİLİ-1                        | 4     | BA   |
| 3311257 | 2024 | İŞ SAĞLIĞI VE GÜVENLİĞİ-2                | 2     | AA   |
| 3311258 | 2024 | AYRIK MATEMATİK                           | 6     | CB   |

### 2024-2025 Güz Yarıyılı — YANO: 3.50

| Kod     | Yıl  | Ders Adı                                  | Kredi | Harf |
|---------|------|-------------------------------------------|-------|------|
| 3311351 | 2025 | NESNEYE YÖNELİK PROGRAMLAMA DİLİ         | 4     | CB   |
| 3311352 | 2025 | İŞLETİM SİSTEMLERİ                        | 4     | BA   |
| 3311353 | 2025 | MANTIK DEVRELERİ-1                        | 4     | AA   |
| 3311354 | 2025 | VERİ YAPILARI VE UYGULAMALARI             | 4     | BA   |
| 3311355 | 2025 | ELEKTRONİK DEVRE ELEMANLARI VE ÖLÇME     | 4     | AA   |
| 3311356 | 2025 | SAYISAL YÖNTEMLER                         | 5     | BA   |
| 3311357 | 2025 | İSTATİSTİK VE OLASILIK                    | 5     | BA   |

### 2024-2025 Bahar Yarıyılı — YANO: 2.71

| Kod     | Yıl  | Ders Adı                                  | Kredi | Harf |
|---------|------|-------------------------------------------|-------|------|
| 3311251 | 2025 | MATEMATİK-2                               | 6     | BB   |
| 3311451 | 2025 | MÜHENDİSLİK MATEMATİĞİ                   | 7     | CB   |
| 3311452 | 2025 | PROGRAMLAMA DİLİ-2                        | 4     | BB   |
| 3311453 | 2025 | MANTIK DEVRELERİ-2                        | 4     | CC   |
| 3311454 | 2025 | VERİTABANI YÖNETİM SİSTEMLERİ            | 5     | CC   |
| 3311455 | 2025 | YAZILIM MÜHENDİSLİĞİ                      | 4     | CB   |
| 3311456 | 2025 | MOBİL PROGRAMLAMA                         | 4     | BA   |
| 3311471 | 2025 | GÖNÜLLÜLÜK ÇALIŞMALARI                    | 2     | AA   |
| 3311852 | 2025 | STAJ 1                                    | 5     | G    |

### 2025-2026 Güz Yarıyılı — YANO: 2.88

| Kod     | Yıl  | Ders Adı                                  | Kredi | Harf |
|---------|------|-------------------------------------------|-------|------|
| 3311551 | 2026 | MİKROİŞLEMCİLER VE MİKRODENETLEYİCİLER   | 5     | DC   |
| 3311552 | 2026 | PROGRAMLAMA DİLİ-3                        | 5     | CC   |
| 3311553 | 2026 | VERİ HABERLEŞMESİ VE AĞLAR               | 5     | BB   |
| 3311554 | 2026 | TEKNİK İNGİLİZCE                          | 3     | AA   |
| 3311564 | 2026 | BİYOMEDİKAL SİSTEMLER                     | 4     | AA   |
| 3311568 | 2026 | VERİ MADENCİLİĞİ                          | 4     | AA   |
| 3311570 | 2026 | VERİTABANI PROGRAMLAMA                    | 4     | CB   |

---

## 4. Mimari

Tek `index.html` dosyası:

```
index.html
├── <style>   — tüm CSS (dark theme)
├── <body>    — HTML iskelet + 4 sekme
└── <script>
    ├── DEFAULT_DATA  — gömülü başlangıç verisi
    ├── storage       — LocalStorage okuma/yazma
    ├── calc          — YANO, GANO, hedef hesaplamaları
    ├── render        — DOM güncelleme
    └── handlers      — kullanıcı etkileşimleri
```

**State:** Tek global `state` objesi. Her değişiklikte LocalStorage güncellenir + DOM yeniden render edilir.

---

## 5. Ekranlar & Sekmeler

### Sekme 1 — Dönemler

- Sol panel: Dönem listesi + "Yeni Dönem" butonu
- Sağ panel: Seçili dönemin ders tablosu
  - Sütunlar: Ders Kodu | Yıl | Ders Adı | Kredi | Harf | Katsayı | [Sil]
  - Alt: "Ders Ekle" butonu
  - Üst: Dönem adı + YANO (anlık)
- Inline düzenleme: Hücreye tıklayınca input/dropdown açılır
- Dönem silme: Onay dialogu

### Sekme 2 — GANO

- Özet tablo: Dönem | Ders Sayısı | Toplam AKTS | YANO
- Büyük GANO sayısı + harf karşılığı
  - AA: 3.50–4.00 | BA: 3.00–3.50 | BB: 2.50–3.00 | CB: 2.00–2.50
  - CC: 1.50–2.00 | DC: 1.00–1.50 | DD: 0.50–1.00 | FF: 0.00–0.50

### Sekme 3 — Hedef

- "Hedef GANO'm:" inputu
- "Bu dönem kaç AKTS alıyorum:" inputu
- Sonuç: "X kredi × Y katsayı ortalaması gerekiyor"
- Ulaşılabilir (yeşil) / 4.0 ile bile mümkün değil (kırmızı)
- Formül: `gerekliKatsayı = (hedef × (mevcutKredi + kalanKredi) − mevcutGANO × mevcutKredi) / kalanKredi`

### Sekme 4 — İstatistik

- Özet kartlar: En yüksek YANO'lu dönem | En düşük YANO'lu dönem | Toplam AKTS
- Dönem YANO trendi: yatay bar chart (CSS, saf)
- Harf dağılımı: AA kaç ders, BB kaç ders... (CSS bar chart)

---

## 6. UI Stili

- **Tema:** Dark mode (bg: #0f172a, kart: #1e293b, border: #334155)
- **Accent:** #3b82f6 (mavi)
- **Başarı/uyarı/hata:** #22c55e / #eab308 / #ef4444
- **Font:** system-ui, sans-serif
- **Border-radius:** 8px
- **Responsive:** >768px 2 kolon, mobil tek kolon

---

## 7. Kapsam Dışı

- Kullanıcı girişi / hesap sistemi
- Bulut senkronizasyon
- PDF/Excel export
- Özelleştirilebilir not katsayıları
- Sınav notu girişi (Ara Sınav, Final vb.)
- Yerel kredi (sadece AKTS)
