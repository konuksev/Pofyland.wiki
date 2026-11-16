# Gizlilik ve Güvenlik

**Her şey Mac'inde çalışır.**

- Pofyland sunucusu yalnız **127.0.0.1:7433**'te dinler; ağındaki başka makineler açamaz.
- Oturum özetleri, komutlar ve dosya yolları Mac'ten çıkmaz. Pofyland bulutu yoktur.
- Telefon Mac'e doğrudan **Tailscale**'in şifreli ağıyla, yalnız kendi cihazların arasında bağlanır.
- Bildirimler standart web push (VAPID) ile gider. Anahtarlar `~/Library/Application Support/PofyAqua` altında, yalnız senin hesabın okuyabilir.
- Uygulama günde bir kez bu deponun GitHub sürümlerine yeni sürüm var mı diye bakar. Başka bir şey gönderilmez.
- Dış servise dokunan isteğe bağlı yardımcılar (Ulak için Gmail, PR yorumları için GitHub) senin kendi oturumlarını kullanır ve yapmadan önce sorar.
  Posta göndermek her zaman senin kararın.

**Kurulum betiği neye dokunur:** dmg'yi bu deponun sürümlerinden indirir, yalnız Applications klasörüne yazar (`sudo` yok) ve kopyalanan uygulamanın
karantina işaretini kaldırır. Çalıştırmadan önce okuyabilirsin: [install.sh](https://github.com/konuksev/Pofyland/blob/main/install.sh).

**Güvenlik açığı mı buldun?** Lütfen herkese açık issue açma; [SECURITY.md](https://github.com/konuksev/Pofyland/blob/main/SECURITY.md)'deki yolu izle.
