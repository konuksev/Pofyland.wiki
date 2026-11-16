# Kullanım

## Denizi okumak

| Pofy nerede | Anlamı |
|---|---|
| **Yüzüyor** | çalışıyor |
| **Camda, sana bakıyor** | izin, cevap ya da plan onayı bekliyor |
| **Dipte** | boşta ya da işi bitti |

- **Balon** son isteği ve ne yaptığını gösterir: "Düşünüyor · 10 sn", "Yazıyor", "Bash izni bekliyor · 1 dk". Üstüne gelince kart büyür.
- **Adalar:** her proje dipte bir adadır. Adadaki mercan projenin commit'leriyle büyür; yakında çalışılan proje öne gelir.
- **Kırmızı bağ:** iki oturum aynı dosyayı düzenlerse aralarındaki çizgi kırmızıya döner ve dosya adını yazar ("⚠ game.ts"); çakışmayı erken durdurursun.
- **Üst çubuk:** kaç oturum seni bekliyor, bugün ne bitti, kaç sorun var ve Claude / Codex limitlerinin ne kadarı kullanıldı.

## Bekleyen Pofy'ye cevap

- İzin isteklerine, sorulara ve plan onaylarına doğrudan kartta cevap verirsin; terminale dönmen gerekmez. Mesaj da yazabilirsin.
- Birden fazla bekleyen mi var? Kartlar sıraya girer; **‹ ›** aralarında gezdirir.
- **Pofy karar versin** soruyu bağlamı bilen Claude'a bırakır; ne seçtiğini ve nedenini söyler.
- Karttan **modeli** ya da **modu** (plan, otomatik) değiştirebilir, oturumu **durdurabilirsin**.

## Bildirimler ve gün

- Bir Pofy beklemeye geçince ve uzun bir iş bitince (süresi ve sonucuyla) macOS bildirimi. Tıklayınca oturuma gidersin.
- **Bugün** kartı: biten işler, süreler, commit'ler, sorunlar. Akşam bir bakışta günün özetini görürsün.

## Yardımcılar (isteğe bağlı, hep önce sorarlar)

Pofyland tekrar eden durumları fark eder ve yapmayı önerir. Bir kez **hep yap** dersen sonra kendisi yapar; öğrendiği her kuralı listesinden kapatabilirsin.

- "İş bitince commit edeyim mi?"
- "Limitin dolmak üzere, bunu Codex'e vereyim mi?"
- "Açık PR'ındaki yeni yorumları Pofy'ye ileteyim mi?"
- **Kanıt:** bir Pofy bir sayfayı düzenleyip "bitti" dediğinde projenin önizleme sunucusu açıksa telefon ve masaüstü boyunda ekran görüntüsü alınır;
  iddiaya değil resme bakarsın.
- **Ulak:** Gmail'i bağlarsan her yeni posta onu özetleyip cevap taslağı hazırlayan bir ulak olarak gelir. Göndermek senin kararın.

## Codex ve Antigravity

Köprüleri uygulamayla gelir. Bu araçlar kurulu ve açıkken oturumları da Pofy olarak denize gelir.
Uygulamadan yeni oturum başlatılabilir; `codex` ve `agy` kendi Terminal `PATH`'inde de aranır (nvm, volta, bun, pnpm kurulumları bulunur).
Pofyland bu araçları kurmaz, yalnız çalıştırır.
