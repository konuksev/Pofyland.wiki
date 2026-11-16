# Güncelleme ve Kaldırma

## Güncelleme

Pofyland bu depoya günde bir kez bakar. Yeni sürüm çıkınca menüdeki düğme **Güncelle (1.0.x)** olur:

1. Pofyland menüsü → **Güncelle**.
2. dmg iner, uygulama kendini değiştirir ve yeniden açılır.
3. Sonraki açılışta `~/.claude/pofyland`'deki Claude eklentisi kopyası uygulamanın içindekiyle karşılaştırılır, gerekirse yenilenir
   (`claude plugin update` çalışır).

Günlük: `~/Library/Logs/pofy-update.log`.

**1.0.3 ya da daha eskisinde misin?** O sürümlerde Güncelle düğmesi yok. Kurulum komutunu bir kez çalıştır; sonrası tek tık:

```sh
curl -fsSL https://raw.githubusercontent.com/konuksev/Pofyland/main/install.sh | sh
```

Kurulum komutunu yeniden çalıştırmak her zaman güncelleme yerine de geçer.

## Kaldırma

Pofyland menüsü → **Kaldır**. Şunları siler:
- uygulamayı,
- arka plan sunucusunu (LaunchAgent),
- Claude eklentisini,
- istersen anahtarları ve ayarları (`~/Library/Application Support/PofyAqua`).
