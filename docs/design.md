# Bir işlem anahtarıyla hangi proje bilgilerine ulaşabilmeliyiz?

## Sorun

Bir geliştirici veya kodlama ajanı yeni bir oturumda aynı modülleri, izinleri ve testleri tekrar araştırıyor. Bilgi önceki konuşmada kalırsa araç değiştiğinde kararın gerekçesi kayboluyor. Projenin kendi kaynaklarını küçük, doğrulanabilir parçalar halinde sorgulayabilmek istiyoruz.

## Örnek

Bir kütüphane uygulamasında “Başka bir okuyucunun ayırttığı kitabın ödünç süresi uzatılabilir mi?” sorusunu düşünelim. Önerilen sorgu şöyle.

```sh
ctx get loans.renew --json --budget 600
```

Bu kurgusal örnekte bekleyen rezervasyon uzatmayı engelliyor. Yanıt, bu kuralı ve gerekçesini, gereken izni, ilgili işlevi, davranışı sınayan testi ve varsa sonucun hangi kod sürümüne ait olduğunu göstermeli. Anahtarı bilmeyen kullanıcı için daha sonra `ctx find` eklenebilir.

## Tasarım önerileri

- **Kalıcı kimlik.** Önce projenin mevcut işlem kimliklerini kullan. Dosya taşındığında ya da işlev yeniden adlandırıldığında kimliği koru. Kopmuş bağı tahminle tamamlama.
- **Ortak sözleşme.** Anahtar, bağlantı türleri ve yanıt biçimi mimariden bağımsız olsun. Her proje kendi kaynaklarını bir adaptörle eşlesin. İndeks yeniden üretilebilsin.
- **Kapsam.** Proje, modül ve işlem kurallarını birlikte çöz. Aynı bilgiyi ikinci bir katalogda elle tutma. İsteğe bağlı ayrıntıları anahtarlarıyla listele.
- **Kanıt.** Testin bulunması, geçmesi ve güncel sürümde geçmesi ayrı durumlar. Statik bir bağlantı çalışma zamanı davranışını tek başına kanıtlamaz.
- **Yerel çalışma.** Okuma için hedef uygulamayı çalıştırma. Ağ, Git kancası ve model çağrısı varsayılan olarak kapalı kalsın. Sırları ve kişisel verileri indekse alma.

## İlk deneme için kabul koşulları

- [ ] Örnek bir TypeScript projesinde okuma, koşullu yazma ve ayrı onay gerektiren üç işlemi sorgula.
- [ ] Zorunlu kural silindiğinde veya anlamı tersine çevrildiğinde JSON biçimi geçerli kalsa bile içerik testi hatayı yakalasın.
- [ ] Seçilen sayaçla en küçük tam yanıt N token ise N sınırında başarılı ol. N−1 sınırında boş `stdout`, çıkış kodu 3 ve `stderr` üzerinde gereken en az token sayısını üret.
- [ ] Eksik modülü ve yanlış işlev bağlantısını tespit et. İlgisiz bir modül hatası, bağımsız olarak doğrulanabilen tekil sorguyu engellemesin. Tam tarama eksikse genel denetim başarısız olsun.
- [ ] İkinci bir dizin yapısında aynı sorguyu çekirdeği değiştirmeden çalıştır.
- [ ] Aynı görevleri temiz oturumlarda araçla ve araçsız karşılaştır. Kabul edilen görev başına maliyeti, müdahale süresini ve hataları raporla. Kısa komut çıktısı tek başına tasarruf kanıtı sayılmasın.

## Açık sorular

1. İş kuralının gerekçesiyle testi arasındaki bağı en az bakım yüküyle nerede tanımlarız?
2. Hangi bilgiler her yanıtta zorunlu olmalı, hangileri ikinci bir sorguya bırakılmalı?
3. Farklı modellerde token bütçesinin nasıl ölçüldüğünü kullanıcılara nasıl göstermeliyiz?
