# Video Game Sales — ML Analysis

Video oyunu satış verisi (`vgsales.csv`) üzerinde keşifsel veri analizi ve XGBoost regresyon modeli.

## İçerik

| Bölüm | Konu |
|-------|------|
| 1 | Veri keşfi (EDA) — genel bakış, istatistikler |
| 2 | Eksik değer analizi ve doldurma stratejisi |
| 3 | Aykırı değer analizi (IQR yöntemi) |
| 4 | Kategorik değişken analizi |
| 5 | Feature engineering — 4 yeni değişken üretimi |
| 6 | XGBoost modeli — baseline vs. engineered features |
| 7 | Model müdahalesi ve karşılaştırmalı değerlendirme |

## Veri Seti

- **Kaynak:** [vgsales.csv](vgsales.csv) — 16,598 oyun kaydı, 11 sütun
- **Hedef değişken:** `Global_Sales` (milyon adet)
- **Özellikler:** Platform, Genre, Publisher, Year + 4 türetilmiş feature

## Üretilen Featurelar

- `genre_tier` — tür bazlı satış potansiyeli (0/1/2)
- `publisher_known` — yayıncı bilgisi var mı (0/1)
- `publisher_game_count` — yayıncının toplam oyun sayısı
- `platform_type` — taşınabilir / konsol / PC (0/1/2)

## Sonuçlar

| Model | Feature Sayısı | RMSE | R² |
|-------|---------------|------|----|
| Baseline | 4 (ham) | 1.9820 | %6.5 |
| Ana model | 8 (engineered) | 1.9741 | %7.2 |
| Müdahale sonrası | 6 | 1.9761 | %7.1 |

## Kullanılan Teknolojiler

`Python` · `XGBoost` · `scikit-learn` · `pandas` · `matplotlib` · `seaborn`

## Kaggle

[Notebook'u Kaggle'da görüntüle](https://www.kaggle.com/code/tarkferitnal/notebookc2dff46db5)
