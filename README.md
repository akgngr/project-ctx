# project-ctx

A model-independent, queryable project context standard for developers and AI coding agents.

**Tasarım aşamasında.** İlk hedef, bir işlem anahtarından geçerli kurallara, gerekçelere, koda ve test kanıtlarına yerel bir sorguyla ulaşmak. Yeni bir oturumda aynı kararları yeniden araştırmak için harcanan zamanı ve maliyeti ölçmek istiyoruz.

## Önerilen kullanım

```sh
ctx get loans.renew --json --budget 600
```

Bir kütüphane uygulamasında bu sorgu, kitabın ödünç süresini kimin uzatabildiğini, hangi rezervasyonların uzatmayı engellediğini ve bu kuralın hangi testle doğrulandığını göstermeli. Komut bir tasarım örneğidir. Henüz yayımlanmış bir CLI yok.

## Katkıda bulunmak

[İlk tasarım ve kabul koşulları](docs/design.md) üzerinden başlayın. Örnek proje yapıları ve sınır durumları için [Issues](https://github.com/akgngr/project-ctx/issues) bölümünü kullanabilirsiniz. Örneklerde kurgusal veriler kullanın.
