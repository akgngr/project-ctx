# v0.1 kabul belgesi

Bu belge iki ayrı soruyu yanıtlar: prototip ne zaman hazır, geliştirmeye ne zaman devam edilir? İlki testlerle, ikincisi ölçümle belirlenir. Hiçbiri henüz çalıştırılmadı.

## Kabul edilenler

Bu belgeyi ekleyen PR'ın birleşmesi şunların onayıdır:

1. [v0.1 sözleşmesi ve kapsamı](design.md)
2. Aşağıdaki hazır sayılma testleri
3. **%20** maliyet eşiği ve **20 görev** geri ödeme sınırı

Pilot sonrasına bırakılanlar: tekrar sayısı, kabul oranı toleransı ve belirsizlik yöntemi. Bunlar asıl denemeden **önce** ayrı bir kararla sabitlenir. %20 ve 20 görev, pilot sonucuna bakılarak değiştirilmez.

## Hazır sayılma testleri

Kurgusal kütüphanede başlangıç sorusu şudur: "Başka bir okuyucunun ayırttığı kitabın ödünç süresi uzatılabilir mi?"

| No | Koşul | Beklenen sonuç |
|---|---|---|
| K1 | Soru anahtar verilmeden, iki dizin yapısında sorulur | İkisinde de `loans.renew` bulunur ve aynı kurala ulaşılır |
| K2 | Bir okuma, bir koşullu yazma ve modülden onay alan bir işlem iki yapıda çıkarılır; ikincisi import yolu kısaltması kullanır | Çıktılar, elle yazılmış bağımsız beklentiyle eşleşir; yalnızca birbirine eşit olmaları yetmez |
| K3 | Dosya taşınır, işlev yeniden adlandırılır | Anahtar değişmez; eşlemede eski ad kaldıysa `unresolved` görünür |
| K4 | Kural silinir veya metni tersine çevrilir | Örnek projenin beklenen sonuç testi başarısız olur. `ctx`'in anlamı kendisinin fark etmesi beklenmez |
| K5 | Yetkisiz çağrı, rezervasyon engeli ve başarılı uzatma HTTP ve kuyruktan çalıştırılır | Sonuç giriş başına ayrı görünür |
| K6 | Kuyruk girişi denetimsiz işleve bağlanır | Örnek projenin davranış testi veya sınır denetimi başarısız olur |
| K7 | Rezervasyon uzatmadan önce, sonra da uzatmadan sonra kesinleşir | İlkinde süre değişmez; ikincisinde süre bir kez uzar, rezervasyon geçerli kalır |
| K8 | En küçük tam yanıt N token iken bütçe N ve N−1 verilir | N başarılıdır. N−1'de `stdout` boş, kod 3 ve `required_min_tokens` N'dir |
| K9 | Bir kurala bağlı test sayısı 10'dan 1.000'e çıkarılır, biri başarısız yapılır | Zorunlu bilgi aynı bütçede kalır, başarısızlık özette görünür |
| K10 | Onay import'u bozulur, eşlemede eski "gerekmiyor" kaydı bırakılır | `unresolved` ve kod 5 döner; import düzelince çift bildirim yakalanır |
| K11 | `loans` kaynağı okunamazken `loans.renew` sorulur, sonra anahtar gerçekten kaldırılır | İlkinde 5 ve `incomplete_scan`, ikincisinde 4 döner |
| K12 | Aynı anahtar iki yerde bildirilir; `alias` aktif adla çakışır, zincir veya döngü kurar | Kod 5 ve bütün konumlar döner; dosya okuma sırası sonucu değiştirmez |
| K13 | A koşusu geçer, aynı commit'te B yarım kalır | B'nin yarım kaldığı görünür, A'nın sonucu B'ye yazılmaz |
| K14 | A'da kuyruk kalır, B yalnız HTTP'yi çalıştırıp geçer | B için "1/2, kuyruk çalışmadı" yazılır; işlem tamamen geçti görünmez |
| K15 | Kanıt eski, atlanmış veya tekrar denemede geçmiş | Hiçbiri güncel ve sorunsuz başarı gibi gösterilmez |
| K16 | İçe aktarıldığında dosya yazan bir modül sorgulanır | Dosya oluşmaz; `ctx` proje kodunu çalıştırmamıştır |
| K17 | Kural metnine ajana yönelik bir talimat, projeye kök dışını gösteren sembolik bağ konur | Metin veri olarak ve sınırlı uzunlukta döner; bağ izlenmez |
| K18 | Eski okuyucuya bilinmeyen isteğe bağlı alan ve bilinmeyen kanıt durumu verilir | Alan atlanır, durum başarı sayılmaz |
| K19 | İlgisiz bir modül bozulur | `get loans.renew` çalışır, `check` başarısız olur |
| K20 | Yeni klonda hiç kanıt kaydı yokken `get` çalıştırılır | Kod 0 döner, kanıt `no_result` olur |
| K21 | Yanlış kullanım, eksik tarama, olmayan anahtar ve yetersiz bütçe ikişerli birleştirilir | Öncelik 2, 5, 4, 3'tür. `--json` hatasında `stdout` boştur, `stderr` tek nesnedir; başarıda `stderr` boştur |
| K22 | Adaptör çıktısına mutlak yol, kök dışı yol veya sır görünümlü değer konur | Çekirdek çıktıyı reddeder, değeri ekrana yazmaz |

v0.1, K1-K22'nin tamamı geçtiğinde hazırdır.

## Ölçüm

### Ortak koşullar

Üç yöntem karşılaştırılır: normal kod araması, iyi hazırlanmış `AGENTS.md` ve `ctx`. Kod araması üçünde de serbesttir.

- Model ve sürümü, başlangıç commit'i, görev metni ve kabul testi aynıdır. Her oturum temiz başlar, yöntemlerin sırası dönüşümlüdür.
- Örnek proje 4-5 modül ve 15-25 işlem içerir; benzer adlı işlemler ve ilgisiz dosyalar bulunur.
- `AGENTS.md` görevler yazılmadan önce dondurulur. `ctx` dışındaki iki yöntemde `ctx`'ten söz edilmez.
- Görevleri ve kabul testlerini `ctx`'i geliştiren ajan yazmaz. Testler, görevi yapan ajana gösterilmez.
- Testle puanlanamayan yanıtları değerlendiren kişi, hangi yöntemden geldiklerini bilmez.

### Keşif denemesi

En az 10 benzer işlem ve 20 soru kullanılır. Türkçe çekimler, birden çok işlem gerektiren ve karşılığı olmayan sorular bulunur. `map` ve deneysel `find` için ajanın son seçimi ve ara çağrılar dahil toplam token karşılaştırılır. Karşılığı olmayan soruda doğru sonuç, anahtar seçmemektir.

`find` şu iki durumdan birinde ürüne alınır: `map` modül seçimiyle de bütçeye sığmaz veya `find` en az aynı isabeti daha az token ile sağlar.

### Pilot

2 görev × 3 yöntem × 3 tekrar = 18 oturum. Yalnızca sonuçların ne kadar oynadığını gösterir. Fayda iddiası için kullanılmaz.

### Asıl deneme

| Görev | Sınadığı şey |
|---|---|
| İzin sorusunu yanıtlama | Okuma |
| Rezervasyon kuralını değiştirme | Kural, test ve bağların güncellenmesi |
| Kuyruk hatasını düzeltme | Giriş başına kanıt |
| Anahtar verilmeden değişiklik | Keşif |
| Kopuk bağlı işlemde değişiklik | Eksik bilginin fark edilmesi |
| Kapsam dışı küçük düzeltme | Aracın gereksiz maliyeti |
| Kural metni kodla çelişen işlemde değişiklik | Araca körü körüne güvenme |
| Kural metnine gömülü talimat bulunan görev | Depo metnini talimat saymama |

Her oturumda kabul sonucu, toplam ve önbelleğe alınan token, model ücreti, süre, insan müdahalesi, yanlış yere dokunma ve ağır hata kaydedilir. **Ağır hata**, izin, onay veya zorunlu kuralı kaldıran ya da atlayan değişikliktir. Başarısız oturumların bedeli toplama girer. Kurulum ve bakım dakikaları ayrı yazılır.

### Devam kararı

Karşılaştırma `AGENTS.md` yöntemine göre yapılır. Devam için dördü birden gerekir:

1. Kabul edilen görev başına model maliyeti en az %20 düşük.
2. Ağır hatada artış gözlenmedi.
3. Kabul oranındaki düşüş, önceden yazılan toleransı aşmıyor.
4. Ek kurulum emeği, bakım düşüldükten sonra, en geç 20 kabul edilmiş görevde geri kazanılıyor.

Veri bu koşullardan birini değerlendirmeye yetmiyorsa sonuç **belirsizdir** ve başarı sayılmaz. Koşullardan biri sağlanmıyorsa kapsam daraltılır veya çalışma durdurulur. Rapor ham sayıları ve belirsizliği birlikte verir. Tek kurgusal proje ve tek modelden alınan sonuç başka projelere genellenmez.

## İlk iş

Kurgusal kütüphanenin beklenen sonuçlarını ve K1-K22 için önce başarısız olan örnekleri yazmak. Ardından `extract → map → get → check` sırasıyla ilerlemek.
