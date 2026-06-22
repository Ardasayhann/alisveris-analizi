# Müşteri Alışveriş Davranışı Analizi

**Yazar:** Arda Sayhan  
**Öğrenci No:** 24 LITT 015  
**Ders:** Veri Analizinde Bilgisayar Programlama 2

🔗 **Canlı Rapor:** https://Ardasayhann.github.io/alisveris-analizi/

## Hakkında

3900 müşterinin alışveriş verisini kullanarak yaş, cinsiyet, kategori, mevsim, abonelik ve indirim gibi değişkenlerin harcama miktarı üzerindeki etkilerini inceleyen bir analiz. Verinin yapay (synthetic) olabileceği ve bu nedenle değişkenler arası ilişkilerin neden zayıf çıktığı raporda dürüstçe ele alınmıştır.

## İçerik

- Tanımsal istatistikler (`describe`, `value_counts`, `groupby`, korelasyon)
- 8 farklı grafik:
  - Histogram, bar, boxplot (matplotlib/seaborn)
  - Korelasyon ısı haritası
  - 2 etkileşimli Plotly grafiği (kategori×cinsiyet ve lokasyon bazlı)
- Veri hazırlığı: sütun adı sadeleştirme, yaş grubu oluşturma
- Bulgular ve sınırlılıklar bölümü

## Veri Kaynağı

Kaggle — Customer Shopping Trends Dataset

## Yerel Çalıştırma

```bash
pip install -r requirements.txt
jupyter notebook notebook/rapor.ipynb
```

## Klasör Yapısı

```
alisveris-analizi/
├── data/
│   └── shopping_trends.csv
├── notebook/
│   └── rapor.ipynb
├── docs/
│   └── index.html        # GitHub Pages bunu yayınlar
├── requirements.txt
├── .gitignore
└── README.md
```
