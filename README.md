# Sedushot

**Sedushot**, Windows için geliştirilmiş, Lightshot benzeri hızlı, akıcı ve modern bir ekran görüntüsü alma, düzenleme ve renk yakalama uygulamasıdır.

> **Telif Hakkı & Lisans:** Bu proje **All Rights Reserved (Tüm Hakları Saklıdır)** lisansı ile korunmaktadır. İzinsiz kopyalanması, yeniden markalanması, dağıtılması veya ticari amaçla kullanılması yasaktır. Detaylar için [LICENSE](LICENSE) dosyasına bakınız.

## Özellikler

- **Modern Mini Menü:** Windows 11 uyumlu koyu tema, sürüklenebilir kompakt arayüz, tek tıkla yakalama modları ve sistem tepsisi entegrasyonu.
- **Yakalama Modları:**
  - **Alan Seç ve Yakala** (`PrintScreen` veya `Ctrl+Shift+S`)
  - **Tam Ekran Yakalama**
  - **Aktif Pencere Yakalama** (gölge kenarları olmadan temiz pencere kırpma)
  - **Gecikmeli Yakalama** (`1–15 sn` ayarlanabilir geri sayım)
  - **Piksel Büyüteci & HEX Renk Seçici** (`C` tuşu ile imleç altındaki rengi panoya kopyalama)
- **Zengin Çizim & Düzenleme Araçları:**
  - Kalem, Çizgi, Ok, Dikdörtgen, Elips/Daire, İşaretleyici (Highlighter), Metin, Adım Numaralandırma (`1, 2, 3...`), Bulanıklaştır (Gizle)
  - `Shift` ile düz çizgi/ok ve tam kare/daire çizimi
  - Geri Al (`Ctrl+Z`) ve Yinele (`Ctrl+Y`)
  - Fare tekerleği ile anlık çizgi kalınlığı ayarı
- **Hızlı Eylemler:**
  - Panoya Kopyala (`Ctrl+C` / Çift Tık / `Enter`)
  - Hızlı Kaydet (`Ctrl+Q`) & Farklı Kaydet (`Ctrl+S` — PNG, JPG, BMP)
  - Ekrana Sabitle (Pin) — sürüklenebilir, ölçeklenebilir, şeffaflık ayarlı pencere
  - Yazdır (`Ctrl+P`)
- **Yüksek Performans:** Ön-işlenmiş karartma önbelleği, çoklu monitör ve Per-Monitor V2 yüksek DPI desteği.

## Kısayollar

| Kısayol | İşlev |
| --- | --- |
| `PrintScreen` / `Ctrl+Shift+S` | Alan seçerek yakala |
| `C` *(seçim öncesi)* | İmleç altındaki HEX renk kodunu kopyala |
| `Shift` + Çizim | 0°/45°/90° hizalı çizgi/ok veya tam kare/daire |
| `Ctrl+C` / `Enter` / Çift Tık | Panoya kopyala |
| `Ctrl+Q` | Kayıt klasörüne hızlı kaydet |
| `Ctrl+S` | Farklı kaydet |
| `Ctrl+Z` / `Ctrl+Y` | Geri al / Yinele |
| `Ctrl+A` | Tüm ekranı seç |
| `Fare Tekerleği` | Çizgi kalınlığını değiştir |
| `ESC` | İptal / Kapat |

## Derleme (Geliştirici)

```powershell
dotnet build Sedushot.csproj -c Release -o dist
```

---
Copyright © 2026 **Sedushot**. Tüm Hakları Saklıdır.
