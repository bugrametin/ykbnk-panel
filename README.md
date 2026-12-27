# Makro göstergeler ve YKBNK paneli

Türkiye'nin temel makroekonomik göstergelerini Yapı Kredi Bankası (YKBNK) hissesiyle bir araya getiren analiz paneli. İlk sürümü Power BI ile hazırlandı, bu depoda tarayıcıda açılan güncel sürümü var.

**Canlı panel:** https://bugrametin.github.io/ykbnk-panel/

**Power BI sürümü (veriler Haziran 2026):** [Raporu aç](https://app.powerbi.com/view?r=eyJrIjoiNDU2MmFjZTgtZGNhMS00ZDgxLWJlMmMtNGZkMjFlMjBkNjc3IiwidCI6IjgxYWMzZmNiLTBlMzQtNDJmNS1iZThlLTdiOGQyMjg2MGUxYiIsImMiOjl9)

![Genel görünüm](1-genel-gorunum.png)

## Öne çıkan bulgular

- YKBNK'nin BIST100'e göre betası 2000'den beri 1,22, son 250 işlem gününde 1,42 (4 Haziran 2026'ya kadar).
- Net kâr 2026'nın ilk çeyreğinde 20,3 milyar TL iken ikinci ve üçüncü çeyreklerde 10,7 milyar TL oldu.
- Haziran başından 25 Aralık 2026'ya kadar YKBNK %5,8, BIST100 %20,2 geriledi.

## Sayfalar

| Sayfa | İçerik |
|---|---|
| Genel görünüm | YKBNK, BIST100, USD/TRY, altın, politika faizi |
| Makroekonomik analiz | Enflasyon, faizler, getiri eğrisi, altın, GSYH büyümesi |
| YKBNK şirket analizi | Fiyat, beta, P/D, çeyreklik net kâr, ROE, ROA, yabancı para kredi/mevduat oranı |
| Veri ve kaynaklar | Her değerin tarihi ve kaynağı |

![Makroekonomik analiz](2-makroekonomik-analiz.png)

![YKBNK şirket analizi](3-ykbnk-sirket-analizi.png)

## Yöntem

- **Veri hazırlama:** Power Query ile dosyalar birleştirildi, yinelenen tarihler silindi, tarih ve ondalık biçimleri düzeltildi.
- **Beta:** YKBNK ve BIST100 günlük getirilerinin kovaryansının BIST100 getiri varyansına oranı.
- **Çeyreklik net kâr:** Bankanın yıl başından itibaren kümülatif açıkladığı kârdan dönem farkı alınarak hesaplandı.

## Veri

TCMB EVDS, TÜİK, Investing.com ve Yapı Kredi Yatırımcı İlişkileri. Günlük seriler 4 Haziran 2026'da bitiyor. Aralık 2026 değerleri sonradan tek nokta olarak eklendi, aradaki boşluk grafiklerde kesikli çizgiyle gösteriliyor.

## Hazırlayanlar

Buğra Metin Özdemir, Arda Aras, Emre Çakır. Power BI paneli bir üniversite grup projesidir. Web sürümü ve Aralık 2026 güncellemesi Claude yardımıyla hazırlandı.

Bu çalışma yatırım tavsiyesi değildir.
