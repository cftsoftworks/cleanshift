<div align="center">
  <img src="assets/lightlogo.png" alt="CleanShift Logo" width="260" />

  # CleanShift
  **Windows için Hafif, Modern Program Kaldırıcı ve Derin Artık Temizleyici**

  [![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-0078D4?style=flat-square&logo=windows)](https://github.com/cftsoftworks/CleanShift)
  [![Framework](https://img.shields.io/badge/.NET-8.0%20WPF-512BD4?style=flat-square&logo=dotnet)](https://dotnet.microsoft.com/)
  [![Language](https://img.shields.io/badge/Language-C%23-239120?style=flat-square&logo=csharp)](https://docs.microsoft.com/en-us/dotnet/csharp/)
  [![License](https://img.shields.io/badge/License-MIT-1DA890?style=flat-square)](LICENSE)

  *Kaldırılan yazılımların geride bıraktığı kayıt defteri anahtarlarını, geçici dosyaları, başlangıç kayıtlarını ve arka plan hizmetlerini güvenle temizleyin.*

  [Özellikler](#-özellikler) • [Ekran Görüntüleri](#-ekran-görüntüleri) • [Kurulum ve Derleme](#-kurulum-ve-derleme) • [Dil Desteği](#-çoklu-dil-desteği) • [Katkıda Bulunma](#-katkıda-bulunma)
</div>

---

## ✨ Özellikler

CleanShift, standart Windows Program Ekle/Kaldır aracının ötesine geçerek yazılımları ve kalıntılarını tek bir sade arayüzde yönetmenizi sağlar:

- **Modern ve Çerçevesiz Arayüz:** Açık (Light) ve Karanlık (Dark) tema desteği, yuvarlatılmış pencere köşeleri (`WindowChrome` / DWM), özel başlık çubuğu ve ince kaydırma çubukları.
- **Hızlı Arama ve Akıllı Filtreleme:**
  - `Tüm Programlar`
  - `Büyük Programlar` (500 MB ve üzeri)
  - `Seyrek Kullanılanlar` (90 günü aşan veya kurulum tarihi belirsiz yazılımlar)
  - Yazılım adı, boyut ve tarihe göre anlık sıralama (`▲ / ▼`).
- **Tekli ve Toplu Kaldırma:** Onay kutularıyla birden fazla programı seçip sağ paneldeki dinamik özet kartından yönetin, tek tıkla **Temizle** ile seçimleri sıfırlayın.
- **Akıllı Sessiz Kaldırma (Silent Uninstall):** Kayıt defterindeki `QuietUninstallString` değerine öncelik verir; Inno Setup, NSIS ve MSI paketlerini otomatik sessiz parametrelerle (`/VERYSILENT`, `/qn` vb.) yürütür.
- **Zorla Kaldırma (Force Uninstall):** Kaldırma sihirbazı donan veya bozuk olan programları sihirbazı atlayarak doğrudan sistemden kaldırır:
  1. Kilitli dosyaları açmak için programa ait arka plan süreçlerini (`KillAppProcesses`) sonlandırır.
  2. İlişkili Windows Hizmetlerini (`Services`) durdurup siler (`sc stop` / `sc delete`).
  3. Kurulum klasörünü (`Program Files`, `System32` gibi kök dizinleri koruyarak) temizler.
  4. Doğrudan `RegistryKeyPath` üzerinden Windows Uninstall kaydını siler.
  5. `Run` anahtarları ve `Shell:Startup` kısayollarını temizler.
- **Derin Artık Tarama ve Güvenli Temizlik:**
  - `AppData`, `LocalAppData`, `CommonApplicationData` ve `HKCU` / `HKLM` (32 & 64-bit) kovanlarını tarar.
  - Microsoft, Windows, Google, Adobe, Intel, AMD, NVIDIA gibi korumalı üretici anahtarlarına dokunmaz.
  - İsteğe bağlı kaldırma öncesi **Sistem Geri Yükleme Noktası** oluşturma.
  - Otomatik temizleme veya kullanıcı onaylı liste görünümü.
- **Özet Sonuç Kartları:** İşlem sonunda silinen kayıt defteri girdisi sayısını ve temizlenen dosya boyutunu modern kartlarla raporlar.

---

## 📸 Ekran Görüntüleri

| Açık Tema (Ana Ekran) | Kaldırma Onayı ve Zorla Kaldır | Tamamlandı Özeti |
| :---: | :---: | :---: |
| ![Ana Ekran](screenshots/main-light.png) | ![Kaldırma Modalı](screenshots/uninstall-modal.png) | ![Sonuç Ekranı](screenshots/result-summary.png) |

---

## 🌍 Çoklu Dil Desteği

Dil dosyaları uygulamanın çalıştığı dizindeki `locale/` klasöründen dinamik olarak JSON formatında okunur:

- **Sistem Varsayılanı** (Windows arayüz diline göre otomatik seçim)
- **Türkçe** (`locale/tr.json`)
- **English** (`locale/en.json`)

Yeni bir dil eklemek için `locale/` klasörüne ilgili dil kodunda bir JSON dosyası (ör. `de.json`) ekleyebilirsiniz.

---

## 🚀 Kurulum ve Derleme

### Gereksinimler
- Windows 10 veya Windows 11 (x64)
- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)

### Kaynak Koddan Derleme

```powershell
# Depoyu klonlayın
git clone [https://github.com/cftsoftworks/CleanShift.git](https://github.com/cftsoftworks/CleanShift.git)
cd CleanShift

# Bağımlılıkları geri yükleyin ve derleyin
dotnet build -c Release -r win-x64

# Tek dosya (single-file) veya taşınabilir yayın oluşturun
dotnet publish -c Release -r win-x64 --self-contained false
