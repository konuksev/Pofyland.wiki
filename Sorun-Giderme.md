# Sorun Giderme

## Tanı betiğini çalıştır

Sorunlu Mac'te Terminal'e yapıştır:

```sh
curl -fsSL https://raw.githubusercontent.com/konuksev/Pofyland/main/doctor.sh | sh
```

Hiçbir şeyi değiştirmez. Şunları denetler ve ✓ / ✗ yazar:
- uygulama (kurulu mu, sürümü, çalışıyor mu, içinde eklenti var mı),
- arka plan sunucusu (LaunchAgent `com.poflow.pofy-aqua`, 127.0.0.1:7433'te cevap veriyor mu),
- son 10 dakikada yazılmış oturum kayıtları,
- Claude Code ve eklenti (`claude` bulundu mu, `pofyland` marketplace'i, `pofy-live@pofyland` kurulu ve açık mı),
- Codex ve Antigravity (isteğe bağlı),
- günlüklerin son satırları.

Çıktıda yalnız yollar ve sürümler var, gizli bir şey yok; [issue](https://github.com/konuksev/Pofyland/issues/new?template=bug_report.yml)'ya yapıştırabilirsin.

## Eklentiyi onar

Denizin boş kalmasının en sık nedeni Claude eklentisinin kurulmamış olması ("Eklentiyi kur" atlandı ya da o sırada `claude` yoktu).

```sh
curl -fsSL https://raw.githubusercontent.com/konuksev/Pofyland/main/doctor.sh | sh -s -- --fix
```

Sonra açık Claude oturumlarını ve Claude uygulamasını yeniden başlat. Yeni oturumlar denize gelir.

## Sık sorunlar

### Hiç Pofy gelmiyor
1. Pofyland menüsü → **Kurulum adımları** → "Claude eklentisi" tamam mı?
2. Eklentiden önce açılmış oturumlar yeniden başlatılmalı.
3. `claude` komut olarak kurulu mu? Claude masaüstü uygulaması tek başına eklentiyi kurmaz. Kur:
   `curl -fsSL https://claude.ai/install.sh | bash`, sonra yukarıdaki gibi onar.
4. Hâlâ yoksa tanı betiğini çalıştır ve ilk ✗'e bak.

### Telefonda "Mac'e ulaşılamıyor"
Neredeyse her zaman Mac uykuya geçmiştir (kapak kapalı, pilde). Prizde tut ve kapak kapalıyken uykuyu kapat
(Sistem Ayarları → Pil → Seçenekler, ya da **Kurulum adımları**'ndaki güç ayarı). Tailscale iki cihazda açık ve aynı hesapta olmalı.

### iPhone'a bildirim gelmiyor
Web bildirimi yalnız Ana Ekran simgesinden çalışır: Safari → Paylaş → **Ana Ekrana Ekle**, oradan aç, bildirimlere izin ver.

### macOS uygulama hasarlı ya da engellendi diyor
Uygulama henüz Apple imzalı değil. `xattr -dr com.apple.quarantine /Applications/Pofyland.app` çalıştır ya da
**Sistem Ayarları → Gizlilik ve Güvenlik → Yine de Aç**. Kurulum betiği bunu kendisi yapar.

### "Sunucu cevap vermiyor"
Pofyland'ı kapatıp yeniden aç; arka plan sunucusunu yeniden kurar. Günlükler: `~/Library/Logs/pofy-aqua.log` ve `~/Library/Logs/pofy-aqua-install.log`.

### Güncelleme olmadı
`~/Library/Logs/pofy-update.log`'a bak ya da kurulum komutunu yeniden çalıştır.

### Codex ya da Antigravity oturumları gelmiyor
Tanı betiği `codex` / `agy` bulunuyor mu gösterir. Pofyland bunları kurmaz: Codex için `npm i -g @openai/codex` ya da ChatGPT uygulaması,
Antigravity için antigravity.google.

## Günlükler

| Dosya | Ne |
|---|---|
| `~/Library/Logs/pofy-aqua.log` | arka plan sunucusu |
| `~/Library/Logs/pofy-aqua-install.log` | açılışta sunucu kurulumu |
| `~/Library/Logs/pofy-update.log` | tek tıkla güncelleme |

Hâlâ olmuyor mu? Tanı çıktısıyla [issue aç](https://github.com/konuksev/Pofyland/issues/new?template=bug_report.yml) ya da [Telegram grubunda](https://t.me/+nYWyvW484xxmYjBk) sor.
