# 🛒 Online Shoppers Purchasing Intention Prediction (SaleScope - E-Ticaret Zekası)

Bu proje, e-ticaret sitelerindeki kullanıcı davranışlarını, web sayfası etkileşimlerini ve oturum loglarını analiz ederek ziyaretçilerin satın alma niyetlerini (**Revenue**) tahmin etmeyi ve bu doğrultuda veri odaklı pazarlama/satış stratejileri geliştirmeyi amaçlayan endüstriyel bir Makine Öğrenmesi (ML) ve Karar Destek Sistemidir.

Proje, **CRISP-DM** metodolojisini izleyerek; Keşifsel Veri Analizi (EDA), Veri Hazırlama (DataPrep), Model Eğitimi (Modeling) ve Dağıtım (Deployment/Streamlit App) aşamalarını uçtan uca kapsar.

---

## 🎯 Projenin İş Problemi ve Hedefleri

E-ticaret dönüşüm (conversion) hunisinde en büyük maliyetlerden biri, satın alma niyeti olan ancak sitenizi sipariş vermeden terk eden kullanıcıları (False Negatives) tespit edememektir. Bu durum doğrudan **fırsat maliyeti (opportunity cost)** yaratır.

*   **Ana Amaç:** Kullanıcının mevcut oturumundaki davranışlara bakarak satın alma yapıp yapmayacağını (Revenue = True/False) tahmin etmek.
*   **İkincil Hedef:** Yanlış Negatifleri (satın alma yapacağı halde yapmayacak diye tahmin edilenler) minimize etmek ve **Recall (Duyarlılık)** değerini maksimize ederek doğru müşteriye doğru anda kupon/indirim teklifleri sunabilmek.
*   **Yapay Zeka Açıklanabilirliği (XAI):** Karar mekanizmalarını **SHAP** ve **LIME** yöntemleriyle şeffaflaştırarak iş zekası ekipleri için açıklanabilir kılmak.

---

## 📂 Proje Klasör Yapısı

Proje, agentik iş akışı standartlarına ve tekrarlanabilir veri bilimi (reproducible pipeline) pratiklerine uygun olarak modüler şekilde tasarlanmıştır:

```text
├── data/
│   ├── raw/                               # Değiştirilemeyen ham veri seti
│   │   └── online_shoppers_intention.csv
│   ├── processed/                         # EDA ve temizlik sonrası elde edilen veri
│   │   └── shoppers_cleaned.csv
│   └── model_ready/                       # Preprocessing pipeline'dan geçmiş model girdileri
│       ├── X_train.csv
│       ├── X_test.csv
│       ├── y_train.csv
│       └── y_test.csv
│
├── scripts/                               # Veri işleme, modelleme ve optimizasyon betikleri
│   ├── dataprep_pipeline.py               # Veri hazırlama ve pipeline oluşturma betiği
│   ├── model_training.py                  # 12 farklı modelin eğitimi ve karşılaştırılması
│   ├── run_optimization.py                # Model ve eşik optimizasyon girdileri
│   ├── export_separated_figures_full.py   # Görselleştirmelerin ve grafiklerin oluşturulması
│   └── final_evaluation_dashboard.ipynb   # Model sonuçları ve detaylı analizlerin notebook'u
│
├── models/                                # Eğitilmiş modeller ve meta-bilgiler
│   ├── preprocessing_pipeline.pkl         # Sklearn veri ön işleme boru hattı (pipeline)
│   ├── final_model.pkl                    # En iyi performansa sahip Gradient Boosting modeli
│   ├── optimized_production_model.pkl     # Deployment'a hazır optimize edilmiş model pipeline'ı
│   ├── optimized_scaler.pkl               # Standart ve robust ölçekleyiciler
│   └── threshold_config.json              # Optimize edilmiş karar eşiği (0.35)
│
├── figures/                               # Analiz ve modelleme süreçlerine ait grafikler
│   ├── phase2_histogram_*.html / .png     # Tek değişkenli dağılımlar (Interactive & Statik)
│   ├── phase3_boxplot_*.html / .png        # İki değişkenli ilişkiler ve outlier analizleri
│   ├── phase4_correlation_matrix.html      # Korelasyon matrisi
│   ├── lime_explanation.png               # LIME açıklanabilirlik çıktısı
│   ├── shap_summary.png                   # SHAP özellik önem derecesi çıktısı
│   └── single_cm_optimized.png            # Optimize edilmiş Confusion Matrix
│
├── reports/
│   ├── csv/                               # Adım adım üretilen CSV raporları ve özet tablolar
│   └── markdown/                          # Proje aşamalarına ait detaylı uzman raporları
│       ├── EDA_FINAL_REPORT.md            # Keşifsel Veri Analizi Final Raporu
│       ├── DATAPREP_HANDOFF_REPORT.md     # Veri Hazırlama Teslim Raporu
│       ├── MODEL_EVALUATION_REPORT.md     # Model Değerlendirme Raporu
│       └── FINAL_OPTIMIZATION_REPORT.md   # Model Optimizasyon ve Canlıya Hazırlık Raporu
│
├── agents/                                # Süreç boyunca kullanılan sanal uzman talimatları
│   ├── eda-expert-agent.md
│   ├── dataprep-expert-agent.md
│   ├── model-expert-agent.md
│   └── deployment-expert-agent.md
│
├── analysis_history/                      # Tahmin geçmişi veritabanı ve loglar
│   ├── predictions.db                     # SQLite veritabanı (Oturum tahminleri)
│   └── predictions.csv                    # CSV tabanlı tahmin logu
│
├── app.py                                 # SaleScope Streamlit Canlı Web Uygulaması
├── project_presentation.ipynb             # Jupyter Sunum Dosyası
└── FOLDER_STRUCTURE_GUIDE.md              # Klasör ve Agent Yol Rehberi
```

---

## 🛠️ Veri Ön İşleme (Data Preprocessing) ve Feature Engineering

Modelleme aşamasına geçmeden önce veri sızıntılarını (data leakage) engellemek amacıyla ön işleme adımları özenle tasarlanmıştır:

1.  **Çoklu Doğrusallık (Multicollinearity) Çözümü:**
    *   `ExitRates` ile **r=0.91** oranında yüksek korelasyona sahip olan `BounceRates` silinerek modele gürültü vermesi engellenmiştir.
    *   `ProductRelated` ile yüksek korelasyonlu olan `ProductRelated_Duration` özniteliği düşürülmüş, bilgisi `Total_Duration` içine dahil edilmiştir.
2.  **Öznitelik Mühendisliği (Feature Engineering):**
    *   `Total_Duration`: Kullanıcının sitede geçirdiği toplam süre (`Administrative_Duration + Informational_Duration + ProductRelated_Duration`).
    *   `Engagement_Score`: Sayfa Değeri ile Ürün İlişkili sayfa ziyaretlerinin çarpımı (`PageValues * ProductRelated`).
    *   `Bounce_Exit_Ratio`: Siteden çıkış/hemen çıkma eğilimini ölçen oran (`BounceRates / ExitRates`).
    *   `Returning_Visitor_Flag`: Sadık müşterilerin etkisini yakalamak için binary bayrak (Returning_Visitor = 1, Diğerleri = 0).
3.  **Ölçekleme (Scaling):**
    *   Oturum sürelerindeki aşırı aykırı değerleri (Outliers) korumak ve veri silmeden çalışabilmek için `RobustScaler` (medyan ve IQR odaklı) kullanılmıştır.
4.  **Kategorik Kodlama (Encoding):**
    *   `Month` değişkeni sayısal sıraya uygun şekilde *Ordinal Mapping* ile dönüştürülmüştür.
    *   Düşük kardinaliteli nominal değişkenlere (`VisitorType`, `OperatingSystems`, etc.) *One-Hot Encoding* uygulanmıştır.

---

## 🤖 Model Eğitimi ve Dengesiz Veri Çözümü (SMOTE)

Veri seti **%84.5 (Revenue = 0)** ve **%15.5 (Revenue = 1)** oranında dengesiz (imbalanced) bir yapıya sahiptir. Bu durum modellerin "satın almayacak" sınıfına eğilim göstermesine yol açar.

*   **Çözüm:** Eğitim verisine **SMOTE** (Synthetic Minority Over-sampling Technique) uygulanarak azınlık sınıfı yapay örneklerle dengelenmiştir. Veri sızıntısını önlemek için SMOTE **yalnızca Train setinde** uygulanmış, Test seti orijinal haliyle korunmuştur.
*   **Model Kıyaslaması:** 12 farklı makine öğrenmesi algoritması (Logistic Regression, Random Forest, AdaBoost, KNN, Naive Bayes vb.) Stratified 5-Fold Cross Validation ile değerlendirilmiştir.
*   **En İyi Model:** Arayüz tutarlılığı, hızlı çıkarım (inference) süresi, overfitting farkının düşük olması (%2) ve ağaç yapılı olması sayesinde log dönüşümlerine gerek duymaması nedenleriyle **Gradient Boosting Classifier (GBC)** seçilmiştir.

---

## 📈 Model Optimizasyonu ve Karar Eşiği Ayarı (Threshold Tuning)

Varsayılan `0.50` karar eşiği, e-ticaret iş mantığı için çok yüksek miktarda False Negative (kaçırılan müşteri) üretmekteydi. 

*   Precision-Recall Trade-off analizi yapılarak karar eşiği **0.35** seviyesine düşürülmüştür.
*   **Optimizasyonun Etkisi:**
    *   Recall değeri anlamlı şekilde yükseltilmiştir.
    *   Potansiyel alıcıların kaçırılma oranı (Opportunity Cost) minimize edilmiştir.
    *   Model girdileri ve `0.35` optimal eşik değeri `models/threshold_config.json` dosyasında saklanmaktadır.

---

## 🖥️ SaleScope Web Uygulaması (Streamlit)

Deployment aşamasında geliştirilen `app.py` uygulaması, modern web tasarım trendlerine uygun bir **HCI (Human-Computer Interaction)** arayüzüne sahiptir.

### 🌟 Öne Çıkan Özellikler:
*   **Etkileyici Tasarım:** Sleek dark-mode, dinamik degrade geçişler, altın sarısı-pembe "Glorious Glow" animasyonları ve Montserrat/Poppins tipografisi ile zenginleştirilmiş premium arayüz.
*   **Klavye Kısayolları (Keyboard Shortcuts):**
    *   `Alt + 1`: Ana Sayfa / Hikaye moduna geçiş.
    *   `Alt + 2`: Tekil Ziyaretçi Analiz paneline geçiş.
    *   `Alt + 3`: Yönetici Paneline geçiş.
    *   `Alt + Enter`: Analizi Çalıştır.
    *   `Alt + R`: Formu Temizle.
    *   `Alt + T`: Sayfanın En Üstüne Kaydır.
    *   `Alt + B`: Sayfanın En Altına Kaydır.
*   **Tahmin Modları:**
    *   *Tekil Tahmin:* Arayüz üzerinden bir ziyaretçinin davranışsal verileri girilerek anlık satın alma analizi yapılır.
    *   *Canlı Simülasyon:* E-ticaret sitesine gelen anlık kullanıcı trafiği simüle edilerek, potansiyel alıcılar yeşil, riskli/ayrılmak üzere olan alıcılar kırmızı uyarı ışıklarıyla canlı olarak izlenebilir.
*   **Tahmin Geçmişi (Prediction History):** SQLite veritabanı ve CSV dosyasına entegre çalışan sistem, yapılan tüm tahminleri depolar ve yönetici panelinde analiz edilmesini sağlar.

---

## 🚀 Kurulum ve Çalıştırma

Projeyi yerel makinenizde çalıştırmak için aşağıdaki adımları takip edebilirsiniz:

### 1. Depoyu Klonlayın
```bash
git clone <depo_adresi>
cd final_makine
```

### 2. Sanal Ortam Oluşturun ve Aktifleştirin
**macOS/Linux için:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```
**Windows için:**
```bash
python -m venv .venv
.venv\Scripts\activate
```

### 3. Bağımlılıkları Yükleyin
Gerekli Python kütüphanelerini yükleyin:
```bash
pip install streamlit pandas numpy scikit-learn imbalanced-learn joblib plotly prettytable shap lime
```

### 4. Uygulamayı Başlatın
Streamlit sunucusunu yerelinizde ayağa kaldırın:
```bash
streamlit run app.py
```

Uygulama başarıyla çalıştığında tarayıcınızda otomatik olarak `http://localhost:8501` adresi açılacaktır.

---

## 📊 Önemli İletişim & İş Çıktıları
Proje kapsamında sunulan analizler, yüksek `PageValues` (Sayfa Değeri) değerine sahip oturumların dönüşüm oranının katlanarak arttığını göstermektedir. Şirketlerin pazarlama ekipleri, bu modelden gelen anlık tahmin sinyallerini kullanarak sepeti terk etmek üzere olan kullanıcılara canlı indirim kuponları önerebilir ve satış hacmini **%15 ile %25** arasında artırabilirler.
# online_shoppers
