# Müşteri Memnuniyeti Analizi

Müşteri memnuniyeti verisi üzerinde veri ön işleme, keşifsel veri analizi (EDA) ve temel `LogisticRegression` sınıflandırma adımlarını içeren uçtan uca çalışma.

## Proje Yapısı
- `DataPreprocessing.ipynb`: CSV ayırıcı/sütun adı temizliği, eksik değer doldurma ve aykırı değer kontrolleri.
- `EDA.ipynb`: `SatisfactionScore` odağında yaş, gelir, ülke, sadakat seviyesi ve cinsiyet görselleştirmeleri.
- `Model.ipynb`: `train_test_split` sonrası temel `LogisticRegression` eğitimi ve değerlendirmesi.

## Kullanılan Kütüphaneler
- `pandas`, `numpy`
- `matplotlib`, `seaborn`
- `scikit-learn`

## Veri Notu
Ham ve temizlenmiş veri dosyaları (`customer_feedback_satisfaction`, `cleaned_customer_satisfaction`) depo boyutunu korumak amacıyla yerelde tutulmaktadır ve GitHub’a yüklenmemiştir.

## Notlar ve İyileştirme Alanları
- `DataPreprocessing.ipynb` ve `EDA.ipynb` tarafında CSV okuma sonrası sütun adları ve sayısal tip dönüşümleri (`pd.to_numeric`) kontrol edilmelidir.
- `Model.ipynb` eğitiminde yakınsama uyarılarını önlemek için `StandardScaler` + `Pipeline` ve gerekirse `max_iter` artışı uygulanabilir.
