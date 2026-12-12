<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
  <img alt="Muhammed Can Özyaşar — AI/ML, LLM Post-Training, 3D Computer Vision, Veri Mühendisliği" src="./assets/header-dark.svg" width="100%" />
</picture>

<br/><br/>

<a href="https://canozyasar.dev"><img src="https://img.shields.io/badge/canozyasar.dev-161b22?style=for-the-badge&logo=safari&logoColor=38bdf8" alt="Web Sitesi" /></a>
<a href="https://www.linkedin.com/in/muhammed-can-ozyasar"><img src="https://img.shields.io/badge/LinkedIn-161b22?style=for-the-badge&logo=linkedin&logoColor=0A66C2" alt="LinkedIn" /></a>
<a href="https://medium.com/@canozyasar35"><img src="https://img.shields.io/badge/Medium-161b22?style=for-the-badge&logo=medium&logoColor=ffffff" alt="Medium" /></a>
<a href="mailto:can.ozyasarr@gmail.com"><img src="https://img.shields.io/badge/E--posta-161b22?style=for-the-badge&logo=gmail&logoColor=EA4335" alt="E-posta" /></a>

</div>

<br/>

Sakarya Üniversitesi Bilgisayar Mühendisliği 4. sınıf öğrencisiyim (GNO: 3,25/4,00). **LLM ince ayar ve damıtma (DoRA, QLoRA, vLLM)**, **3D bilgisayarla görü** ve **büyük ölçekli veri hatları** üzerine uçtan uca çalışan sistemler geliştiriyorum.

Şu anda **TUSAŞ LIFT UP** projesinde veri mühendisliği ve yüksek güvenlikli yerel yapay zekâ modülleri üzerinde çalışıyorum. Daha önce **Morexim**'de 14,7M Avrupa sicil kaydından beslenen B2B veri zenginleştirme hattını, **ProSicht**'te Gaussian Splatting tabanlı 3D sahne rekonstrüksiyonunu ve **TÜBİTAK 2247-C STAR** kapsamında lityum-iyon batarya SoH/SoC tahmin modellerini geliştirdim.

---

### Seçili Projeler & Çalışmalar

| Proje | Ne Yaptım & Ölçülen Sonuçlar | Teknoloji |
| :--- | :--- | :--- |
| **[ErişSTEM](https://github.com/can-ozyasar/ErisSTEM-accessible-learning)** | Görme engelliler ve YKS öğrencileri için Sokratik tarih koçu ve erişilebilir öğrenme platformu. `Qwen3-14B` BF16 DoRA+rsLoRA (`eval_loss 0,94 → 0,73`), `14B → 4B` sequence-level damıtma (`%71` VRAM düşüşü, Sokratik uyum `%1,39 → %97,92`), `vLLM FP8 + Prefix Cache` (`1,20×`), `Qwen3-Embedding-4B` (`Recall@3 0,7284`), yerel `Piper TTS`, `Liblouis` Türkçe Braille ve `314` API + `15` Web/E2E testi. | `PyTorch` `PEFT` `vLLM` `FastAPI` `React/TS` `Electron` |
| **[Burun3D](https://github.com/can-ozyasar/Marmara_Hackathon_3dfacemodel/tree/core-b)** | **Marmara Üni. 24s YZ Hackathonu 3.'lüğü.** Telefon fotoğraflarından kalıcı GPU işçisiyle Tesla T4'te `40,1–58,0 sn` içinde metrik 3D kafa rekonstrüksiyonu. Sıfır GAN/difüzyon `2048×2048` doku pişirme (UV dikiş hatası `27,5 → 0,89`, GLB export `9,3 → 0,72 sn`), 60 FPS WebGL/Three.js rinoplasti simülasyonu ve `62/62` otomatik test. | `PyTorch` `CUDA` `VGGT-1B` `Pixel3DMM` `FLAME` `Three.js` |
| **Genetik Varyant Sınıflandırma** | **TEKNOFEST Sağlıkta YZ Finalisti (92 Puan · SAÜ Synapse Takım Kaptanı).** 4 gen panelinde (MASTER, KANSER, CFTR, PAH) `394` öznitelikle Patojenik/Benign ML pipeline'ı; Optuna ve class weighting ile Nested CV F1 ortalaması `0,56 → 0,68`. | `CatBoost` `XGBoost` `LightGBM` `Optuna` |
| **[Federe Cilt Lezyonu](https://github.com/can-ozyasar/federe_proje)** | **TÜBİTAK 2209-A.** Hasta verisini merkeze taşımadan çalışan federe öğrenme mimarisi (`ResNet-18` + `FedAvg`). HAM10000 üzerinde 2 sınıflı sınıflandırmada `%84` doğruluk ve `0,85` F1. | `PyTorch` `FedAvg` `FastAPI` |
| **[linkbot](https://github.com/can-ozyasar/linkbot)** | İç mekân yürüyüş videolarından `lingbot-map` tabanlı 3D nokta bulutu flythrough render hattı. | `CUDA` `Shell` `Python` |
| **[paperr](https://github.com/can-ozyasar/paperr)** | Akademik makale okuyucu, zoom uyumlu vurgulama, AI sözlük ve Zettelkasten not ağı ([Canlı](https://paperr-smoky.vercel.app)). | `Next.js` `TypeScript` `React PDF` |
| **[promtTranslate](https://github.com/can-ozyasar/promtTranslate)** | Linux (X11/Wayland) için `Alt+Space` global kısayollu gerçek zamanlı TR↔EN çeviri daemon'ı. | `Go` `Linux` `Groq` `DeepL` |

> KOBİ teklif belgelerini OCR ve LLM ile yapılandırılmış veriye çeviren **TeklifAkış** projesiyle ilk başvuruda **TÜBİTAK 1812** son değerlendirmesine ulaştım; **SATSO Teknokent GFAST StarTex** kuluçkasında **EnerjİZeka** ile son 10'da final sunumu yaptım.

---

### Deneyim

- **Veri Mühendisliği Ekip Üyesi · TUSAŞ LIFT UP** *(Ekim 2026 – Devam)*  
  Savunma sanayi otoklav kürleme verilerini şartname limitlerine göre denetleyen Excel VBA otomasyonu, büyük veri akışlarında bellek optimizasyonu ve yüksek güvenlikli yerel yapay zekâ modülleri.
- **Veri ve Yapay Zekâ Stajyeri · Morexim** *(Ekim – Aralık 2026)*  
  14,7M Avrupa sicil kaydından süzülen 1,64M şirket için DuckDB/Python sınıflandırma ve çok kaynaklı enrichment hattı (`262.715` hedef firmada kapsam `%2,7 → %32,3`, `427.150` kanal). Sayfa kanıtı + DNS/MX (`%99,2`) + E.164 (`%100`) doğrulama, KVKK/GDPR izolasyonlu `15.683` muhatap kişi çıkarımı ve `513+` testli SHA-256 teslim paketleri.
- **Ar-Ge Stajyeri (3D Computer Vision) · ProSicht, Sakarya Teknokent** *(Temmuz – Ağustos 2026)*  
  Mobil cihaz videolarından Gaussian Splatting tabanlı 3D sahne rekonstrüksiyonu ve yangın tespit simülasyonu entegrasyonu.
- **Lisans Araştırmacısı (AI/ML) · TÜBİTAK 2247-C STAR** *(Şubat – Ağustos 2026)*  
  Lityum-iyon bataryalarda SoH/SoC tahmini için sliding window öznitelik çıkarımı ve Bayesian tuning ile Random Forest / LSTM modelleri.
- **BT Stajyeri · Turkcell Global Bilgi** *(Haziran – Temmuz 2025)*  
  200+ bilgisayarın imaj/IP/VLAN kurulumu, Active Directory & VMware Horizon üzerinde 500+ erişim işlemi ve yönetici Power BI raporlaması.

---

### Teknik Yığın

| Alan | Araçlar ve Teknolojiler |
| :--- | :--- |
| **ML & LLM** | `PyTorch` · `TensorFlow` · `PEFT (DoRA/rsLoRA/QLoRA)` · `vLLM` · `scikit-learn` · `CatBoost / XGBoost / LightGBM` · `Optuna` · `Qdrant` · `Piper TTS` |
| **3D & Görüntü İşleme** | `Gaussian Splatting` · `VGGT-1B` · `Pixel3DMM` · `FLAME` · `pycolmap` · `OpenCV` · `MediaPipe` · `Three.js / WebGL` |
| **Veri & Backend** | `Python` · `DuckDB` · `SQLite (WAL)` · `Pandas / PyArrow` · `FastAPI` · `Docker Compose` · `CUDA` · `Pytest / Vitest` |
| **Frontend & Diğer** | `TypeScript` · `React / Next.js` · `Electron` · `Go` · `C++` · `C#` · `Java` · `SQL` |

---

### Medium Yazılarım

- [Federated Learning Nedir? Veri Gizliliğinde Yeni Çağ](https://medium.com/@canozyasar35/federated-learning-nedir-veri-gizlili%C4%9Finde-yeni-%C3%A7a%C4%9F-86d750b8ad98)
- [Makineler Sahiden Nasıl Öğreniyor?](https://medium.com/@canozyasar35/makine-sahiden-nas%C4%B1l-%C3%B6%C4%9Freniyor-veo-2-d%C3%B6nem-2-hafta-ders-notlar%C4%B1m-715a438c701b)
- [Hibernate ORM Nedir? Temel Özellikler](https://medium.com/@canozyasar35/hibernate-orm-object-relational-mapping-nedir-temel-%C3%B6zellikler-f07aba72407c)

Tüm yazılar → [medium.com/@canozyasar35](https://medium.com/@canozyasar35)

---

### GitHub İstatistikleri

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=can-ozyasar&show_icons=true&theme=github_dark&hide_border=true&bg_color=0d1117&title_color=38bdf8&icon_color=38bdf8&text_color=c9d1d9&locale=tr" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=can-ozyasar&show_icons=true&theme=default&hide_border=true&bg_color=ffffff&title_color=0284c7&icon_color=0284c7&text_color=334155&locale=tr" />
  <img height="175" alt="GitHub İstatistikleri" src="https://github-readme-stats.vercel.app/api?username=can-ozyasar&show_icons=true&theme=github_dark&hide_border=true&bg_color=0d1117&title_color=38bdf8&icon_color=38bdf8&text_color=c9d1d9&locale=tr" />
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=can-ozyasar&theme=github-dark-blue&hide_border=true&background=0d1117&ring=38bdf8&fire=38bdf8&currStreakLabel=38bdf8&locale=tr" />
  <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com?user=can-ozyasar&theme=default&hide_border=true&background=ffffff&ring=0284c7&fire=0284c7&currStreakLabel=0284c7&locale=tr" />
  <img height="175" alt="GitHub Streak" src="https://streak-stats.demolab.com?user=can-ozyasar&theme=github-dark-blue&hide_border=true&background=0d1117&ring=38bdf8&fire=38bdf8&currStreakLabel=38bdf8&locale=tr" />
</picture>

</div>
