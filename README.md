# Öğrenci Sınıf Geçme Tahmini (Lojistik Regresyon)

Bu proje, öğrencilerin vize notu, haftalık çalışma saati, devamsızlık sayısı ve önceki dönem ortalamasına göre sınıfı geçip geçmeyeceğini (1: Geçti, 0: Kaldı) tahmin eden bir Makine Öğrenmesi uygulamasıdır.

## Proje Aşamaları
1. **Veri Seti ve Ön İşleme:** `ogrenci_verisi.csv` veri seti yüklenmiş, eksik değer kontrolü yapılmış ve değişkenler `StandardScaler` ile ölçeklendirilmiştir.
2. **Keşifçi Veri Analizi (EDA):** Veri setinin istatistiksel dağılımı incelenmiş; korelasyon matrisinde vize notu ve çalışma saatinin geçme durumuyla güçlü pozitif, devamsızlığın ise negatif ilişkiye sahip olduğu görülmüştür.
3. **Model Eğitimi:** Veri %75 eğitim, %25 test olarak bölünmüş ve Lojistik Regresyon modeli eğitilmiştir.
4. **Model Değerlendirme ve Metrik Yorumlama:**
   - **Accuracy (Doğruluk Skoru):** Test verisindeki öğrencilerin geçme/kalma durumlarının doğru tahmin edilme oranını gösterir.
   - **Precision (Kesinlik):** Modelin "Geçti" olarak tahmin ettiği öğrencilerin gerçekte de sınıfı geçme oranıdır.
   - **Recall (Duyarlılık):** Gerçekte sınıfı geçen öğrencilerin ne kadarının model tarafından doğru yakalandığını ifade eder.
   - **F1-Score:** Precision ve Recall metriklerinin harmonik ortalamasıdır ve modelin dengeli performans gösterdiğini kanıtlar.
