# Weather-Based Outfit Recommender 👗🌤️

Hava durumuna göre kıyafet kombinleri öneren bir Machine Learning projesi.

## Proje Hakkında

Sıcaklık, nem, rüzgar ve yağış bilgilerini girerek 3 farklı kombin önerisi alabilirsiniz. Proje, K-Means kümeleme algoritması ile hava durumunu 4 tipe ayırıyor ve her tipe özel kombinler sunuyor.

## Nasıl Çalışır?

```python
kombin_oner(sicaklik=35, nem=30, ruzgar=10, yagis=0)
```

```
🌡️ Hava Durumu: Sıcak
✨ KOMBİN ÖNERİLERİ:

Kombin 1 ☀️
• Beyaz keten gömlek
• Bej keten şort
• Hasır şapka & güneş gözlüğü
...
```

## Hava Tipleri

| Tip | Özellik |
|---|---|
| ☀️ Sıcak | Yüksek sıcaklık, düşük nem |
| 🌧️ Yağmurlu | Yüksek yağış, yüksek nem |
| 🌬️ Rüzgarlı | Yüksek rüzgar hızı |
| 🌤️ Ilıman | Orta sıcaklık, düşük yağış |

## Kullanılan Teknolojiler

- Python 3
- NumPy & Pandas
- Scikit-learn (K-Means, StandardScaler)
- Matplotlib

## Öğrendiklerim

- Unsupervised Learning nedir — etiketsiz veriyle öğrenme
- K-Means kümeleme algoritması
- Elbow Method ile optimal küme sayısı bulma
- StandardScaler ile normalizasyon
- Gerçek hayat problemi → ML çözümü
