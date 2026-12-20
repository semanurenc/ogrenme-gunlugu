# QGIS ile Buffer Analizi

## Nerede karşılaştım?

Coğrafi Bilgi Sistemleri dersinde Sakarya'daki mahallelerin hastanelere uzaklığını inceleyen projemi hazırlarken buffer analiziyle karşılaştım.


## Ne öğrendim?

Buffer analizinin belirli bir mesafede tampon bölge oluşturmak için kullanıldığını öğrendim. Projemde hastanelerin etrafında 500, 1000 ve 2000 metrelik tampon bölgeler oluşturdum. Böylece hastanelere yakın olan alanları haritada görebildim.

Mesafeleri metre cinsinden hesaplayabilmek için uygun koordinat sistemini kullandım. Birbiriyle çakışan bölgeleri birleştirmek için Dissolve seçeneğini işaretledim.

## Örnek

```
Girdi katmanı: hastaneler_utm
Mesafe: 500 metre
Dissolve: Açık
Çıktı: buffer_500m.gpkg
```

Bu işlem sonucunda hastanelerin 500 metre çevresindeki alanları harita üzerinde görebildim. Bu mesafe kuş uçuşu mesafedir, gerçek yol mesafesi değildir.

## Kaynak

[QGIS Resmi Dokümantasyonu - Buffer](https://docs.qgis.org/3.44/en/docs/user_manual/processing_algs/qgis/vectorgeometry.html#buffer)
