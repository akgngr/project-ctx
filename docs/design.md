# project-ctx v0.1 sözleşmesi

Bu belge yalnızca yürürlükteki sözleşmeyi taşır. Kararın gerekçesi ve reddedilen seçenekler [0001 numaralı kararda](decisions/0001-v0.1-kapsami.md), hazır sayılma koşulları ve ölçüm [kabul belgesinde](acceptance.md) bulunur.

**Durum:** tasarım. Bu depoda henüz çalışan kod yok. Örnekler kurgusal bir kütüphane uygulamasındandır.

## Amaç

Yeni bir oturumdaki geliştirici veya ajan, işlem anahtarını bilmeden başlayıp doğru iş kuralına, gerekçesine, uygulandığı yere ve test kanıtına az araştırmayla ulaşabilmeli. Bilgi projenin kendi kaynaklarında kalır; `ctx` onu kalıcı anahtarlarla bağlar.

## Komutlar

```sh
ctx map --json
ctx get loans.renew --json --budget 600
ctx check --json
```

| Komut | Görevi |
|---|---|
| `map` | Bildirilmiş işlemlerin anahtarını ve tek cümlelik amacını listeler. Bütçeye sığmazsa önce modülleri verir. Taranamayan kaynak varsa bunu yazar. |
| `get` | Tek işlemin kurallarını, iznini, yerini ve kanıt özetini verir. |
| `check` | Bütün projede kopuk, çakışan ve çözülemeyen bağları arar. |

`find` ürüne dahil değildir. Yalnızca [ölçümde](acceptance.md#keşif-denemesi) `map` ile karşılaştırılan bir denemedir.

## Kapsam

| v0.1 | Ölçümden sonra | Kapsam dışı |
|---|---|---|
| `map`, `get`, statik `check` | `find`, `impact`, baz dal karşılaştırması | Kod üretme ve otomatik düzeltme |
| Bir TypeScript adaptörü, iki dizin yapısı | Başka dil adaptörleri, MCP, IDE | Model çağrısı |
| Hazır kanıt dosyasını okuma | Kalıcı indeks, yalnız değişen bağlam | Görev, sahiplik ve oturum durumu takibi |
| | Karar kayıtlarını ve modül yeteneklerini sorgulama | |

## `get` yanıtı

```json
{
  "schema_version": "0.1",
  "counter": { "name": "ornek-sayac", "version": "1" },
  "key": "loans.renew",
  "purpose": {
    "project": "Kütüphane ödünç işlemlerini yönetir.",
    "module": "Ödünç verme ve iade.",
    "operation": "Ödünç süresini uzatır."
  },
  "rules": [
    {
      "id": "loans.renew.no-pending-reservation",
      "scope": "operation",
      "text": "Bekleyen rezervasyon uzatmayı engeller.",
      "why": "Ayırtan okuyucu sırasını kaybetmemeli.",
      "source": "src/loans/policy.ts"
    }
  ],
  "permission": { "state": "declared", "id": "loans.renew" },
  "approval": { "state": "declared", "value": "none" },
  "source": { "path": "src/loans/renew.ts", "symbol": "renewLoan" },
  "tests": { "count": 1, "example": "src/loans/renew.test.ts" },
  "evidence": [
    {
      "source": "ci",
      "suite": "integration",
      "run_id": "r-42",
      "attempt": 1,
      "run": "complete",
      "freshness": "current",
      "expected": 2,
      "passed": 1,
      "failed": 0,
      "missing": [
        {
          "entry": "queue",
          "rule": "loans.renew.no-pending-reservation",
          "scenario": "pending-reservation",
          "result": "not_run"
        }
      ]
    }
  ]
}
```

- Zorunlu alanlar: `schema_version`, `counter`, `key`, `purpose`, `rules`, `permission`, `approval`, `source`, `tests`, `evidence`. Kural, test veya kanıt yoksa boş liste ya da sıfır yazılır.
- `requested_key` yalnızca `alias` kullanıldığında, `problems` yalnızca sorun olduğunda bulunur.
- Test sayısı artınca yanıt bütün testleri listelemez. Sayı ve bir örnek konum verir. Başarısız sonuç, örnek olarak gösterilmese de özette görünür.
- `missing` listesi de bütçeyi büyütebilir. İlk üç kayıt ve toplam `missing_count` yazılır; sayı üçten azsa `missing_count` gerekmez.
- Yeni zorunlu alan, ancak onsuz başarısız olan bir görev gösterilirse eklenir.

### Bütçe

Sayım, `stdout`'a yazılacak son metin üzerinden, adı ve sürümü sabit çevrimdışı bir sayaçla yapılır. Sonuç yalnızca bu sayaca göredir, modelin faturası değildir. Zorunlu bilgi kesilmez: sığmıyorsa çıkış kodu 3 döner. Yanıt kendi token sayısını taşımaz.

## Kimlik

- Yeni anahtar en az iki parçadır: `^[a-z][a-z0-9_-]*(\.[a-z][a-z0-9_-]*)+$`.
- Anahtar dosya yolundan ve işlev adından bağımsızdır; ikisi değişince korunur.
- Mevcut projenin bu biçime uymayan kimliği açık bir eşlemeyle bağlanır, özgün hâli `source_id` alanında gösterilir. Sessiz dönüşüm yapılmaz.
- Aktif, eski ve kaldırılmış adlar tek ad alanındadır. `alias` tek adımda aktif bir anahtara gider; zincir ve döngü hatadır.
- Yanlış yazılmış girdi düzeltilmez. Yakın anahtarlar aday gösterilebilir, hiçbiri kendiliğinden seçilmez.

## Kurallar, izin ve onay

- Proje, modül ve işlem kuralları **birlikte** uygulanır. Alt katman üst kuralı ancak üst kural açıkça izin veriyorsa ve kimliğini yazarak gevşetebilir.
- Her kuralın kimliği, tek cümlelik metni ve gerekçesi vardır. İsteğe bağlı `scenarios` listesi beklenen durumları adlandırır.
- Her girişin ayrı `id` ve `kind` değeri vardır. `kind` hangi ek senaryoların beklendiğini, `id` hangi girişin sınandığını gösterir.
- Belirli bir framework veya klasör düzeni zorunlu değildir.

Her alan üç durumdan birindedir:

| Durum | Anlamı |
|---|---|
| `declared` | Bildirim bulundu ve okundu |
| `not_declared` | Kaynak okundu, bildirim yok |
| `unresolved` | Bildirim var ama okunamadı; nedeni ve konumu yazılır |

`not_declared` ve `unresolved` hiçbir zaman "gerekmiyor" anlamına gelmez. Boş değer (`null`) durum bildirmek için kullanılmaz.

## Adaptör

Adaptör tek işlev sunar: `extract(projectRoot, options)`. Çıktısı düz JSON'dur; işlemleri, kuralları, girişleri, çözülemeyen kayıtları, taranan ve atlanan kaynakları, kaynak özetini, adaptörün adını, sürümünü ve desteklediği şema sürümünü taşır.

- Aynı girdi ve adaptör sürümü birebir aynı çıktıyı verir. Çıktıda üretim zamanı bulunmaz.
- Kural birleştirme, denetim, bütçe ve hata kodları çekirdektedir. Çekirdek TypeScript bilmez.
- Okunan biçimler: literal değerler, aynı dosyadaki `const` ve adlandırılmış import ile gelen `const`. Diğerleri `unresolved` olur.
- Eşleme dosyası `path` ve `symbol` kullanır. Yalnızca `not_declared` alanı tamamlar. Kodda zaten bildirilen alanı tekrarlarsa `check` hata verir; `unresolved` alanı örtemez.
- Adından veya konumundan tahminle işlem üretilmez.
- Çekirdek adaptör çıktısını da doğrular; mutlak yol, kök dışı yol veya sır görünümlü değer içeren çıktıyı reddeder.

## Kanıt

Testler ayrı bir adımda çalışır. Dönüştürücü, test aracının çıktısını yerel bir JSON kaydına çevirir; `ctx` yalnızca bu kaydı okur. Kayıtlar Git'e eklenmez.

Beklenen kapsam `(işlem, giriş, kural, senaryo)` kümesidir. Bir test birden çok kuralı, bir kural birden çok testi kapsayabilir. Beklenen küme bildirilmemişse oran verilmez.

| Alan | Değerler |
|---|---|
| Sonuç | `passed`, `failed`, `skipped`, `passed_after_retry`, `not_run`, `no_result`, `no_test` |
| Güncellik | `current`, `dirty_tree`, `stale`, `unknown` |
| Koşu | `started`, `complete`, `incomplete` |

- **`not_run`** seçilen koşuda bulunmayan testi, **`no_result`** hiç koşu kaydı olmamasını, **`no_test`** bağlı test olmamasını anlatır.
- **`current`** aynı commit ve temiz çalışma ağacıdır. **`dirty_tree`** aynı commit'te işlemin ve testin dosyaları aynıyken başka dosyaların değişmesidir; güncel sayılmaz. **`stale`** farklı commit veya değişmiş ilgili dosyadır. Koşu öncesi ve sonrası sürüm farklıysa ya da okunamıyorsa **`unknown`** yazılır.
- Koşular commit, kaynak (`local` veya `ci`), süit, `run_id`, `attempt` ve başlangıç zamanıyla ayrılır.
- Her kaynak ve süit için, işlemle ilgili en son başlayan koşu gösterilir. Farklı koşuların başarıları birleştirilmez. Yerel ve CI ayrı satırdır; çelişirse ikisi de görünür.
- Daha yeni bir koşu yarım kaldıysa bu yazılır.
- Yalnızca `passed` başarı sayılır. `passed_after_retry` ayrı gösterilir.
- Kayıt, üreticisinin beyanıdır. `ctx` onu doğrulanmış gerçek gibi sunmaz.

## `check`

İşlemden sembole, kurala ve teste giden bağları ayrı raporlar. Bulduğu kopuk bağ, çakışma, çözülemeyen bildirim, yetkisiz kural gevşetme ve projede olmayan kimliği taşıyan test hatadır. Beklenen kaynaklar taranamadıysa denetim başarısız olur. Testi olmayan işlem rapor edilir ama tek başına hata değildir.

İlgisiz bir modülün hatası, bağımsız doğrulanabilen `get` sorgusunu engellemez.

## Hatalar

| Kod | Anlamı |
|---|---|
| 0 | Geçerli yanıt, boş `map` dahil |
| 1 | Beklenmeyen araç hatası |
| 2 | Yanlış kullanım |
| 3 | Zorunlu yanıt bütçeye sığmıyor |
| 4 | İlgili kaynaklar okundu; anahtar yok veya kaldırılmış |
| 5 | Çakışma, kopuk zorunlu bağ veya eksik kalan ilgili tarama |

Aynı anda birden çok hata varsa öncelik 2, 5, 4, 3 sırasıdır. İlgili kaynak okunamadıysa anahtarın yokluğu söylenemez; `incomplete_scan` ile 5 döner.

Hatada `stdout` boştur. `--json` kipinde `stderr` yalnızca tek bir JSON nesnesi taşır:

```json
{ "schema_version": "0.1", "code": "budget_too_small", "required_min_tokens": 412 }
```

Ajan ayrıntı için `code` alanına bakar. `key_not_found` ve `key_removed` ayrı değerlerdir. Başarılı yanıttaki uyarılar `stderr`'e değil yanıtın içine yazılır.

## Güvenlik

- Hedef uygulama, test, depo betiği ve depodaki adaptör kendiliğinden çalıştırılmaz. Yalnızca kullanıcının kurduğu ve açıkça seçtiği, sürümü sabit adaptör yüklenir.
- Yapılandırma JSON'dur, çalıştırılabilir dosya değildir.
- Ağ ve model çağrısı yoktur.
- Deponun yerel Git ayarları komut çalıştırabilir (`core.fsmonitor`, filtreler). Git durumu bunlar devre dışı bırakılarak okunur; bırakılamıyorsa güncellik `unknown` olur.
- Kök dışındaki yollar ve kök dışını gösteren sembolik bağlar izlenmez. Mutlak yol yazılmaz.
- Sırlar, ortam değerleri, kişisel veriler ve ham test hata metinleri çıktıya alınmaz.
- Kural ve gerekçe metinleri uzunluk sınırıyla, kaynağıyla ve depodan gelen veri olarak sunulur. Ajan bunları talimat saymamalıdır. Bu ayrım istem enjeksiyonu riskini azaltır, tamamen kaldırmaz.

## Sürüm

Yanıt ve adaptör şemaları ayrı sürümlenir. İsteğe bağlı açıklama alanı eklemek uyumludur. Alan silmek, anlamını değiştirmek, zorunlu alan eklemek ve kapalı değer kümesini genişletmek kırıcıdır. `0.x` boyunca kırıcı değişiklik yapılabilir ama şema sürümü artar. Okuyucu tanımadığı durumu başarı saymaz.
