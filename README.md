# Sayısal Görüntü İşleme – Final Projesi

## Hücre Çekirdeklerinden Görüntü Sekansını Belirleme

Klasik segmentasyon ve U-Net ile karşılaştırmalı öznitelik mühendisliği ve sekans sınıflandırması.

## 1. Proje Bilgileri

- **Üniversite:** Üsküdar Üniversitesi
- **Program:** Bilgisayar Mühendisliği Yüksek Lisans
- **Ders:** Sayısal Görüntü İşleme
- **Dönem:** 2026–2027 Güz Dönemi
- **Öğrenci:** Ebrar Durucan
- **Öğrenci Numarası:** 254309011
- **Seed:** 11037
- **Veri Seti:** Fluo-N2DH-GOWT1
- **Çalışma Ortamı:** Google Colab / Python
- **GitHub:** https://github.com/EbrarDurucan/SayisalGoruntuIslemeFinal

## 2. Projenin Amacı

Bu çalışmanın amacı, mikroskobik görüntülerde bulunan hücre çekirdeklerinin yoğunluk, şekil ve doku özniteliklerinden yararlanarak görüntünün ait olduğu sekansı belirlemektir.

Bu kapsamda iki farklı segmentasyon yöntemi karşılaştırılmıştır:

- **Yöntem A:** Vize projesinde geliştirilen klasik görüntü işleme yöntemi.
- **Yöntem B:** Sıfırdan eğitilen U-Net tabanlı segmentasyon yöntemi.

Her iki yöntem için aynı veri bölünmesi ve öznitelik çıkarım kuralları kullanılarak çekirdek ve kare düzeyinde sınıflandırma gerçekleştirilmiştir.

Proje kapsamında:

- 32 zorunlu sınıflandırma deneyi,
- Üç kontrol incelemesi,
- B1–B4 bonus incelemeleri,
- Segmentasyon ve hücre sayımı karşılaştırmaları,
- İstatistiksel analiz ve öznitelik seçimi,
- Hata analizi

ele alınmıştır.

Projenin birincil sınıflandırma başarım ölçütü, D15 deneyinin çekirdek düzeyindeki dengeli doğruluk değeridir.

## 3. GitHub Depo Yapısı

```text
SayisalGoruntuIslemeFinal/
│
├── README.md
├── main.ipynb
├── UNet_Starter.ipynb
│
├── GitHub_Final_Asama1 (1).zip
├── GitHub_Final_Asama2.zip
├── GitHub_Final_Asama3.zip
├── GitHub_Final_Ilk_Test_Commit.zip
├── GitHub_Final_Son_Teslim.zip
└── GitHub_Final_Bonus_Son_Teslim.zip
```

### 3.1. Dosya Açıklamaları

| Dosya | Açıklama |
|---|---|
| `main.ipynb` | Veri hazırlama, klasik segmentasyon, nesne çıkarımı, öznitelik mühendisliği, sınıflandırma, kontrol ve bonus deneyleri |
| `UNet_Starter.ipynb` | U-Net mimarisi, pilot eğitim, nihai eğitim ve segmentasyon maskelerinin oluşturulması |
| `GitHub_Final_Asama1 (1).zip` | Veri envanteri, ortak bölünme, klasik segmentasyon ve pilot eğitim kayıtları |
| `GitHub_Final_Asama2.zip` | Segmentasyon, nesne son işlemleri ve öznitelik çıkarımı |
| `GitHub_Final_Asama3.zip` | Öznitelik seçimi, standardizasyon ve istatistiksel analizler |
| `GitHub_Final_Ilk_Test_Commit.zip` | Test metrikleri hesaplanmadan önce kaydedilen tahminler ve deney yapılandırmaları |
| `GitHub_Final_Son_Teslim.zip` | Zorunlu deneylerin nihai sonuçları |
| `GitHub_Final_Bonus_Son_Teslim.zip` | Ana deneylerin ve bonus incelemelerinin sonuçlarını içeren kapsamlı teslim paketi |

> **Not:** Yalnızca nihai sonuçları incelemek için bütün ZIP dosyalarının açılması gerekli değildir. `GitHub_Final_Bonus_Son_Teslim.zip` dosyası ana ve bonus sonuçlarını birlikte içermektedir. Diğer ZIP dosyaları deneylerin aşamalı gelişimini belgelemek amacıyla saklanmıştır.

## 4. Veri Seti

Bu çalışmada Cell Tracking Challenge platformunda yayımlanan Fluo-N2DH-GOWT1 eğitim veri seti kullanılmıştır.

- **Veri seti sayfası:** https://celltrackingchallenge.net/2d-datasets/
- **Doğrudan indirme bağlantısı:** https://data.celltrackingchallenge.net/training-datasets/Fluo-N2DH-GOWT1.zip

| Özellik | Değer |
|---|---|
| Sekans sayısı | 2 |
| Sekans başına görüntü | 92 |
| Toplam görüntü | 184 |
| Görüntü boyutu | 1024 × 1024 |
| Görüntü veri tipi | uint8 |
| Sınıf 0 | Sequence 01 |
| Sınıf 1 | Sequence 02 |

Resmî yarışma test arşivi kullanılmamıştır. Final test kümesi, eğitim arşivi içerisindeki görüntülerden proje yönergesinde belirtilen zaman bloklarına göre oluşturulmuştur.

### 4.1. Veri Setinin Klasör Yapısı

```text
Fluo-N2DH-GOWT1/
├── 01/
├── 02/
├── 01_ST/
│   └── SEG/
├── 02_ST/
│   └── SEG/
├── 01_GT/
│   ├── SEG/
│   └── TRA/
└── 02_GT/
    ├── SEG/
    └── TRA/
```

| Anotasyon | Kullanım Amacı |
|---|---|
| ST/SEG | U-Net eğitimi ve piksel düzeyinde segmentasyon değerlendirmesi |
| GT/SEG | Referans nesne eşleştirmesi ve segmentasyon sınırlarının değerlendirilmesi |
| GT/TRA | Hücre sayımı ve tekrarlayan çekirdek izlerinin kontrolü |

GT anotasyonlarının eksik olduğu karelerde eksik etiketler arka plan olarak kabul edilmemiştir.

### 4.2. Ortak Veri Bölünmesi

| Veri Grubu | Kare Aralığı | Sequence 01 | Sequence 02 | Toplam |
|---|---|---:|---:|---:|
| Geliştirme (Train) | 043–091 | 49 | 49 | 98 |
| Doğrulama (Validation) | 022–037 | 16 | 16 | 32 |
| Test | 000–016 | 17 | 17 | 34 |
| Tampon (Buffer) | 017–021, 038–042 | 10 | 10 | 20 |
| **Toplam** | **000–091** | **92** | **92** | **184** |

Her iki segmentasyon yönteminde aynı `split.csv` dosyası kullanılmıştır. Tampon kareler deneylerin dışında bırakılmış ve toplam 164 aktif kare değerlendirilmiştir.

### 4.3. Seed Hesaplaması

Proje yönergesine uygun olarak öğrenci numarasının son beş hanesine 2026 eklenmiştir.

```python
STUDENT_ID = 254309011
SEED = int(str(STUDENT_ID)[-5:]) + 2026

# SEED = 11037
```

Bu değer rastgele örnek seçiminde, eğitimde ve deneylerin tekrarlanabilirliğinin sağlanmasında kullanılmıştır.

## 5. Kullanılan Teknolojiler ve Kütüphaneler

- Python
- Google Colab
- Google Drive
- NumPy
- Pandas
- OpenCV
- SciPy
- Scikit-image
- Matplotlib
- PyTorch
- Pillow
- Tifffile
- Imagecodecs

### 5.1. Özgün Deney Ortamı

| Bileşen | Sürüm / Donanım |
|---|---|
| Python | 3.13.18 |
| NumPy | 2.4.6 |
| Pandas | 2.2.3 |
| SciPy | 1.16.3 |
| Scikit-image | 0.25.2 |
| OpenCV | 5.1.0 |
| Tifffile | 2026.12.12 |
| PyTorch | 2.14.1+cu130 |
| GPU | NVIDIA Tesla T4 |

Kütüphane bağımlılıkları son teslim ZIP dosyasının içerisindeki `requirements.txt` dosyasında bulunmaktadır.

Farklı donanım ve kütüphane sürümlerinde eğitim süresi ve sayısal sonuçlarda farklılıklar oluşabilir.

## 6. Kurulum

### 6.1. GitHub Deposunun İndirilmesi

```bash
git clone https://github.com/EbrarDurucan/SayisalGoruntuIslemeFinal.git
cd SayisalGoruntuIslemeFinal
```

Alternatif olarak GitHub üzerinden:

1. **Code** butonuna tıklayınız.
2. **Download ZIP** seçeneğini kullanınız.
3. İndirilen ZIP dosyasını bilgisayarınıza çıkarınız.

### 6.2. Sonuç Dosyalarının Çıkarılması

`GitHub_Final_Bonus_Son_Teslim.zip` dosyasını ayrı bir klasöre çıkarınız.

Terminal üzerinden:

```bash
python -m zipfile -e "GitHub_Final_Bonus_Son_Teslim.zip" "sonuc_arsivi"
```

Bu klasör içerisinde deney sonuçları, yapılandırmalar, CSV dosyaları ve sayısal grafikler bulunmaktadır.

### 6.3. Kütüphanelerin Kurulması

Yerel Python ortamında çalıştırmak için:

```bash
pip install -r sonuc_arsivi/requirements.txt
pip install jupyter
```

Google Colab ortamında ise ana notebook, eksik temel kütüphaneleri kontrol ederek yüklemektedir.

U-Net eğitimi için GPU kullanılması önerilmektedir.

## 7. Projenin Çalıştırılması

### Google Colab Bağlantıları

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/EbrarDurucan/SayisalGoruntuIslemeFinal/blob/main/main.ipynb)

**Ana Proje Notebook'u – main.ipynb**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/EbrarDurucan/SayisalGoruntuIslemeFinal/blob/main/UNet_Starter.ipynb)

**U-Net Eğitim Notebook'u – UNet_Starter.ipynb**

### 7.1. Çalıştırma Sırası

| Sıra | Notebook | İşlem |
|---:|---|---|
| 1 | `main.ipynb` | Bölüm 1–9 |
| 2 | `UNet_Starter.ipynb` | Pilot eğitim – `PILOT=True` |
| 3 | `UNet_Starter.ipynb` | Nihai eğitim – `PILOT=False` |
| 4 | `main.ipynb` | Bölüm 10–18 |
| 5 | `main.ipynb` | Bölüm 19 – Test tahminlerinin oluşturulması |
| 6 | GitHub | İlk test commit kaydı |
| 7 | `main.ipynb` | Bölüm 20–22 – Test metrikleri ve kontrol deneyleri |
| 8 | `main.ipynb` | Bölüm 23 – Bonus deneyleri |

> **Önemli:** Ana notebook baştan sona kesintisiz çalıştırılmamalıdır. Bölüm 9 tamamlandıktan sonra U-Net eğitimine geçilmesi gerekmektedir.

### 7.2. Aşama 1 – Ana Notebook'un Hazırlanması

`main.ipynb` dosyasını Google Colab ortamında açınız.

İlk 1–9. bölümleri sırasıyla çalıştırınız.

Bu aşamada:

- Gerekli kütüphaneler yüklenir.
- Google Drive bağlantısı gerçekleştirilir.
- Vize projesinden alınan kaynak dosyalar oluşturulur.
- Eğitim veri seti indirilir.
- Veri envanteri hazırlanır.
- Ortak zaman blokları oluşturulur.
- Vize ve final örtüşmeleri incelenir.
- TRA iz kimlikleri kontrol edilir.
- Görsel tahmin kayıtları oluşturulur.
- Klasik segmentasyon yöntemi doğrulama verisinde değerlendirilir.

### 7.3. Veri Setinin Yüklenmesi

Veri seti notebook içerisindeki kod aracılığıyla otomatik olarak indirilmektedir.

Otomatik indirme başarısız olursa:

1. Fluo-N2DH-GOWT1 eğitim arşivini resmî bağlantıdan indiriniz.
2. ZIP dosyasını `data.zip` olarak yeniden adlandırınız.
3. Google Colab dosyalar bölümüne yükleyiniz.
4. Dosyanın `/content/data.zip` konumunda bulunduğunu kontrol ediniz.
5. Veri hazırlama hücresini tekrar çalıştırınız.

Notebook, veri setini aşağıdaki klasöre çıkarmaktadır:

```text
/content/Fluo-N2DH-GOWT1/
```

### 7.4. Ortak Çalışma Klasörü

Ana notebook ve U-Net notebook'u aynı çalışma klasörünü ve RUN_ID değerini kullanmalıdır.

İlk tekrar üretim için örnek çalışma dizini:

```text
/content/drive/MyDrive/SayisalGoruntuIsleme-Tekrar-kontrol01/
```

Her iki notebook'ta da:

```python
USE_DRIVE = True
```

ayarının kullanılması önerilmektedir.

Notebook çalıştırıldığında seçilen RUN_ID ve çalışma yolu ekrana yazdırılmaktadır. Her iki defterde bu değerlerin aynı olduğu doğrulanmalıdır.

Yeni deneyler, özgün teslim sonuçlarından ayrı tekrar üretim klasörlerinde saklanmaktadır.

### 7.5. Aşama 2 – U-Net Pilot Eğitimi

Ana notebook'un 9. bölümünde durunuz.

`UNet_Starter.ipynb` dosyasını ayrı bir Google Colab sekmesinde açınız.

GPU çalışma zamanını etkinleştiriniz.

İlk yapılandırma hücresinde:

```python
PILOT = True
SON_BES = '09011'
USE_DRIVE = True
```

ayarlarını kullanınız.

Ardından bütün hücreleri sırasıyla çalıştırınız.

| Pilot Eğitim Ayarı | Değer |
|---|---:|
| Geliştirme görüntüsü | 6 |
| Doğrulama görüntüsü | 4 |
| Geliştirme yaması | 96 |
| Doğrulama yaması | 64 |
| Maksimum epoch | 12 |
| Tahmin maskesi | 4 |

Pilot eğitim, model mimarisinin ve eğitim sürecinin doğru çalıştığının kontrol edilmesi amacıyla gerçekleştirilmiştir.

### 7.6. Aşama 3 – Nihai U-Net Eğitimi

Pilot eğitim tamamlandıktan sonra U-Net çalışma oturumunu yeniden başlatınız.

Aşağıdaki yapılandırmayı kullanınız:

```python
PILOT = False
SON_BES = '09011'
USE_DRIVE = True
```

Tüm hücreleri baştan sona sırasıyla çalıştırınız.

| Nihai Eğitim Ayarı | Değer |
|---|---:|
| Geliştirme görüntüsü | 98 |
| Doğrulama görüntüsü | 32 |
| Geliştirme yaması | 1568 |
| Doğrulama yaması | 512 |
| Maksimum epoch | 30 |
| Tahmin maskesi | 164 |

Nihai eğitim sonucunda aşağıdaki dosyalar oluşturulmaktadır:

```text
unet/
└── final/
    └── 11037/
        ├── best_model.pth
        ├── config.json
        ├── split.csv
        ├── training.csv
        ├── validation.csv
        ├── inference_times.csv
        └── binary/
            ├── 01/
            └── 02/
```

Ayrıca `UNet_final_11037.zip` özel teslim arşivi oluşturulmaktadır.

> **Önemli:** Nihai U-Net eğitimi tamamlanmadan ve 164 tahmin maskesi oluşturulmadan ana notebook'un 10. bölümüne geçilmemelidir.

### 7.7. Aşama 4 – Ana Notebook'a Dönülmesi

U-Net eğitimi tamamlandıktan sonra `main.ipynb` dosyasına geri dönünüz.

Ana notebook'un oturumu kapanmışsa, test kilidi henüz oluşturulmadığı sürece aynı RUN_ID ile ilk 1–9. bölümleri yeniden çalıştırınız.

Ardından 10–18. bölümleri sırasıyla çalıştırınız.

Bu bölümlerde:

- Nesne son işlemleri,
- Bağlı bileşen analizi,
- Segmentasyon değerlendirmesi,
- 24 çekirdek özniteliğinin çıkarılması,
- GLCM doku analizi,
- Ön işleme karşılaştırması,
- Kare düzeyi özniteliklerin oluşturulması,
- Fisher puanı ve Cohen d analizi,
- Spearman korelasyon analizi,
- Standardizasyon,
- Öznitelik seçimi,
- Doğrulama deneyleri

gerçekleştirilmektedir.

### 7.8. Aşama 5 – Test Tahminlerinin Oluşturulması

Ana notebook'un 19. bölümünde:

```python
RUN_TEST_PREDICTIONS = True
```

ayarı kullanılarak test tahminleri oluşturulmaktadır.

Bu aşamada test performans metrikleri hesaplanmadan deney yapılandırmaları ve tahminler kayıt altına alınmaktadır.

Dosya bütünlüğü SHA-256 özet değerleriyle kontrol edilmekte ve `test_lock.json` oluşturulmaktadır.

Yeni bir resmî teslimde test metrikleri hesaplanmadan önce paylaşılabilir tahmin ve yapılandırma dosyaları ilk GitHub commit'i ile kaydedilmelidir.

### 7.9. Aşama 6 – Test Metriklerinin Hesaplanması

Test tahminlerinin kaydedilmesinin ardından 20. bölümde:

```python
RUN_TEST_METRICS = True
```

ayarı kullanılarak test performans metrikleri hesaplanmaktadır.

Ardından 21 ve 22. bölümlerde kontrol deneyleri ve hata analizi gerçekleştirilmektedir.

Yeni tekrar üretim çalışması kendi SHA-256 kilidiyle belgelenmektedir. Notebook otomatik olarak yeni GitHub commit'i oluşturmamaktadır.

### 7.10. Aşama 7 – Bonus Deneyleri

Ana notebook'un 23. bölümünde B1, B2, B3 ve B4 bonus incelemeleri bulunmaktadır.

Bu deneyler ana tahminler ve test metrikleri değiştirilmeden gerçekleştirilmektedir.

Bonus sonuçları `bonus_B*.csv` dosyalarında saklanmaktadır.

Yeni çalıştırmanın paylaşılabilir CSV, JSON ve sayısal grafik dosyaları ayrıca ZIP hâline getirilebilir. Ham görüntüler, maskeler ve model ağırlıkları bu arşive dahil edilmemelidir.

## 8. Segmentasyon Yöntemleri

### 8.1. Yöntem A – Klasik Segmentasyon

Vize projesinde geliştirilen P1 (E18) yöntemi temel alınmıştır.

```text
Ham Görüntü
    ↓
Contrast Stretching (%1–%99)
    ↓
Median Filter (5×5)
    ↓
Otsu Thresholding
    ↓
Dilation (5×5)
    ↓
Hole Filling
    ↓
Minimum Area Filtering
    ↓
Connected Components
```

| Parametre | Değer |
|---|---|
| Kontrast germe | %1–%99 |
| Medyan filtre | 5×5 |
| Eşikleme | Otsu |
| Dilasyon çekirdeği | Eliptik 5×5 |
| İterasyon | 1 |
| Minimum nesne alanı | 10 piksel² |
| Bağlı bileşen komşuluğu | 8 |
| Delik doldurma | Aktif |
| Watershed | Kapalı |

### 8.2. Yöntem B – U-Net Segmentasyonu

| Parametre | Değer |
|---|---|
| Mimari | 2D U-Net |
| Giriş kanalı | 1 |
| Encoder filtreleri | 16, 32, 64, 128 |
| Bottleneck | 256 |
| Yama boyutu | 256×256 |
| Stride | 256 |
| Optimizasyon | Adam |
| Öğrenme oranı | 0.001 |
| Batch size | 8 |
| Kayıp fonksiyonu | BCEWithLogits + Dice |
| Maksimum epoch | 30 |
| Early stopping patience | 5 |
| Tahmin eşiği | 0.50 |
| Minimum nesne alanı | 60 piksel² |
| Delik doldurma | Aktif |
| Watershed | Kapalı |

Model önceden eğitilmiş ağırlık kullanılmadan sıfırdan eğitilmiştir.

En yüksek doğrulama ST Dice değerini sağlayan model ağırlıkları `best_model.pth` olarak kaydedilmiştir.

## 9. Öznitelik Çıkarımı

Her çekirdek için toplam 24 öznitelik hesaplanmıştır.

| Yoğunluk Özellikleri | Şekil Özellikleri | Doku Özellikleri |
|---|---|---|
| Mean | Area | Contrast |
| Median | Perimeter | Dissimilarity |
| Standard Deviation | Circularity | Homogeneity |
| Minimum | Eccentricity | Energy |
| Maximum | Solidity | ASM |
| Skewness | Major Axis Length | Correlation |
| Kurtosis | Minor Axis Length | Joint Entropy |
| Entropy | Axis Ratio | Maximum Probability |

Kare düzeyinde her özniteliğin ortalama, standart sapma ve medyan değerleri hesaplanarak toplam 72 aday öznitelik elde edilmiştir.

### 9.1. GLCM Ayarları

- Gri düzey sayısı: 32
- Piksel uzaklığı: 1
- Yönler: 0°, 45°, 90°, 135°
- Histogram kutu sayısı: 256

GLCM hesaplamalarında yalnızca her iki ucu da çekirdek maskesi içerisinde bulunan piksel çiftleri kullanılmıştır.

### 9.2. Öznitelik Seçimi

Öznitelik seçimi ve istatistiksel analiz kapsamında:

- Eksik değer kontrolü,
- Fisher puanı,
- Cohen d etki büyüklüğü,
- Spearman korelasyonu,
- Z-score standardizasyonu,
- Top 10, Top 5, Top 3 ve Top 1 öznitelik seçimi

gerçekleştirilmiştir.

Standardizasyon ve seçim parametreleri yalnızca geliştirme verisinden hesaplanmıştır.

## 10. Sınıflandırma Deneyleri

A ve B yöntemleri için D01–D16 deneyleri ayrı ayrı uygulanarak toplam 32 ana deney gerçekleştirilmiştir.

| Deney | Kullanılan Öznitelikler | Boyut | Düzey |
|---|---|---:|---|
| D01 | Yoğunluk | 8 | Çekirdek |
| D02 | Şekil | 8 | Çekirdek |
| D03 | Doku | 8 | Çekirdek |
| D04 | Yoğunluk + Şekil | 16 | Çekirdek |
| D05 | Yoğunluk + Doku | 16 | Çekirdek |
| D06 | Şekil + Doku | 16 | Çekirdek |
| D07 | Tüm Öznitelikler | 24 | Çekirdek |
| D08 | Top 10 | 10 | Çekirdek |
| D09 | Top 5 | 5 | Çekirdek |
| D10 | Top 3 | 3 | Çekirdek |
| D11 | Top 1 | 1 | Çekirdek |
| D12 | Seçilen çekirdek tahminleri | 3/5/10 | Kare |
| D13 | İstatistiksel öznitelik özetleri | 72 | Kare |
| D14 | Seçilmiş kare öznitelikleri | 10 | Kare |
| D15 | Şekil + Normalize Doku | 16 | Çekirdek |
| D16 | D15 çoğunluk oylaması | D15 | Kare |

### 10.1. D15 – Çekirdek Başına Normalizasyon

D15 deneyinde her çekirdeğin kendi minimum ve maksimum piksel yoğunluk değerleri kullanılarak min-max normalizasyonu uygulanmıştır.

Şekil öznitelikleri korunmuş, doku öznitelikleri yeniden hesaplanmış ve birinci derece yoğunluk özellikleri sınıflandırma girdisinden çıkarılmıştır.

D06, D07 ve D15 deneylerinde aynı çekirdek kimlikleri kullanılmıştır.

### 10.2. D16 – Çoğunluk Oylaması

D16 deneyinde D15 çekirdek tahminleri kare düzeyinde birleştirilmiştir.

- Çoğunluk oyu kullanılmıştır.
- Oy eşitliğinde ortalama sınıf merkezi uzaklıkları karşılaştırılmıştır.
- Eşitliğin devam etmesi durumunda sınıf 0 seçilmiştir.
- Geçerli çekirdek bulunmayan kareler karar yok olarak kaydedilmiştir.

## 11. Kontrol Deneyleri

| Kontrol | Açıklama |
|---|---|
| Görsel Tahmin | 10 doğrulama görüntüsünün görsel tahminleriyle D12 sonuçlarının karşılaştırılması |
| D07 Ön İşleme | Raw, Min-Max ve CLAHE görüntü sürümlerinin karşılaştırılması |
| GT Eşleştirme | Segmentasyon sınır hatalarının öznitelikler üzerindeki etkisinin incelenmesi |

GT nesne eşleştirmelerinde IoU ≥ 0.50 koşulu kullanılmıştır.

Görsel ön değerlendirme kaydı tamamen bağımsız bir kişisel kör deney olarak değerlendirilmemiştir.

## 12. Bonus Deneyleri

| Deney | Açıklama |
|---|---|
| B1 | Referans maskelerle sınıflandırma için GT kapsamının yeterliliğinin incelenmesi |
| B2 | Her iki yöntemin aynı GT çekirdekleri üzerindeki karşılaştırılması |
| B3 | Arka plan ve yoğunluk özelliklerinin ayırt ediciliğinin incelenmesi |
| B4 | Tekrarlayan TRA izlerinin sınıflandırma başarısına etkisinin değerlendirilmesi |

B1 deneyinde yeterli GT anotasyon kapsamı bulunmadığından sınıflandırma gerçekleştirilmemiş ve sonuçlar NA olarak raporlanmıştır.

Bonus incelemeleri ana deneylerden ayrı tutulmuş ve ana test tahminleri değiştirilmemiştir.

## 13. Özgün Deney Sonuçları

### 13.1. U-Net Eğitim Sonuçları

| Ölçüt | Pilot Eğitim | Nihai Eğitim |
|---|---:|---:|
| Tamamlanan Epoch | 12 | 6 |
| En İyi Epoch | 9 | 1 |
| Doğrulama ST Dice | 0.934022 | 0.919472 |
| Eğitim Süresi | 20.77 s | 130.29 s |

### 13.2. Test Segmentasyon Sonuçları

| Ölçüt | Yöntem A | Yöntem B |
|---|---:|---:|
| ST Dice | 0.7602 | 0.9229 |
| ST IoU | 0.6145 | 0.8570 |
| Sayım MAE | 24.4412 | 5.0294 |
| Sayım RMSE | 27.3759 | 6.1716 |
| İşlem Süresi (ms/kare) | 151.79 | 154.22 |

### 13.3. Seçilmiş Test Sınıflandırma Sonuçları

| Deney | A Balanced Accuracy | B Balanced Accuracy |
|---|---:|---:|
| D06 | 0.6335 | 0.5970 |
| D07 | 0.6390 | 0.6331 |
| D12 | 0.9706 | 0.9706 |
| D13 | 1.0000 | 0.7647 |
| D14 | 1.0000 | 0.9706 |
| D15 | 0.5672 | 0.5298 |
| D16 | 0.5294 | 0.7353 |

U-Net yöntemi segmentasyon ve hücre sayımı bakımından daha başarılı sonuçlar sağlamıştır. Bununla birlikte daha başarılı segmentasyonun her deneyde daha yüksek sınıflandırma başarısı sağlamadığı gözlemlenmiştir.

Bu değerler özgün teslim sonuçlarına aittir. Yeni çalıştırmalarda elde edilen sonuçlar ilgili tekrar üretim klasöründeki CSV dosyalarından incelenmelidir.

## 14. Son Teslim ZIP Dosyasının İçeriği

| Dosya | Açıklama |
|---|---|
| `requirements.txt` | Python kütüphane bağımlılıkları |
| `config.json` | Deney parametreleri ve yapılandırmaları |
| `split.csv` | Ortak veri bölünmesi |
| `inventory.csv` | Veri envanteri |
| `annotation_coverage.csv` | Anotasyon kapsamı |
| `midterm_overlap.csv` | Vize-final görüntü örtüşmeleri |
| `trace_overlap.csv` | Tekrarlayan çekirdek izleri |
| `training.csv` | U-Net eğitim kayıtları |
| `segmentation.csv` | Kare düzeyinde segmentasyon sonuçları |
| `segmentation_summary_final.csv` | Nihai segmentasyon özetleri |
| `object_registry.csv` | Nesne kimlikleri ve kayıtları |
| `cells.csv` | Çekirdek düzeyi öznitelikler |
| `cells_d15.csv` | D15 öznitelikleri |
| `frames.csv` | Kare düzeyi öznitelikler |
| `selection.csv` | Öznitelik seçimi sonuçları |
| `classification_models.json` | Sınıflandırma yapılandırmaları |
| `predictions.csv` | Doğrulama ve test tahminleri |
| `metrics.csv` | Doğrulama ve test performans metrikleri |
| `test_lock.json` | Test dosyalarının SHA-256 bütünlük kayıtları |
| `test_commit_record.json` | Test kayıt bilgileri |
| `bonus_B*.csv` | Bonus deneylerinin sonuçları |
| `plots/` | İstatistiksel analiz grafikleri |
| `figures/` | Karışıklık matrisleri ve sonuç grafikleri |
| `unet_pilot_results/` | Pilot eğitim kayıtları |
| `unet_final_results/` | Nihai eğitim kayıtları |
| `vize/` | Vize projesinden aktarılan kaynak dosyalar |

## 15. GitHub ve Test Commit Kayıtları

Proje yönergesine uygun olarak özgün deneyde test tahminleri ve test performans metrikleri ayrı commit'lerde kaydedilmiştir.

| Commit | Açıklama |
|---|---|
| `254e6fc` | Test tahminlerinin ve kilitli deney yapılandırmalarının kaydedilmesi |
| `380ab72` | Test metriklerinin ve sonuçlarının eklenmesi |

- [İlk Test Commit](https://github.com/EbrarDurucan/SayisalGoruntuIslemeFinal/commit/254e6fc)
- [İkinci Test Commit](https://github.com/EbrarDurucan/SayisalGoruntuIslemeFinal/commit/380ab72)

Bu commit kimlikleri özgün final raporunda bildirilen deney kayıtlarına aittir.

## 16. Veri Gizliliği ve Paylaşım Kuralları

Proje yönergesine uygun olarak aşağıdaki dosyalar GitHub paylaşım paketlerinin dışında tutulmuştur:

- Ham mikroskop görüntüleri
- ST, GT ve TRA referans maskeleri
- Tahmin segmentasyon maskeleri
- Nesne etiket maskeleri
- Model ağırlıkları (`best_model.pth`)
- Ham görüntü veya maske içeren notebook çıktıları

Model ağırlıkları ve örnek görüntüler özel teslim kapsamında paylaşılmaktadır.

Notebook'lar yeniden çalıştırıldığında görüntü ve maske içeren hücre çıktıları GitHub'a yüklenmeden önce temizlenmelidir.

## 17. Sınırlılıklar

- Çalışma yalnızca iki görüntü sekansını kapsamaktadır.
- GT anotasyon kapsamı sekanslar arasında eşit değildir.
- Zamansal tamponlar aynı çekirdeklerin farklı veri gruplarında tekrar görülmesini tamamen engellememektedir.
- Vize ve final görüntüleri arasındaki örtüşme, deneysel bağımsızlığı sınırlamaktadır.
- A ve B yöntemleri farklı sayıda çekirdek nesnesi oluşturabilmektedir.
- Parlaklık, arka plan ve görüntüleme koşulları sınıflandırma başarısını etkileyebilmektedir.
- Elde edilen sonuçlar yeni sekanslara, hastalık tanısına veya hücre tipi sınıflandırmasına doğrudan genellenemez.

## 18. Kaynaklar

- Cell Tracking Challenge: https://celltrackingchallenge.net/
- Fluo-N2DH-GOWT1 Dataset: https://celltrackingchallenge.net/2d-datasets/
- Ronneberger, O., Fischer, P., & Brox, T. (2015). U-Net: Convolutional Networks for Biomedical Image Segmentation.
- OpenCV Documentation: https://docs.opencv.org/
- Scikit-image Documentation: https://scikit-image.org/
- PyTorch Documentation: https://pytorch.org/

---

**Ebrar Durucan | 254309011**

Üsküdar Üniversitesi – Bilgisayar Mühendisliği Yüksek Lisans

2026–2027 Güz Dönemi
