# project-ctx

A model-independent, queryable project context standard for developers and AI coding agents.

**Tasarım aşamasında.** İlk hedef, bir işlem anahtarından geçerli kurallara, gerekçelere, koda ve test kanıtlarına yerel bir sorguyla ulaşmak. Yeni bir oturumda aynı kararları yeniden araştırmak için harcanan zamanı ve maliyeti ölçmek istiyoruz.

## Önerilen kullanım

```sh
ctx map --json
ctx get loans.renew --json --budget 600
```

Bir kütüphane uygulamasında bu sorgu, kitabın ödünç süresini kimin uzatabildiğini, hangi rezervasyonların uzatmayı engellediğini ve bu kuralın hangi testle doğrulandığını göstermeli. Komutlar tasarım örneğidir. Anahtarı bilmeyen kullanıcı `ctx map` ile başlar. Henüz yayımlanmış bir CLI yok.

## Katkıda bulunmak

[v0.1 sözleşmesi](docs/design.md), [kabul belgesi](docs/acceptance.md) ve [kapsam kararı](docs/decisions/0001-v0.1-kapsami.md) üzerinden başlayın. Örnek proje yapıları ve sınır durumları için [Issues](https://github.com/akgngr/project-ctx/issues) bölümünü kullanabilirsiniz. Örneklerde kurgusal veriler kullanın.
