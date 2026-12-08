# Makine Nasıl Öğrenir?

Öğretmenler ve öğrenciler için hazırlanmış, tek sayfalık etkileşimli **Makine Öğrenmesi** ders materyali ve canlı **Teachable Machine** demo uygulaması.

## Özellikler

Sayfa dört temel bölümden oluşur:

1. **Kural mı, örnek mi?**
   Geleneksel programlama (kural temelli) ile makine öğrenmesi (örnek temelli) arasındaki farkı günlük hayattan atık ayrıştırma örneğiyle karşılaştırır.
2. **Dört soru, dört problem türü**
   *Sınıflandırma (Hangisi?)*, *Regresyon (Kaç?)*, *Kümeleme (Kimler benzer?)* ve *Boyut azaltma (Nasıl sadeleşir?)* kavramlarını özetler.
3. **Mini Test**
   Öğrenilenleri pekiştirmek için anında geri bildirimli ve puan takipli 3 soruluk etkileşimli test sunar.
4. **Modelim (Canlı Kamera Tahmini)**
   `model/` klasöründeki Teachable Machine görüntü modelini kullanarak web kamerası üzerinden açık parmak sayısını (`0`–`5`) gerçek zamanlı olarak tahmin eder.

## Gizlilik Notu

Kamera görüntüsü hiçbir sunucuya gönderilmez. Model dosyaları tarayıcıya indirilir ve tüm tahmin işlemleri **TensorFlow.js** aracılığıyla tamamen cihazınız üzerinde (istemci tarafında) çalıştırılır.

## Proje Yapısı

```text
ml-sayfam/
├── index.html          # Ders içeriği, stiller, mini test ve Teachable Machine arayüzü
├── model/
│   ├── metadata.json   # Model sınıf etiketleri ve sürüm bilgileri (0–5, 224x224)
│   ├── model.json      # TensorFlow.js model topolojisi
│   └── weights.bin     # Eğitilmiş model ağırlıkları
├── .gitignore          # Gereksiz sistem/editör dosyalarını hariç tutar
├── .nojekyll           # GitHub Pages'in dosyaları Jekyll olmadan doğrudan sunmasını sağlar
├── LICENSE             # MIT Lisansı
└── README.md           # Proje dokümantasyonu
```

## Yerel Ortamda Çalıştırma

Tarayıcı güvenlik kuralları (`CORS` ve kamera erişim politikaları) nedeniyle `index.html` dosyası doğrudan `file://` yoluyla açıldığında model dosyaları ve kamera yüklenemez. Projeyi yerel bir HTTP sunucusu üzerinden çalıştırmanız gerekir:

### Python ile

```bash
python -m http.server 8000
```

Ardından tarayıcıda `http://localhost:8000` adresini açın.

### VS Code ile

1. **Live Server** eklentisini kurun.
2. `index.html` dosyasına sağ tıklayıp **Open with Live Server** seçeneğini seçin.

## GitHub ve GitHub Pages ile Yayınlama

1. GitHub üzerinde yeni bir depo (örneğin `ml-sayfam`) oluşturun.
2. Yerel klasörde değişiklikleri kaydedip GitHub'a gönderin:

   ```bash
   git add .
   git commit -m "İlk sürüm: Makine Nasıl Öğrenir? ders sayfası ve modeli"
   git remote add origin https://github.com/<kullanici-adin>/<depo-adin>.git
   git push -u origin main
   ```

3. GitHub deponuzda **Settings > Pages** bölümüne gidin.
4. **Build and deployment > Source** altında **Deploy from a branch** seçin; dal olarak **`main`** ve klasör olarak **`/ (root)`** seçip **Save** düğmesine tıklayın.
5. Birkaç dakika içinde sayfanız `https://<kullanici-adin>.github.io/<depo-adin>/` adresinde HTTPS üzerinden yayına girecektir (kamera erişimi HTTPS sayesinde doğrudan çalışır).

## Kendi Modelinizi Kullanma

1. [Teachable Machine](https://teachablemachine.withgoogle.com/) üzerinde bir **Image Project** (veya **Pose Project**) eğitin.
2. **Export Model > TensorFlow.js > Download my model** adımlarıyla modeli indirin.
3. İndirilen `model.json`, `metadata.json` ve `weights.bin` dosyalarını `model/` klasöründeki dosyaların üzerine yazın.

> Sayfa, `model/metadata.json` içindeki sınıf etiketlerini otomatik olarak okuyup arayüzdeki olasılık çubuklarını günceller. Model türü `@teachablemachine/pose` ise ilgili kütüphane yalnızca ihtiyaç duyulduğunda dinamik olarak yüklenir.

## Kullanılan Teknolojiler

- HTML5, CSS3, Vanilla JavaScript
- [TensorFlow.js](https://www.tensorflow.org/js) (`1.7.4`)
- [Teachable Machine Image](https://github.com/googlecreativelab/teachablemachine-community) (`0.8.5`) / Pose (`0.8.6` — yalnızca Poz modeli kullanıldığında yüklenir)

## Lisans

Bu proje [MIT Lisansı](LICENSE) ile lisanslanmıştır.
