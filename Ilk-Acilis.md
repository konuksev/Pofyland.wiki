# İlk Açılış

Pofyland ilk açıldığında dört adımlı bir sihirbaz seni kurulumdan geçirir. "Sonra" sihirbazı kapatmaz, yalnız o adımı atlar.
Sihirbazı istediğin zaman yeniden açabilirsin: Pofyland menüsü → **Kurulum adımları**.

## 1. Claude eklentisi

**Eklentiyi kur**'a bas. En önemli adım bu: eklentinin hook'ları her oturumun durumunu yazar; eklenti olmadan hiçbir oturum denize gelmez.

- Kurulumdan **sonra** açtığın oturumlar hemen gelir.
- **Zaten açık olan** oturumlar, onları (ve kullanıyorsan Claude uygulamasını) yeniden başlatınca gelir.
- Düğme hata verirse büyük ihtimalle Terminal'de `claude` yoktur. Claude Code'u kur, sonra yeniden bas ya da
  [[tanı betiğini --fix ile|Sorun-Giderme#eklentiyi-onar]] çalıştır.

## 2. Bildirimler

Bir Pofy beklemeye geçince ve uzun bir iş bitince haberin olsun diye bildirimlere izin ver. Bildirime tıklayınca o oturuma gidersin.

## 3. Telefon (isteğe bağlı)

Denizi telefonda aç, bildirim al. Tailscale gerekir; ayrıntılar [[Telefon Kurulumu|Telefon-Kurulumu]] sayfasında.
Şimdi atlayıp sonra **Kurulum adımları**'ndan dönebilirsin.

## 4. Hazır

Bir Claude Code oturumu aç ve ona bir iş ver. Birkaç saniye içinde canlı satır **"Pofy denizde"** olur.
Eksik adımlar kırmızı listelenir; tıklayınca o adıma dönersin.

## Kurulumdan sonra

- Menü çubuğundaki Pofy simgesine **tıkla**: deniz açılır / kapanır.
- **Sağ tıkla**: liste görünümü (bekleyen, çalışan, biten).
- Deniz bu Mac'te tarayıcıda da açılır: <http://127.0.0.1:7433>

Sonraki: [[Kullanım|Kullanim]]
