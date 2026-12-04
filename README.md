# 🎓 Öğrenci Başarı ve Sınıf Geçme Tahmini (Lojistik Regresyon)

Bu proje, öğrencilerin akademik ve devamlılık verilerini kullanarak dönem sonunda **sınıfı/okulu geçip geçmeyeceğini (1: Geçti, 0: Kaldı)** tahmin eden bir Makine Öğrenmesi (Sınıflandırma) uygulamasıdır.

---

## 📂 Kullanılan Veri Seti ve Özellikler

Projede `ogrenci_verisi.csv` veri seti kullanılmıştır. Veri setinde yer alan değişkenler şunlardır:
* **Vize_Notu:** Öğrencinin vize sınavından aldığı puan.
* **Calisma_Saati:** Öğrencinin haftalık ortalama ders çalışma süresi (saat).
* **Devamsizlik:** Dönem boyunca yapılan toplam devamsızlık gün sayısı.
* **Onceki_Ortalama:** Öğrencinin önceki dönemlerden gelen genel not ortalaması (AGNO).
* **Gecti_Mi (Hedef Değişken):** Öğrencinin sınıf geçme durumu (`1` = Geçti, `0` = Kaldı).

---

## ⚙️ Proje Aşamaları

### 1. Veri Seti ve Ön İşleme (Data Preprocessing)
* Veri seti yüklenmiş ve eksik değer (`NaN`) kontrolü yapılarak veri temizliği sağlanmıştır.
* Lojistik Regresyon algoritmasının değişken büyüklüklerinden etkilenmemesi ve doğru ağırlıklandırma yapabilmesi için tüm sayısal özellikler **`StandardScaler`** ile standartlaştırılmıştır.

### 2. Keşifçi Veri Analizi (EDA)
* Veri setinin temel istatistiksel özetleri (`ortalama`, `standart sapma`, `min-max` değerleri) incelenmiştir.
* **Sınıf Dağılım Grafiği** ve **Korelasyon Isı Haritası (Heatmap)** oluşturulmuştur. Analiz sonucunda sınıf geçme durumuyla en yüksek pozitif ilişkiye **Vize Notu** ve **Önceki Ortalama** değişkenlerinin sahip olduğu, **Devamsızlık** arttıkça ise geçme ihtimalinin güçlü biçimde düştüğü gözlemlenmiştir.

### 3. Model Eğitimi ve Uygulama
* Veri seti **%75 Eğitim (Train)** ve **%25 Test** olacak şekilde ikiye ayrılmıştır.
* Sınıflandırma problemi kapsamında **Lojistik Regresyon (Logistic Regression)** modeli kurulmuş ve ölçeklendirilmiş eğitim verisi ile eğitilmiştir.

### 4. Model Değerlendirme ve Metrik Yorumlama
Modelin performansı test verisi üzerinde değerlendirilmiş ve **Karmaşıklık Matrisi (Confusion Matrix)** ile görselleştirilmiştir:
* **Accuracy (Doğruluk Skoru):** Modelin test verisindeki tüm öğrencilerin geçme/kalma durumlarını doğru tahmin etme oranını gösterir.
* **Precision (Kesinlik):** Modelin *"Geçti"* olarak sınıflandırdığı öğrencilerin gerçekte de sınıfı geçme oranıdır. Yanlış pozitif tahminlerin ne kadar düşük olduğunu gösterir.
* **Recall (Duyarlılık):** Gerçekte sınıfı geçen öğrencilerin ne kadarının model tarafından doğru yakalandığını ifade eder.
* **F1-Score:** Precision ve Recall metriklerinin harmonik ortalamasıdır; modelin her iki sınıf (Geçti / Kaldı) arasında dengeli ve kararlı bir tahmin performansı sunduğunu kanıtlar.

---

## 🛠️ Kullanılan Teknolojiler
* **Dil:** Python 3
* **Kütüphaneler:** `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`
* **Geliştirme Ortamı:** Google Colab
