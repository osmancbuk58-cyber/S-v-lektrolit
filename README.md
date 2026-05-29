# Sıvı · Cep

Pediatrik sıvı & elektrolit hesap aracı. 7 modül — idame, defisit, şok, hiper Na, hipo Na, K replasmanı, Mg/Ca/P.

Tek HTML dosyası. Build yok. GitHub Pages'a doğrudan deploy.

## Modüller

| Modül | Ne yapar |
| --- | --- |
| **İdame** | Holliday-Segar (4-2-1). Ek faktör (ateş, takipne, restriksiyon) seçilebilir. Sıvı tipi önerisi (izotonik). |
| **Defisit** | %3–15 dehidratasyon × kilo. 24 / 48 / 72 saat planı. İdame ile birleştirir. |
| **Şok** | 10/20 mL/kg bolus. Kümülatif tablo. 40 ve 60 mL/kg eşiklerinde inotrop önerisi. |
| **Hiper Na** | Adrogue-Madias. Yaşa göre TBW (yenidoğan 0.75 / süt çocuğu 0.7 / çocuk 0.6). İnfüzat seçimi (D5W, D5 ¼/½ NS, %0.9 NaCl, manuel). 10–12 mEq/24h üst sınır uyarısı. |
| **Hipo Na** | Akut semptomatik (%3 NaCl bolus 3–5 mL/kg) ve kronik asemptomatik (Adrogue-Madias ile yavaş, 8 mEq/24h ODS uyarısı). |
| **K** | mEq/kg × süre. Periferik (max 40 mEq/L) vs santral (max 80 mEq/L). Hız uyarıları (0.3 vs 1 mEq/kg/sa). Min dilüsyon hacmi. |
| **Mg / Ca / P** | MgSO4 (%15 ve %50 ampul hacmi). Ca glukonat / klorür (elementer Ca). K/Na fosfat (yan iyon yükü görünür). |

## Klinik referanslar

- Holliday MA, Segar WE. Pediatrics 1957
- AAP Clinical Practice Guideline 2018 — Maintenance IV Fluids (izotonik tercih)
- Adrogue HJ, Madias NE. NEJM 2000
- PALS 2020 + Surviving Sepsis Campaign — Pediatric 2020 (şok bolusu, inotrop eşiği)
- ESPN/ISPN guidelines (hiper/hipo Na pediatri)

## Kullanım

```bash
git clone https://github.com/<kullanıcı>/sivi-cep.git
cd sivi-cep
# index.html'i tarayıcıda aç
```

GitHub Pages: Settings → Pages → main / (root) → Save. Adres: `https://<kullanıcı>.github.io/sivi-cep/`

Telefonda PWA: Safari/Chrome → Paylaş → Ana Ekrana Ekle.

## Sorumluluk

Karar destek aracı. Klinik karar, doz kontrolü ve hasta bağlamı esastır. Hesap formülleri ilk-litre tahminleridir; ongoing kayıplar, fizyolojik kompansasyon ve hasta-spesifik bağlam dahil değildir. Lokal protokol önceliklidir.

## v0.2 ileride

- [ ] DKA modülü (ISPAD 2022 — saat saat plan, K-bazlı insülin, beyin ödemi izlem)
- [ ] Yenidoğan sıvı protokolleri (gestasyon haftası bazlı, ilk 48 saat)
- [ ] Bikarbonat replasmanı
- [ ] Kayıp replasmanı (NG, drenaj, ileostomi)
- [ ] Hesap geçmişi (localStorage)
