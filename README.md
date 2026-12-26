<div align="center">
  <img src="ui/assets/logo_light.png" alt="CleanShift Logo" width="84" />
  <h1>CleanShift</h1>
  <p><strong>Akıllı Temizle. Hızlı Çalış.</strong> · <em>Clean Smarter. Run Faster.</em></p>
  <p>
    Saf <strong>Rust</strong>, <strong>Slint UI</strong> ve doğrudan <strong>Win32 sistem API'leri</strong> ile geliştirilmiş modern, hafif ve reklamsız Windows program kaldırıcı, derin artık temizleyici ve yazılım bakım aracı.
  </p>

  <p>
    <img alt="Platform" src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-1DA890?style=flat-square&logo=windows" />
    <img alt="Language" src="https://img.shields.io/badge/Rust-2021-orange?style=flat-square&logo=rust" />
    <img alt="UI" src="https://img.shields.io/badge/UI-Slint%20Native-1DA890?style=flat-square" />
    <img alt="Version" src="https://img.shields.io/badge/Version-0.9.8-10B981?style=flat-square" />
  </p>
</div>

---

## Özellikler

### Program Kaldırma & Derin Artık Temizleme
- **Hızlı & Paralel Tarama:** `HKLM` (64-bit & 32-bit WOW6432Node), `HKCU` ve Microsoft Store (UWP / MSIX) uygulamalarını `rayon` ile paralel tarar; yükleyici türünü (MSI, Inno Setup, NSIS, WiX Burn, InstallShield, Squirrel, MSIX) ve bozuk/hayalet kayıtları otomatik algılar.
- **Akıllı Kaldırma Motoru:** `QuietUninstallString` ve yükleyici türüne özel sessiz parametreler kullanır; **Win32 Job Object + IOCP** ile alt süreç ağaçlarını takip ederek kaldırıcı gerçekten bitene kadar bekler.
- **Zorla Kaldır (Force Uninstall):** Kaldırıcısı bozulmuş veya yanıt vermeyen programlarda süreçleri ve servisleri durdurur (**Restart Manager** & **Native SCM**), korunan sistem köklerini asla etkilemeden ana kurulum klasörünü, kayıt defteri girdilerini ve başlangıç kayıtlarını temizler.
- **Derin Artık Tarayıcı:** Tüm kullanıcı profilleri (`AppData\Roaming`, `Local`, `LocalLow`, `Programs`), `ProgramData`, `Temp`, `Prefetch`, kısayollar (`.lnk`), zamanlanmış görevler ve 12+ kayıt defteri konumunda (`PackedGUID`, `MuiCache`, `AppCompatFlags`, `App Paths`, `FirewallRules`, `ContextMenu`, `WER LocalDumps` vb.) artakalan öğeleri ağaç yapısında listeler.
- **Güvenlik Önlemleri:**
  - Silme öncesinde tek tıkla **Windows Sistem Geri Yükleme Noktası** (`srclient.dll!SRSetRestorePointW`).
  - Silinen kayıt defteri anahtarları için otomatik **UTF-16LE `.reg` yedeği** ve uygulama içinden tek tıkla geri yükleme.
  - Kilitli dosyalar için yeniden başlatmada güvenli silme (`MoveFileExW` / `MOVEFILE_DELAY_UNTIL_REBOOT`).
  - Reparse point (NTFS Junction / Symlink) ve kritik sistem kökleri (`C:\Windows`, `Program Files`, `Users` vb.) için çok katmanlı koruma.

### 10 Araçlı Araç Kutusu (Toolbox)
| Araç | Açıklama |
| :--- | :--- |
| **Yükleme İzleyici** | Kurulum öncesi/sonrası sistem görüntüsü alıp eklenen klasör ve kayıt anahtarlarını kaydeder. |
| **Yazılım Güncelleyici** | Windows Paket Yöneticisi (`winget`) üzerinden eski yazılımları tarar ve tek tıkla günceller. |
| **Yazılım Sağlığı** | Çökme dökümleri, eski geçici dosyalar, kurulum dosyaları, bozuk kayıtlar, bildirimler ve uzantıları analiz edip ayrıntılı seçimle düzeltir. |
| **Tarayıcı Uzantıları** | Chrome, Edge, Brave, Opera, Opera GX, Vivaldi ve Firefox uzantılarını listeler, riskli izinleri vurgular ve kaldırır. |
| **İnatçı Program Kaldırıcı** | Kaldırıcısı eksik veya bozuk hayalet program kayıtlarını doğrudan temizler. |
| **Dosya İmha Aracı** | Dosya ve klasörleri 1, 3 (DoD 5220.22-M) veya 7 geçişli üzerine yazma ile kurtarılamaz şekilde siler. |
| **Yazılım Yeniden Yerleştirici** | Büyük programları farklı bir sürücüye taşır ve şeffaf **NTFS Junction** bağlantısı oluşturur. |
| **Bloatware Kaldırıcı** | Önceden yüklü Windows/OEM Mağaza uygulamalarını toplu olarak kaldırır. |
| **Windows Güncellemeleri** | Yüklü KB güncellemelerini listeler ve istenmeyenleri kaldırır. |
| **Başlangıç Yöneticisi** | `Run` kayıtları ve Başlangıç klasörü öğelerini yerel `StartupApproved` desteğiyle yönetir. |

### Modern Native Arayüz & Sistem Entegrasyonu
- **WebView2 / Electron Yok:** Doğrudan yerel derlenen **Slint** arayüzü sayesinde anlık açılış ve düşük bellek kullanımı.
- **Açık & Karanlık Tema:** Tek tıkla anlık tema değişimi.
- **Canlı Çoklu Dil Desteği:** `locale/tr.json` ve `locale/en.json` üzerinden yeniden başlatma gerektirmeden **Sistem Varsayılanı**, **Türkçe** ve **English** desteği.
- **Windows 11 Desteği:** Çerçevesiz DWM yuvarlatılmış köşeler (`DWMWA_WINDOW_CORNER_PREFERENCE`), kenarlardan yeniden boyutlandırma, **Windows 11 Görev Çubuğu İlerleme Çubuğu** (`ITaskbarList3`), tek örnek (Single Instance) kilidi, son pencere konumu/boyutu hatırlama ve isteğe bağlı **UAC uyarısını atla** (Windows Görev Zamanlayıcı) desteği.

---

## Proje Yapısı

```text
CleanShift Slint/
├── Cargo.toml                  # Rust paket ve Win32 özellik tanımları
├── build.rs                    # Slint derleme + Windows ikon/manifest gömme (winresource)
├── build-release.ps1           # Etkileşimli sürüm artırma, derleme, kod imzalama ve Inno Setup betiği
├── icons/
│   └── CleanShift.ico          # Uygulama ve kurulum ikonu
├── locale/
│   ├── tr.json                 # Türkçe dil dosyası
│   └── en.json                 # İngilizce dil dosyası
├── setup/
│   ├── CleanShift.iss          # Inno Setup 6 kurulum betiği (UTF-8 BOM)
│   ├── wizard_sidebar.bmp      # Kurulum sihirbazı sol görseli (164x314)
│   └── wizard_small.bmp        # Kurulum sihirbazı üst köşe logosu (55x58)
├── ui/
│   ├── app.slint               # Ana pencere, üst bar, program listesi ve özet paneli
│   ├── components.slint        # Özel checkbox, dropdown, butonlar ve dairesel progress spinner
│   ├── modals.slint            # Kaldırma akışı, Ayarlar & Hakkında ve onay diyalogları
│   ├── toolbox.slint           # 10 araçlı Araç Kutusu arayüzü
│   ├── theme.slint             # Açık / Karanlık renk paleti
│   ├── i18n.slint              # Canlı çoklu dil bağlamaları
│   ├── types.slint             # UI veri yapıları
│   └── assets/                 # Marka logoları (Light/Dark) ve CFT rozetleri
└── src/
    ├── main.rs                 # Giriş noktası, tek örnek kilidi, UAC yükseltme ve UI olay döngüsü
    ├── ui_state.rs             # Uygulama durumu, filtreleme, sıralama ve görev çubuğu koruması
    ├── scanner.rs              # Yüklü program & UWP tarayıcı
    ├── uninstaller.rs          # Akıllı kaldırma, Job Object takip ve Zorla Kaldır motoru
    ├── residuals.rs            # Derin dosya & kayıt defteri artık tarama ve temizleme
    ├── toolbox.rs              # Araç Kutusu yardımcı motorları ve Skip-UAC görev yönetimi
    ├── extensions_health.rs    # Tarayıcı uzantıları ve Yazılım Sağlığı motoru
    ├── startup.rs              # Windows Başlangıç Yöneticisi
    ├── backup.rs               # .reg yedekleme/geri yükleme, geçmiş ve ayarlar
    ├── win32_utils.rs          # Doğrudan Win32 API sarmalayıcıları
    ├── icons.rs                # Win32 ikon / PNG -> Slint Image dönüştürücü
    ├── locale.rs               # Harici + gömülü JSON yerelleştirme yükleyici
    └── models.rs               # Paylaşılan veri modelleri
```

---

## Gereksinimler

- **İşletim Sistemi:** Windows 10 / Windows 11 (64-bit)
- **Rust Toolchain:** Rust 1.78+ (`x86_64-pc-windows-msvc`) ve Visual Studio C++ Build Tools / Windows SDK (`rc.exe`)
- **Kurulum Paketi İçin (İsteğe Bağlı):** [Inno Setup 6](https://jrsoftware.org/isinfo.php)
  ```powershell
  winget install JRSoftware.InnoSetup
  ```

---

## Geliştirme ve Derleme

### Hızlı Geliştirme Çalıştırması
```powershell
cargo run
```

### Sürüm Derleme & Kurulum Paketi Oluşturma
Proje kök dizinindeki etkileşimli derleme betiğini çalıştırın:
```powershell
.\build-release.ps1
```

Açılan menüden ihtiyacınıza göre seçim yapabilirsiniz:
1. **Sadece Derleme:** Sürümü otomatik artırır, `cargo build --release` çalıştırır, `dist\CleanShift.exe` dosyasını imzalar ve `dist\locale\` dosyalarını kopyalar.
2. **Sadece Setup:** Mevcut `dist\CleanShift.exe` ile `dist\cleanshift-<versiyon>-windows-x64.exe` Inno Setup paketini oluşturup imzalar.
3. **Derleme + Setup (Varsayılan):** Hem portable ikili dosyayı hem de kurulum paketini tek seferde üretip imzalar.

Komut satırından doğrudan çalıştırmak için:
```powershell
.\build-release.ps1 -Mode BuildOnly
.\build-release.ps1 -Mode SetupOnly
.\build-release.ps1 -Mode BuildAndSetup -NoBump
```

---

## Hakkında

- **Şunun parçası:** Completely Free Tools (CFT)
- **Hazırlayan:** Osman ERGİN
