# Telefon Kurulumu

Aynı deniz telefonunda da açılır. Bir Pofy beklemeye geçince bildirim gelir; dokununca kart açılır, cevabı oradan verirsin.

<p align="center"><img src="https://raw.githubusercontent.com/konuksev/Pofyland/main/docs/pofyland-telefon.png" width="320" alt="Telefonda Pofyland"></p>

## Nasıl bağlanır

Pofyland sunucusu yalnız Mac'inde dinler. Telefon ona **Tailscale** üzerinden ulaşır: kendi cihazların arasında şifreli, özel bir ağ.
Arada Pofyland sunucusu yoktur; Tailscale hesabının dışındaki kimse açamaz.

## Adımlar

1. **Mac**'e ve **telefona** [Tailscale](https://tailscale.com/download) kur. İkisinde de **aynı hesapla** giriş yap ve aç.
2. Mac'te: Pofyland menüsü → **Kurulum adımları** → Telefon → **Pofyland’i Tailscale’e aç**. Bir QR kod çıkar.
3. QR kodu telefon kamerasıyla okut. Deniz Safari'de açılır.
4. iPhone'da bildirim için: Safari'de **Paylaş → Ana Ekrana Ekle**, Pofyland'ı yeni simgeden aç ve bildirimlere izin ver.
   (iOS web bildirimlerini yalnız Ana Ekran'a eklenmiş uygulamalara gönderir.)

## Mac'i ulaşılabilir tut

Telefon Mac'le yalnız Mac uyanıkken konuşabilir. Kapağı kapalı MacBook genelde uykuya geçer; o zaman telefonda **"Mac'e ulaşılamıyor"** görünür.

- Mac'i prizde tut ve uykuyu kapat: **Sistem Ayarları → Pil → Seçenekler**, ya da Pofyland'ın **Kurulum adımları**'ndaki güç ayarı.
- Tailscale iki cihazda da açık olmalı.

Daha fazlası: [[Sorun Giderme|Sorun-Giderme]]
