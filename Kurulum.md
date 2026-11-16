# Kurulum

**Gerekenler**
- macOS 13 (Ventura) ya da üstü, Apple Silicon ya da Intel.
- [Claude Code](https://claude.com/claude-code): Terminal'de `claude` komutu çalışmalı. Claude masaüstü uygulaması tek başına yetmez,
  çünkü Pofyland eklentisi bu komutla kurulur. Komut yoksa da Pofyland kurulur; eklentiyi sonra menüden eklersin.
- İsteğe bağlı: oturumlarının da denize gelmesini istersen Codex (`npm i -g @openai/codex` ya da ChatGPT uygulaması) ve Antigravity.
- İsteğe bağlı: telefon görünümü için Mac'te ve telefonda [Tailscale](https://tailscale.com).

## Tek komut (önerilen)

Terminal'i aç, yapıştır, Enter'a bas:

```sh
curl -fsSL https://raw.githubusercontent.com/konuksev/Pofyland/main/install.sh | sh
```

Betik şunları yapar:
1. macOS 13 ya da üstü olduğunu denetler, işlemcine uygun sürümü seçer (`arm64` ya da `x86_64`; donanıma baktığı için Rosetta'daki terminal onu yanıltmaz).
2. Bu depodaki en son sürümün dmg'sini indirir.
3. Açık Pofyland'ı kapatır, **Pofyland.app**'i **/Applications**'a kopyalar, karantina işaretini kaldırır.
4. Uygulamayı açar. [[İlk Açılış|Ilk-Acilis]] sihirbazı başlar.

`sudo` istemez. /Applications yazılabilir değilse `~/Applications` kullanılır. Bir dakikadan kısa sürer.

### Seçenekler

`sh`'nin önüne yaz:

| Değişken | Örnek | Etkisi |
|---|---|---|
| `POFYLAND_VERSION` | `v1.0.3` | en sonuncusu yerine belirli bir sürümü kurar |
| `POFYLAND_DEST` | `~/Applications` | başka bir klasöre kurar |
| `POFYLAND_NO_OPEN` | `1` | kurduktan sonra açmaz |

```sh
curl -fsSL https://raw.githubusercontent.com/konuksev/Pofyland/main/install.sh | POFYLAND_VERSION=v1.0.3 sh
```

## Elle kurulum

1. [En son sürümden](https://github.com/konuksev/Pofyland/releases/latest) işlemcine uygun dosyayı indir:
   `Pofyland-…-arm64.dmg` (Apple Silicon, M1 ve sonrası) ya da `Pofyland-…-x86_64.dmg` (Intel).
   Emin değil misin? Apple menüsü → Bu Mac Hakkında: "Çip: Apple M…" ise arm64, "İşlemci: Intel" ise x86_64.
2. dmg'yi aç, **Pofyland**'ı **Applications**'a sürükle.
3. Uygulama henüz Apple imzalı değil, bu yüzden macOS ilk açılışı engeller. Ya
   **Sistem Ayarları → Gizlilik ve Güvenlik** → en alttaki *"Pofyland engellendi"* satırı → **Yine de Aç**, ya da Terminal'de:
   ```sh
   xattr -dr com.apple.quarantine /Applications/Pofyland.app
   ```
4. Aç. [[İlk Açılış|Ilk-Acilis]] ile devam et.

## Sonra

- [[İlk Açılış|Ilk-Acilis]]
- Bir şey olmadı: [[Sorun Giderme|Sorun-Giderme]]
