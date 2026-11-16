# Sürüm Notları

Tüm sürümler: [Releases](https://github.com/konuksev/Pofyland/releases).

## 1.0.4 · 16 Kasım 2026
- **Tek tıkla güncelleme.** Yeni sürüm çıkınca menüdeki düğme "Güncelle (1.0.x)" olur: dmg iner, uygulama kendini değiştirir ve yeniden açılır. Günlük: `~/Library/Logs/pofy-update.log`.
- **Claude eklentisi uygulamayla eşit kalır.** Her açılışta `~/.claude/pofyland`'deki kopya uygulamanın içindekiyle karşılaştırılır, sürüm farklıysa yenilenir.
- İngilizce demo verisi (`/demo?lang=en`).

## 1.0.3 · 16 Kasım 2026
- Yeni ilk açılış sihirbazı: önce eklenti, sonra bildirim ve telefon; her ekranda bir cümle, tek düğme.
- Yeni **Hazır** ekranı: ilk Pofy'nin gelişini gösteren canlı satır; eksik adımlar kırmızı.
- "Sonra" sihirbazı kapatmaz, adımı atlar; sihirbaz her zaman Pofyland menüsü → Kurulum adımları'nda.
- Tanı betiği `doctor.sh`.

## 1.0.2 · 16 Kasım 2026
- Yeni oturum paneli `codex` ve `agy` komutlarını kendi Terminal `PATH`'inde de arar (nvm, volta, bun, pnpm).
- Komut bulunamazsa uyarı nasıl kurulacağını söyler.

## 1.0.1 · 16 Kasım 2026
- Tek komutla kurulum betiği (`install.sh`).
- İlk Intel (x86_64) sürümü.
- Bekleyen sorular için "Pofy karar versin"; plan onayında "Codex yapsın" devri.
- Yardımcılar: iş bitince commit önerisi, PR yorum ve CI takibi, limit dolarken Codex'e devir. Hepsi önce sorar.
- Kanıt ekran görüntüleri (telefon + masaüstü) Bugün kartında.
- Aletler (skill) listesi; uygulama kendi sürümünü bilir, güncelleme uyarısı doğru çalışır.

## 1.0.0 · 6 Kasım 2026
- İlk deneme sürümü, yalnız Apple Silicon.
