# QGIS ile Buffer Analizi

## Nerede karşılaştım?

CBS dersinde Sakarya'daki mahallelerin hastanelere erişilebilirliğini inceleyen projemi hazırlarken buffer analiziyle karşılaştım.

## Ne öğrendim?

Buffer analizinin belirli bir konumun çevresinde, seçilen mesafeye göre tampon bölge oluşturduğunu öğrendim. Projemde hastanelerin çevresinde 500, 1000 ve 2000 metrelik bölgeler oluşturdum.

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
