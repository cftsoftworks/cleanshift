<div align="center">

<p>
  <img src="assets/logo.png" alt="CleanShift İkon" height="52" align="center" />&nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand_dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/brand_light.png">
    <img alt="CleanShift" src="assets/brand_light.png" height="44" align="center">
  </picture>
</p>

<h3>Akıllı Temizle. Hızlı Çalış. — Modern Yerel Windows Program Kaldırıcı, Derin Artık Temizleyici &amp; Sistem Araç Kutusu</h3>

<p>
  <a href="https://github.com/cftsoftworks/cleanshift/releases/latest">
    <img src="https://img.shields.io/github/v/release/cftsoftworks/cleanshift?style=flat-square&color=1DA890&label=S%C3%BCr%C3%BCm" alt="Sürüm">
  </a>
  <a href="https://github.com/cftsoftworks/cleanshift/releases">
    <img src="https://img.shields.io/github/downloads/cftsoftworks/cleanshift/total?style=flat-square&color=0ea5e9&label=%C4%B0ndirme" alt="İndirme">
  </a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0284c7?style=flat-square&logo=windows&logoColor=white" alt="Platform">
  <img src="https://img.shields.io/badge/Motor-Yerel%20Rust%20%2B%20Slint-ea580c?style=flat-square&logo=rust&logoColor=white" alt="Motor">
  <img src="https://img.shields.io/badge/Lisans-%C3%9Ccretsiz-16a34a?style=flat-square" alt="Ücretsiz">
  <img src="https://img.shields.io/badge/Reklam%20%26%20Telemetri-Yok-64748b?style=flat-square" alt="Reklam ve Telemetri Yok">
</p>

<p>
  <a href="README.md">English</a> · <strong>Türkçe</strong>
</p>

</div>

---

**CleanShift**, eksiksiz program kaldırma, derin dosya ve kayıt defteri artığı temizliği, yazılım sağlığı analizi, tarayıcı uzantı yönetimi ve günlük Windows bakımı için **Rust** ve **Slint** ile geliştirilmiş hızlı, hafif ve reklamsız bir yerel masaüstü uygulamasıdır.

Electron veya WebView yükü olmadan tamamen yerel olarak çalışır; akıllı artımlı önbellekleme sayesinde anında açılır ve doğrudan Win32 sistem API'lerini kullanır.

## Ekran Görüntüleri

| Ana Pencere (Açık Tema) | Ana Pencere (Koyu Tema) |
| :---: | :---: |
| ![Ana Pencere Açık Tema](docs/screenshots/main-light.png) | ![Ana Pencere Koyu Tema](docs/screenshots/main-dark.png) |

| 10 Araçlık Yerleşik Araç Kutusu | Yazılım Sağlığı & Artık Temizleyici |
| :---: | :---: |
| ![Araç Kutusu](docs/screenshots/toolbox.png) | ![Yazılım Sağlığı](docs/screenshots/health.png) |

---

## Öne Çıkan Özellikler

### Akıllı & Zorla Kaldırıcı
- **Artımlı Önbellekleme ile Anında Açılış:** Yüklü program listesini yerel olarak önbelleğe alır ve sonraki açılışlarda yalnızca eklenen, değişen veya silinen uygulamaları tarar.
- **Kapsamlı Uygulama Tespiti:** 64-bit, 32-bit, kullanıcı bazlı ve Microsoft Store (UWP / MSIX) uygulamalarını paralel olarak tarar; yükleyici türlerini (MSI, Inno Setup, NSIS, WiX Burn, InstallShield, Squirrel, MSIX) ve bozuk/hayalet kayıtları otomatik ayırır.
- **Süreç Ağacı Takibli Kaldırma:** Desteklenen kaldırıcılara sessiz parametreleri otomatik uygular ve alt kaldırma süreçlerinin tamamen bitmesini bekledikten sonra artık taramasına geçer.
- **Zorla Kaldır:** Kaldırıcısı bozulmuş, yanıt vermeyen veya taşınabilir (portable) yazılımları süreçlerini sonlandırıp servislerini, klasörlerini ve kayıt defteri izlerini temizleyerek doğrudan kaldırır.
- **Toplu Kaldırma:** Birden fazla programı tek seferde seçip kesintisiz bir akışla kaldırabilirsiniz.

### Derin Artık Tarayıcı & Güvenlik Korumaları
- **Geniş Kapsamlı Artık Taraması:** `AppData\Roaming`, `Local`, `LocalLow`, `ProgramData`, `Temp`, `Prefetch`, kısayollar (`.lnk`), başlangıç girdileri, zamanlanmış görevler, güvenlik duvarı kuralları, sağ tık menüleri ve 12+ kayıt defteri konumunu tarayıp seçilebilir ağaç halinde sunar.
- **Sistem Geri Yükleme Noktası:** Kaldırma öncesinde tek tıkla Windows Sistem Geri Yükleme Noktası oluşturma seçeneği.
- **Otomatik Kayıt Defteri Yedeği (`.reg`):** Silinen kayıt defteri anahtarlarını UTF-16 `.reg` olarak yedekler; **Ayarlar → Geçmiş & Yedekler** üzerinden istediğiniz zaman tek tıkla geri yükleyebilirsiniz.
- **Yeniden Başlatmada Kilitli Dosya Temizliği:** Kullanımda olan kilitli dosyaları bir sonraki Windows başlangıcında otomatik silinmek üzere güvenle zamanlar.
- **Sistem Kök Klasörü Koruması:** `C:\Windows`, `Program Files`, `Users` gibi kritik dizinleri korur ve silme sırasında NTFS Junction / sembolik bağlantıları güvenle atlar.

### Yerleşik Araç Kutusu (10 Araç)

| Araç | Açıklama |
| :--- | :--- |
| **Yükleme İzleyici** | Yeni bir program kurmadan önce ve sonra sistem görüntüsü alarak eklenen tüm klasör ve kayıt defteri girdilerini kaydeder. |
| **Yazılım Güncelleyici** | Windows Paket Yöneticisi (`winget`) üzerinden güncel sürümü bulunan yazılımları tarar ve tek tıkla günceller. |
| **Yazılım Sağlığı** | Çökme dökümleri, eski geçici dosyalar, kurulum dosyaları, bozuk kaldırma kayıtları, rahatsız edici bildirimler, yüksek izinli tarayıcı uzantıları ve eski yazılımları ayrıntılı inceleme ve seçmeli düzeltme ile temizler. |
| **Tarayıcı Uzantıları** | Chrome, Edge, Brave, Opera, Opera GX, Vivaldi ve Firefox uzantılarını listeler, yüksek izinli eklentileri vurgular ve seçilenleri kaldırır. |
| **İnatçı Program Kaldırıcı** | Kaldırıcısı bozuk veya klasörü silinmiş hayalet program kayıtlarını doğrudan temizler. |
| **Dosya İmha Aracı** | Hassas dosya ve klasörlerin üzerine 1, 3 (DoD 5220.22-M) veya 7 geçiş yazarak kalıcı olarak imha eder. |
| **Yazılım Yeniden Yerleştirici** | Büyük programları farklı bir sürücüye taşır ve sorunsuz çalışmaya devam etmeleri için NTFS Junction bağlantısı oluşturur. |
| **Bloatware Kaldırıcı** | Windows veya OEM tarafından önceden yüklenmiş istenmeyen Mağaza uygulamalarını topluca kaldırır. |
| **Windows Güncellemelerini Kaldır** | Yüklü Windows KB güncellemelerini listeler ve sorun çıkaran güncellemeleri kaldırmanıza olanak tanır. |
| **Başlangıç Yöneticisi** | Windows açılışında otomatik başlayan uygulamaları (`Run` anahtarları ve Başlangıç klasörleri) yerel `StartupApproved` desteğiyle yönetir. |

### Windows 11 Entegrasyonu & Yerleşik Otomatik Güncelleme
- **Windows Gezgini Sağ Tık Menüsü:** Kısayollar (`.lnk`), uygulamalar (`.exe`) ve klasörler için isteğe bağlı *"CleanShift ile Kaldır"* ve *"CleanShift ile Zorla Kaldır"* menü seçenekleri.
- **GitHub Üzerinden Otomatik Güncelleme:** Arka planda yeni sürümleri denetler, güncellemeyi önceden indirir, alt kısımda **Hemen Yükle** çubuğunu gösterir ve hem **Kurulu** hem **Portable** sürümleri otomatik güncelleyip yeniden başlatır.
- **Modern Yerel Arayüz:** Anlık Açık / Koyu tema geçişi, **Türkçe** ve **İngilizce** dil desteği, Windows 11 yuvarlatılmış pencere köşeleri, görev çubuğu ilerleme göstergesi, son pencere boyutu/konumu hafızası, tek örnek koruması ve isteğe bağlı **UAC Uyarısını Atla** (Görev Zamanlayıcı) desteği.

---

## İndirme ve Kurulum

En güncel sürümü [**Releases (Sürümler)**](https://github.com/cftsoftworks/cleanshift/releases/latest) sayfasından indirebilirsiniz:

| Paket | Açıklama |
| :--- | :--- |
| **`cleanshift-<versiyon>-windows-x64.exe`** | **Windows Kurulum Programı *(Önerilen)*** — Türkçe ve İngilizce kurulum sihirbazı, Başlat Menüsü/Masaüstü kısayolları ve sağ tık menüsü entegrasyonu içerir. |
| **`cleanshift-<versiyon>-windows-x64.zip`** | **Portable (Taşınabilir) Sürüm** — İstediğiniz klasöre çıkarıp kurulum yapmadan doğrudan `CleanShift.exe`'yi çalıştırabilirsiniz. |

> **Windows SmartScreen Notu:** CleanShift, ücretli bir EV sertifikası yerine yerel CFTools güvenlik sertifikasıyla imzalanmış bağımsız ve ücretsiz bir projedir; ilk çalıştırmada Windows SmartScreen uyarısı çıkabilir. **Ek bilgi → Yine de çalıştır** seçeneğini kullanabilir veya kurulum sırasında isteğe bağlı olarak `CFToolsSecurity.cer` sertifikasını yükleyebilirsiniz.

---

## Dil Desteği ve Özelleştirme

CleanShift, **Türkçe** (`locale/tr.json`) ve **İngilizce** (`locale/en.json`) dil dosyalarıyla gelir; Windows sistem dilini otomatik algılar ve **Ayarlar → Genel** üzerinden yeniden başlatma gerekmeden anında değiştirilebilir.

`CleanShift.exe` yanındaki `locale/` klasöründeki JSON dosyalarını düzenleyerek arayüz metinlerini dilediğiniz gibi özelleştirebilirsiniz.

---

## Sistem Gereksinimleri

- **İşletim Sistemi:** Windows 10 veya Windows 11 (64-bit / x64)
- **Yetki:** Yönetici yetkisi (sistem uygulamalarını kaldırmak, servis silmek, `HKLM` kayıt defterini temizlemek ve geri yükleme noktası oluşturmak için gereklidir)

---

## Geri Bildirim ve Hata Bildirimi

Bir hata bulduysanız veya yeni bir özellik önermek istiyorsanız, Windows sürümünüz ve yeniden oluşturma adımlarıyla birlikte [**Issues**](https://github.com/cftsoftworks/cleanshift/issues) sekmesinden kayıt açabilirsiniz.

---

## Hakkında

- **Parçası:** Completely Free Tools (CFT)
- **Hazırlayan:** Osman ERGİN
- **Lisans:** %100 Ücretsiz — Reklam yok, abonelik yok, telemetri yok.
