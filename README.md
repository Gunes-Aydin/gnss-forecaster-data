# GNSS Forecaster — Veri Dosyaları

[GNSS Forecaster](https://github.com/karakalemgeo/) Android uygulamasının
açılışta çektiği yardımcı veri dosyaları. App'in kendisi bu repo'ya bağımlı
değil — internet yoksa veya bu dosya 404 dönerse, uygulama yerleşik
fallback'lerle çalışmaya devam eder.

## Dosyalar

### `glonass_slot_table.json`
GLONASS uyduları için NORAD katalog ID → orbital slot (1..24) eşlemesi. App
skyplot etiketlerinde "R07" gibi RINEX 3 stilinde göstermek için kullanır.

**Şema:**
```json
{
  "generated": "ISO 8601 timestamp",
  "source": "kaynak adı (referans)",
  "entries": [
    { "norad": 32275, "slot": 7, "name": "COSMOS 2456 (GLONASS-M)" },
    ...
  ]
}
```

**Parser kuralları:**
- `entries` zorunlu; diğerleri opsiyonel
- `norad` > 0 ve `slot` ∈ [1..24] olmayan kayıtlar sessizce atlanır
- `name` bilgi amaçlıdır, app kullanmıyor
- Yorumlu alanlar (`_note` vb.) JSONObject.opt ile atlanır

## Güncelleme süreci

GLONASS filosu zaman içinde değişir (yedek aktifleşir, eski uydu emekli olur,
yeni fırlatma vb.). Tablo en az ayda bir aşağıdaki kaynaklardan tazelenebilir:

1. **IGS SINEX (`igs.snx`)** — `https://files.igs.org/pub/station/general/`
   — antenna PCO/PCV bilgisi içerir, NORAD↔slot türetilebilir.
2. **Russian IAC** — `https://www.glonass-iac.ru/en/sostavOG/`
   — operasyonel filo durumu HTML tablosu.
3. **CelesTrak GP** — `https://celestrak.org/NORAD/elements/gp.php?GROUP=glo-ops&FORMAT=json`
   — NORAD katalog (slot bilgisi YOK; sadece çapraz doğrulama için).

Tipik akış:
```
IGS .snx indir → GLONASS bloklarını çıkar → NORAD↔slot eşlemesini al →
  bu repo'daki glonass_slot_table.json'u güncelle → commit + push
```

## Lisans

Bu repo'daki veri dosyaları kamu erişimli kaynaklardan derlenmiştir, telif
hakkı içermez. CC0 ile lisanslanmıştır.
