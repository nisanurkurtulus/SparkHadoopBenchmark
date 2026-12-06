# Dağıtık Büyük Veri Sistemlerinde İş Yükü Performansı Analizi: Apache Spark ve Apache Hadoop Karşılaştırması

Bu çalışmada, dağıtık büyük veri işleme çerçeveleri olan **Apache Spark** ve **Apache Hadoop MapReduce** performansının farklı veri boyutları ve iş yükü tipleri altında nasıl değiştiği deneysel olarak incelenmiştir.

## Veri Seti ve Deney Ortamı
- **Veri Seti:** E-Commerce Behavior Data from Multi Category Store (`2019-Nov.csv`, toplam `67.501.979` kayıt, `9` sütun)
- **Alt Veri Kümeleri:**
  - **Small:** `100.000` kayıt
  - **Medium:** `500.000` kayıt
  - **Large:** `1.000.000` kayıt
- **Ortam:** Google Colab üzerinde **local mod** (Hadoop tarafında Python tabanlı mapper/reducer ile Hadoop Streaming yaklaşımı)
- **Metrikler:** `latency_seconds`, `records/sec` (throughput), `avg_cpu_percent` ve `max_memory_mb`

## İş Yükleri
- `count`: Toplam kayıt sayma
- `filter_purchase`: `event_type = purchase` koşuluna göre filtreleme
- `groupby_event_type`: Olay türüne göre gruplama
- `revenue_aggregation`: Satın alma kayıtları üzerinden toplam gelir hesaplama
- `skew_groupby`: Veri dağılım dengesizliği oluşturularak gruplama

## Temel Bulgular ve Hipotezler
- **H1 (Küçük ve orta veride düşük gecikme):** Spark tüm iş yüklerinde Hadoop'a göre daha düşük gecikme ve daha yüksek throughput üretmiştir (%100 desteklendi).
- **H2 (Büyük veride stabilite):** `large` veri boyutunda varyasyon katsayısı Hadoop'ta `0,1770`, Spark'ta `0,4194` hesaplanmıştır (desteklendi).
- **H3 (Veri çarpıklığı / skew etkisi):** Hadoop tarafında performans kaybı görülürken, Google Colab local deney ortamında Spark tarafında beklenen yönde bir kayıp oluşmamıştır (yalnızca Hadoop açısından desteklendi).

## Sınırlılıklar
Deneyler Google Colab üzerinde local modda ve alt örneklemlerle yürütüldüğü için sonuçlar çok düğümlü gerçek bir cluster üretim ortamına genellenmemelidir.

## Rapor Dosyası
- Tam metin ve tüm grafikler için: [SPARKHADOOPCOMPARE.pdf](SPARKHADOOPCOMPARE.pdf)

---
Nisanur Kurtuluş
```[cite: 2, 3, 4, 5, 6, 12, 13, 14]

Bunu kaydedip **"tamam"** dersen, ikinci proje olan **Otonom Robotlar İçin Yol Segmentasyonu Tabanlı Karar Destek Sistemi** için yükleme ve açıklama adımlarına geçelim[cite: 16].
