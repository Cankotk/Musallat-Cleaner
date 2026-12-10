# Musallat Cleaner

Musallat / Gülkızı benzeri USB ve harici disk solucanlarının bıraktığı sahte `.exe` kopyalarını tarayan Windows aracı.

## Ne yapar?
- Seçilen sürücü veya klasörü tarar.
- Bilinen Musallat/Gülkızı benzeri imzaları tespit eder:
  - `132608 byte` boyutundaki şüpheli kopyalar
  - `2011-01-04 15:49:16` zaman damgasına sahip bilinen kopya imzası
  - Klasör adıyla aynı görünen sahte `.exe` dosyaları
  - `Musallat.exe` / `Gulkiz.exe` gibi bilinen adlar
- Varsayılan olarak **sadece tarama** yapar, hiçbir dosyayı silmez.
- İsterseniz bulunan dosyaları temizleme seçeneği sunar (silmeden önce onay ister).
- Sonuçları CSV rapor olarak kaydedebilir.

## İndirme
- [MusallatCleaner.exe](./MusallatCleaner.exe)

## Kullanım
1. `MusallatCleaner.exe` dosyasını indirin.
2. Programı açın.
3. Taranacak sürücü veya klasörü seçin (örnek: `D:\`).
4. **Tara** butonuna basın.
5. Şüpheli dosyalar listelenirse, dilerseniz **Bulunanları Temizle** ile silin.
   - Silme işlemi için onay istenir.

## Güvenlik Notları
- Program varsayılan olarak silme yapmaz.
- Temizlik öncesi önemli dosyalarınızı yedekleyin.
- Bu araç bilinen Musallat/Gülkızı benzeri kopya imzalarını hedefler; tüm kötü amaçlı yazılımları tespit etmeyi garanti etmez.
- Şüpheli dosyaları çalıştırmayın.
- Temizlik sonrası Windows Defender veya güncel bir antivirüs ile tam tarama önerilir.

## Lisans
MIT
