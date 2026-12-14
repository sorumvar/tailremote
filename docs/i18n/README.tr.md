<div align="center">

<br />

<img src="../assets/logo.png" width="88" height="88" alt="TailRemote" />

# TailRemote

**0,5 MB'lık yerel uzak masaüstü (macOS · Windows · Omarchy); son derece düşük gecikme, yağ gibi akıcı, Tailscale üzerine kurulu.**

**[Web sitesi](https://tailremote.com)** &nbsp;·&nbsp; **[Belgeler](https://tailremote.com/docs)** &nbsp;·&nbsp; **[SKILL.md](../../SKILL.md)** &nbsp;·&nbsp; **[Destek ol](https://buymeacoffee.com/lewisorton)**

<sub>
<a href="../../README.md">English</a> ·
<a href="README.zh-CN.md">简体中文</a> ·
<a href="README.zh-TW.md">繁體中文</a> ·
<a href="README.ja.md">日本語</a> ·
<a href="README.ko.md">한국어</a> ·
<a href="README.de.md">Deutsch</a> ·
<a href="README.fr.md">Français</a> ·
<a href="README.es.md">Español</a> ·
<a href="README.pt.md">Português</a> ·
<b>Türkçe</b>
</sub>

<br /><br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/hero-light.svg" />
  <img src="../assets/hero-dark.svg" width="900" alt="TailRemote: macOS, Windows ve Omarchy (Arch Linux · Hyprland) için 0,5 MB'ın altında yerel uzak masaüstü sunucusu; Tailscale veya yerel ağ üzerinden P2P WebRTC ile herhangi bir tarayıcıya 120 fps donanım HEVC yayını yapar" />
</picture>

</div>

<br />

> Her modern tarayıcı, WebRTC üzerinden donanım HEVC görüntüsünü zaten çözebiliyor. Cihazlarınız zaten şifreli bir WireGuard tüneli paylaşıyor. Yine de uzak masaüstü yazılımları hâlâ 100 MB'lık Electron istemcileri, bulut hesapları ve üçüncü taraf aktarma sunucuları istiyor.
>
> **TailRemote, eksik olan o 0,5 MB'lık yerel sunucu.** macOS, Windows ya da Omarchy'ye (Arch Linux · Hyprland) kurun; herhangi bir bilgisayarda, iPad'de veya telefonda bir bağlantı açın ya da QR kodu okutun. Ekranınız karşınızda olsun: saniyede 120 kareye kadar, eşler arası (P2P).

<br />

## Hızlı Başlangıç

Yapay zekâ asistanınızdan kurmasını isteyin:

```text
Read https://tailremote.com/SKILL.md and install TailRemote on this machine.
```

Ya da klasik yolu tercih ediyorsanız:

| Platform | Gereksinimler | Doğrudan indirme |
| :--- | :--- | :--- |
| **macOS** | macOS 13.0+ (Apple Silicon) | [TailRemote-arm64.dmg](https://github.com/LewisOrton/tailremote/releases/latest/download/TailRemote-arm64.dmg) (0,50 MB) · [R2 yansısı](https://dl.tailremote.com/releases/latest/TailRemote-arm64.dmg) |
| **Windows** | Windows 10 / 11 (x64) | [TailRemote-windows-x64-setup.exe](https://github.com/LewisOrton/tailremote/releases/latest/download/TailRemote-windows-x64-setup.exe) (0,47 MB) · [Taşınabilir .zip](https://github.com/LewisOrton/tailremote/releases/latest/download/TailRemote-windows-x64.zip) · [R2 yansısı](https://dl.tailremote.com/releases/latest/TailRemote-windows-x64-setup.exe) |
| **Omarchy** | Arch Linux · Hyprland (x86_64) | [Arch `.pkg.tar.zst`](https://github.com/LewisOrton/tailremote/releases/latest) (~293 KB) · `pacman -U tailremote-*.pkg.tar.zst` |

1. **Sunucuyu kurun:** Kontrol etmek istediğiniz bilgisayara kurun. macOS'ta **TailRemote.app**'i `/Applications` klasörüne sürükleyin ve **Ekran Kaydı** ile **Erişilebilirlik** izinlerini verin. Windows'ta tek dosyalık kurulum programını çalıştırın (bkz. [windows/README.md](../../windows/README.md)). Omarchy'de (Arch Linux · Hyprland) `.pkg.tar.zst` paketini `sudo pacman -U tailremote-*.pkg.tar.zst` ile kurun ve kullanıcı hizmetini `systemctl --user enable --now tailremote-host.service` ile etkinleştirin.
2. **HTTPS sertifikalarını etkinleştirin:** Bunu [Tailscale yönetim panelinde](https://login.tailscale.com/admin/dns) yapın. Ya da yerel ağlar, Headscale, NetBird, ZeroTier veya kendi WireGuard kurulumunuz için TailRemote'u **LAN / VPN** moduna alın.
3. **Bağlanın:** Herhangi bir tarayıcıda `https://<bilgisayarınız>.ts.net:7443` adresini açın veya TailRemote'taki QR kodu okutun. Ayrı bir TailRemote görüntüleyici uygulamasına gerek yok. Tailscale modunda izlediğiniz cihazın tailnet'e erişimi olmalı; LAN / VPN modunda doğrudan açabilirsiniz.

> **Kısıtlayıcı Tailscale izinleri / güvenlik duvarları:** Web arayüzü `tcp:7443` kullanır; WebRTC medyası ise geçici eşler arası UDP (`udp:*`) kullanır. ICE bağlantısının `checking` aşamasında takılmaması için izleyiciden sunucuya ikisine de izin verin.

<br />

## Karşılaştırma

| | **TailRemote** | TeamViewer / AnyDesk | RustDesk | Parsec | Moonlight + Sunshine |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Tarayıcıdan izleme (uygulama gerekmez)** | **Evet (her tarayıcı)** | Web (hesap / bulut) | Web (Pro / önizleme) | Hayır | Hayır |
| **Sunucu paket boyutu** | **0,50 MB** macOS / **0,47 MB** Win / **~293 KB** Omarchy | ~100-200 MB+ | ~20-40 MB | ~25-70 MB | ~40-100+ MB |
| **Firma bulutu yok, ücret duvarı yok** | **Evet** (AGPL-3.0, Tailscale / yerel ağ) | Hayır (ücretli / açılır pencereler) | Kendi sunucunuz veya aktarıcı | Hesap / Warp ücretli | **Evet** (LAN / VPN) |
| **120 fps'e kadar donanım HEVC** | **Evet** | Hayır (ofis düzeyi FPS) | Kısmen | **Evet** | **Evet** |
| **Sanal ekran + ekrana uydurma** | **Evet** (yerel / tek tık VDD) | Sınırlı / ücretli | Elle kurulum | Ücretli (Warp) | Elle kurulum |
| **Uzaktan kilit açma (kilit ekranı / UAC)** | **Evet** (yerel yardımcı) | **Evet** | **Evet** | Sınırlı | **Evet** |
| **Yapay zekâ asistanına hazır CLI + `SKILL.md`** | **Evet** | Hayır | Hayır | Hayır | Hayır |
| **Teknik olmayan kullanıcıya anlık destek** | Hayır (Tailscale veya LAN/VPN gerekir) | **Evet** | **Evet** | Hesap | Hayır (LAN / VPN) |
| **Linux sunucu** | **Evet** (Omarchy · Arch / Hyprland) | **Evet** | **Evet** | Yalnızca istemci | **Evet** |
| **HDR / 4:4:4 / oyun kumandası yayını** | Hayır (4:2:0 SDR, masaüstü odaklı) | Hayır | Hayır | **Evet** (4:4:4 ücretli) | **Evet** |

<br />

## Perde Arkası

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/arch-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/arch-light.svg" />
  <img src="../assets/arch-dark.svg" width="900" alt="TailRemote aktarıcısız P2P mimarisi: herhangi bir tarayıcı, bulut sunucusu olmadan Tailscale WireGuard veya yerel ağ üzerinden WebRTC DTLS/SRTP ile macOS, Windows veya Omarchy sunucusuna doğrudan bağlanır" />
</picture>
<br /><br />
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/stack-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/stack-light.svg" />
  <img src="../assets/stack-dark.svg" width="900" alt="TailRemote çatısız yerel yığını: ScreenCaptureKit, DXGI ve Hyprland yakalama; VideoToolbox, NVENC/AMF/QSV ve VA-API HEVC kodlama; Electron veya Qt olmadan özel TailRTC" />
</picture>
<br /><br />
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://tailremote.com/api/size-history.svg?theme=dark" />
  <source media="(prefers-color-scheme: light)" srcset="https://tailremote.com/api/size-history.svg?theme=light" />
  <img src="https://tailremote.com/api/size-history.svg?theme=dark" width="900" alt="TailRemote sürüm dosya boyutu geçmişi: imzalı macOS .dmg, Windows setup.exe ve Omarchy .pkg.tar.zst paketlerinin sürümler boyunca 500 KB sınırına göre takibi" />
</picture>
</div>

<br />

- **Saf C ile yazılmış özel WebRTC motoru (`TailRTC`):** Google'ın megabaytlarca tutan `libwebrtc` kütüphanesinin yerine küçük bir C11 yığını ([`tailrtc/`](../../tailrtc/README.md)) kullanır. Donanım HEVC/H.264 görüntü (`VideoToolbox`, NVENC, AMF, QuickSync, VA-API), Opus ses (macOS'ta Apple `AudioToolbox`, Windows ve Linux'ta depo içi `TailOpus`), tıkanıklık denetimi ve veri kanallarını destekler. İmzalı macOS `.dmg` dosyasını **`0,50 MB`**'a indirir.
- **Hiçbir çatıya dayanmayan yerel sunucular:** Doğrudan işletim sistemi arayüzleriyle yazıldı. macOS'ta saf AppKit ve `Network.framework`; Windows'ta saf Win32/Direct2D ve Winsock2 (`0,47 MB` kurulum dosyası); Omarchy'de (`Arch Linux · Hyprland`, `~293 KB` `.pkg.tar.zst` paketi) saf C11 Wayland Hub arayüzü, PipeWire ses, Wayland giriş/pano, ekranı otomatik uyandırma ve uykuyu engelleme ile Wake-on-LAN. WebView yok, FFmpeg yok, paketlenmiş çalışma zamanı DLL'i yok.
- **Masaüstü ve dokunmatik için tasarlandı:** macOS ve Windows'ta çerçevesiz bir masaüstü uygulama penceresi, Omarchy'de yerel bir Wayland Hub arayüzü olarak açılır. Telefon ve tabletlerde akıcı yerel imleç, tek elle basılı tutup kaydırarak sürükleme yapılabilen yüzen dokunmatik kontroller, işletim sistemine göre değişen değiştirici tuşlar (`⌘ ⌃ ⌥ ⇧` / `Ctrl Win Alt`), **`Maxxing`** / **`Veri Tasarrufu`** yayın modları ve sürükle-bırak dosya aktarımı (**İndirilenler**, **Masaüstü**, **Pano**) sunar.
- **Sanal ekranlar ve uzaktan kilit açma:** Ekranı olmayan Mac'lerde yerel HiDPI sanal ekranlar oluşturur, Windows'ta tek tıkla kurulan imzalı bir sanal ekran sürücüsü sunar, Omarchy'de Hyprland ekransız sanal ekranlarını (`--headless`) destekler. İsteğe bağlı yerel bir arka plan yardımcısıyla kilit ekranını açabilir ve UAC onaylarını uzaktan yanıtlayabilirsiniz.

### `TailRTC` ve `WebRTC M158` Karşılaştırması

Apple M3 Pro üzerinde (`macOS 27.2`, `swift test -c release`, commit `ed1e234`), yüksek ayrıntılı modern bir tasarımcı masaüstü iş yüküyle (`1440p60` ve `4K60 HEVC`) ölçüldü. Hem Google `libwebrtc M158` hem de `TailRTC`, tohumlanmış bir UDP ağ bozulması vekil sunucusu üzerinden aynı kara kutu `libwebrtc M158` alıcısına beslendi (ayrıntılar için [tailrtc/README.md](../../tailrtc/README.md)):

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/bench-tailrtc-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/bench-tailrtc-light.svg" />
  <img src="../assets/bench-tailrtc-dark.svg" width="900" alt="Apple M3 Pro üzerinde TailRTC ile Google libwebrtc M158 Release karşılaştırması: 1440p60 HEVC tam p99 gecikmede -%85, 4K60 HEVC tam p99'da -%73, 4K60 CPU'da -%50, tıkanıklık adımı p95 gecikmede -%90, kare kaybında -%75 ve dosya boyutunda -%96" />
</picture>
</div>

### `TailHTTP` Karşılaştırması (`Network.framework` ve saf Winsock2)

Her iki sunucu da üçüncü taraf HTTP kütüphanelerinin (macOS'ta `FlyingFox`, Windows'ta `cpp-httplib`) yerine, kara kutu sözleşme testleriyle doğrulanmış, bu iş için yazılmış RFC 9112 HTTP/1.1 sunucuları (`TailHTTP`, platform başına ~520 satır) kullanır:

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/bench-tailhttp-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="../assets/bench-tailhttp-light.svg" />
  <img src="../assets/bench-tailhttp-dark.svg" width="900" alt="macOS (FlyingFox 0.27.1'e göre: parçalı yüklemede 4,25 kat hız, en yüksek RAM'de -%97, dosya boyutunda -%35) ve Windows (cpp-httplib 0.20.1'e göre: eşzamanlı API'de 6,46 kat hız, en yüksek RAM'de -%89) üzerinde TailHTTP yerel döngü karşılaştırması" />
</picture>
</div>

<br />

## Komut Satırı ve Yapay Zekâ Asistanları

macOS, Windows ve Omarchy; insanlar ve yapay zekâ asistanları için düz metin çıktılı, sade bir `tailremote` komut satırı aracıyla gelir (bkz. [SKILL.md](../../SKILL.md)):

```sh
tailremote start                                           # Sunucuyu sessizce başlat ve adresi yazdır (Omarchy: tailremote up)
tailremote status                                          # Adres, ekranlar, izinler, etkin oturumlar ve eşler
tailremote wake <peer|mac>                                 # Uyuyan bir eşi yerel ağ veya Tailnet aktarıcısı üzerinden uyandır (macOS / Windows)
tailremote display add --width 1920 --height 1080 --hidpi  # 2x HiDPI sanal ekran oluştur (macOS)
tailremote stop                                            # Sunucuyu durdur (Omarchy: systemctl --user stop tailremote-host.service)
```

<details>
<summary><b>Kaynaktan derleme ve geliştirme</b></summary>

<br />

```sh
# macOS (Swift 5.10+ / Xcode Command Line Tools)
./macos/install.sh
open ~/Applications/TailRemote.app

# Windows (CMake 3.24+ / Visual Studio 2022 Build Tools)
.\windows\build.ps1 -Architecture x64

# Omarchy / Arch Linux (CMake + Ninja + Wayland + PipeWire)
./tailrtc/scripts/build_mbedtls_min.sh
cmake -S linux -B linux/build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build linux/build
```

Apple onaylama süreci (`macos/release.sh`), karşılaştırma düzeneği ve uçtan uca test talimatları için **[docs/DEVELOPMENT.md](../DEVELOPMENT.md)** belgesine bakın.

</details>

<br />

## Felsefe

Sırada Omarchy / Hyprland dışındaki Linux masaüstlerine daha geniş destek var.

TailRemote, **kendi görüşleri olan, açık kaynaklı** (ancak dış katkıya açık olmayan) ve sıfırdan, bağımsız biçimde geliştirilen bir projedir. Bu yüzden dışarıdan gelen pull request'ler ve önerilen kod yamaları ya da uygulamalar gerekmez ve kabul edilmez (PR'lar otomatik olarak kapatılır). Gerçekten işe yarayan şey; net hata raporları ve yeniden üretme adımları, test senaryoları, gerçek dünyadan tanılama bilgileri (`tailremote status` dahil) ya da özellik ve tasarım önerileri içeren bir [Issue](https://github.com/LewisOrton/tailremote/issues) açmaktır.

<br />

## Yıldız Geçmişi

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://tailremote.com/api/stars.svg?theme=dark" />
  <source media="(prefers-color-scheme: light)" srcset="https://tailremote.com/api/stars.svg?theme=light" />
  <img src="https://tailremote.com/api/stars.svg?theme=dark" width="900" alt="TailRemote GitHub yıldız geçmişi grafiği" />
</picture>
</div>

<br />

## Destek

TailRemote ücretli bir uzak masaüstü aboneliğinin yerini aldıysa ya da sizi bir dertten kurtardıysa, geliştirmenin sürmesine destek olmayı düşünebilirsiniz:

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support%20TailRemote-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=000000)](https://buymeacoffee.com/lewisorton)

---

<div align="center">

<sub>
<a href="../../LICENSE">AGPL-3.0</a> lisansıyla sunulmaktadır · <a href="../../SECURITY.md">Güvenlik</a> · <a href="../../THIRD_PARTY_LICENSES.md">Üçüncü taraf lisansları</a><br />
Geliştiren: <a href="https://lewiso.com/about">Lewis Orton</a> · <a href="https://x.com/mumblinglewis">X (@mumblinglewis)</a> · <a href="https://buymeacoffee.com/lewisorton">Destek ol</a>
</sub>

</div>
