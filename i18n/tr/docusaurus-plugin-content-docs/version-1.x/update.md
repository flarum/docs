# Güncelleme

## From the Admin Dashboard

:::info

Eğer Extension Manager eklentisi yüklüyse, güncellemeyi doğrudan onun arayüzünden çalıştırabilir ve bu sayfayı tamamen atlayabilirsiniz.

:::

---

Flarum'u güncellemek için [Composer](https://getcomposer.org) kullanmanız gerekir. Eğer aşina değilseniz (Flarum'u kurmak için buna ihtiyacınız vardır), ne olduğu ve nasıl kurulacağı hakkında bilgi için [kılavuzumuzu](composer.md) okuyun.

Ana sürümler arasında güncelleme yapıyorsanız (ör. `<=0.1.0` - 1.x.x, 1.x.x - 2.x.x, ...), genel yükseltme adımlarını çalıştırmadan önce uygun "ana sürüm güncelleme kılavuzunu" okuduğunuzdan emin olun.

## Genel Adımlar

**1. Adım:** Tüm uzantılarınızın, yüklemeye çalıştığınız Flarum sürümüyle uyumlu sürümleri olduğundan emin olun. Bu yalnızca ana sürümler için gereklidir (örneğin, uzantılarınızın önerilen sürümü izlediğini varsayarsak, v1.0.0'dan v1.1.0'a yükseltme yapıyorsanız muhtemelen bunu kontrol etmeniz gerekmez). Bunu, uzantının [Tartışma konusuna](https://discuss.flarum.org/t/extensions) bakarak, [Packagist](http://packagist.org/)'te arayarak veya [Extiverse](https://extiverse.com) gibi veritabanlarını kontrol ederek bilgi alabilirsiniz. Güncellemeden önce uyumsuz uzantıları kaldırmanız (yalnızca devre dışı bırakmanız değil) gerekir. Lütfen uzantı geliştiricilerine karşı sabırlı olun!

**2. Adım:** `composer.json` dosyanıza bir göz atın. Uzantıların veya kitaplıkların belirli sürümlerini gerektirecek bir nedeniniz yoksa, `flarum/core` dışındaki her şeyin sürüm dizesini `*` olarak ayarlamalısınız ((`flarum/tags dahil) `, `flarum/bahsetmeler` ve diğer paket uzantılar). `flarum/core` öğesinin `*` olarak AYARLANMADIĞINDAN emin olun. Belirli bir Flarum sürümünü hedefliyorsanız, `flarum/core` öğesini buna ayarlayın (ör. `"flarum/core": "v0.1.0-beta.16`). Yalnızca en son sürümü istiyorsanız, `"flarum/core": "^1.0"` kullanın.

**3. Adım:** Yerel kurulumunuz [yerel genişleticiler](extenders.md) kullanıyorsa, bunların Flarum'daki değişikliklerle güncel olduğundan emin olun.

**4. Adım:** Güncellemeden önce yönetici kontrol panelinde üçüncü taraf uzantıları devre dışı bırakmanızı öneririz. Bu kesinlikle gerekli değildir, ancak sorunlarla karşılaşırsanız hata ayıklamayı kolaylaştıracaktır.

**Adım 5:** PHP sürümünüzün yükseltmeye çalıştığınız Flarum sürümü tarafından desteklendiğinden ve Composer 2'yi (`composer --version)` kullandığınızdan emin olun.

**6. Adım:** Son olarak, güncellemek için şunu çalıştırın:

```
composer update --prefer-dist --no-plugins --no-dev -a --with-all-dependencies
php flarum migrate
php flarum cache:clear
```

**Adım 7:** Varsa, PHP işleminizi ve opcache'nizi yeniden başlatın.

## Ana Sürüm Güncelleme Kılavuzları

### Beta'dan (`<=0.1.0`) Kararlı v1'e (^1.0.0) güncelleme

1. Yukarıdaki 1-5 adımlarını uygulayın.
2. `Composer.json`'da tüm paketlenmiş uzantıların (`flarum/tags`, `flarum/bahsetme`, `flarum/likes` vb.) sürüm dizelerini değiştirin. `^0.1.0` ile `*` arasında değişti.
3. `composer.json` içindeki `flarum/core` sürüm dizesini `^0.1.0`'den `^1.0`'e değiştirin.
4. `composer.json` dosyanızdan `"minimum-stability": "beta",` satırını kaldırın
5. Yukarıdaki 6. ve 7. adımları uygulayın.

## Sorun Giderme

Flarum'u güncellerken hatalarla karşılaşabileceğiniz 2 ana yer vardır: Güncelleme komutunu çalıştırırken veya güncellemeden sonra foruma erişirken.

### Güncelleme Sırasında Oluşan Hatalar

Burada, Flarum'u güncellemeye çalışırken sık karşılaşılan birkaç sorun türünü inceleyeceğiz.

---

#### Blocked by security advisories

If the output contains:

```
but these were not loaded, because they are affected by security advisories
```

Composer 2.9 and later refuse to install packages that have a published security advisory. Flarum 1.x is built on libraries whose old release lines will not get fixed releases: `league/flysystem` 1.x, `nesbot/carbon` 2.x and `egulias/email-validator` 2.x on every PHP version, plus `laminas/laminas-diactoros` on PHP 7 and `league/commonmark` on PHP 7.3. Flarum 1.8.24 and later do not use the affected code in a way that can be exploited, so ignoring the advisories in the block below is safe when you update to that version or later.

Add this `audit` block inside the `config` section of your `composer.json`, then run the update command again:

```json
"config": {
    "audit": {
        "ignore": {
            "PKSA-w9tt-7782-78jx": "GHSA-cxf4-7mrp-vvpr: league/flysystem 1.x has no fixed release. Flarum 1 only passes paths it generates or that admins set.",
            "PKSA-f7y1-63y2-26n7": "GHSA-2v85-79j8-g549: nesbot/carbon 2.x has no fixed release. Flarum 1 never passes user input as an isoFormat() or translatedFormat() format.",
            "PKSA-4m8w-st5d-6d84": "GHSA-5m4p-gmwq-gpww: nesbot/carbon 2.x has no fixed release. Flarum 1 does not call CarbonInterval::fromString().",
            "PKSA-b3p7-s4gx-q5h5": "GHSA-5cvh-686p-h46c: nesbot/carbon 2.x has no fixed release. Flarum 1 does not parse localized dates or durations.",
            "PKSA-nd2j-dhbc-377c": "GHSA-3hfg-7jjg-93f8: nesbot/carbon 2.x has no fixed release. Flarum 1 does not call CarbonInterval::createFromFormat().",
            "PKSA-drj8-zmg7-q2hs": "GHSA-9h5m-6mj8-8r36: egulias/email-validator 2.x has no fixed release. Flarum 1 checks addresses with PHP's own filter, which refuses these.",
            "PKSA-q5t3-8g8c-p7t9": "GHSA-gqww-hx7q-rvqm: egulias/email-validator 2.x has no fixed release. Flarum 1 checks addresses with PHP's own filter, which refuses these.",
            "PKSA-vkg8-98zx-4wms": "GHSA-8fc8-4g95-gg3h: egulias/email-validator 2.x has no fixed release. Flarum 1.8.24 and later check addresses with PHP's own filter first.",
            "PKSA-yg4s-vh6g-jnyh": "GHSA-xv3h-4844-9h36: PHP 7 only: no fixed laminas/laminas-diactoros release supports PHP 7. Flarum 1 only sets fixed header names.",
            "PKSA-m2dq-1fhr-29b1": "GHSA-97jj-33gv-5xf9: PHP 7.3 only: no fixed league/commonmark release supports PHP 7.3. Flarum 1 does not call league/commonmark.",
            "PKSA-9q1p-3s19-bp1q": "GHSA-j8pm-gj4c-rq4x: PHP 7.3 only: no fixed league/commonmark release supports PHP 7.3. Flarum 1 does not call league/commonmark.",
            "PKSA-t21r-vtr5-3mdz": "GHSA-2q4p-g7hv-5rgv: PHP 7.3 only: no fixed league/commonmark release supports PHP 7.3. Flarum 1 does not call league/commonmark.",
            "PKSA-fndg-qryc-dyc9": "GHSA-c2pc-g5qf-rfrf: PHP 7.3 only: no fixed league/commonmark release supports PHP 7.3. Flarum 1 does not call league/commonmark."
        }
    },
    "preferred-install": "dist",
    "sort-packages": true
}
```

Keep any settings you already have in `config`, such as `allow-plugins`; only add the `audit` block. If you already added an older version of this block, replace it with this one.

`config` sits at the top level of `composer.json`, next to `require`, not inside it. Entries in a section are separated by commas, with no comma after the last one, so the comma after the `audit` block's closing brace is needed only when other settings follow it, as `preferred-install` does above. Run `composer validate` after editing: it reports a misplaced comma before you run the update.

Don't set `block-insecure` to `false` instead. That stops Composer blocking every package with an advisory, not only the ones listed here, and it does not fix version conflicts either.

If your `composer.json` already has a `policy` → `advisories` section, Composer ignores the `audit` block entirely: put the same entries under `policy` → `advisories` → `ignore-id` instead.

Apart from the Flarum advisory below, only ignore the advisories listed here. Any other advisory Composer reports should be fixed by updating the package, or the extension that requires it.

##### The advisory for Flarum itself

Composer also blocks every 1.x version of `flarum/core`, because of [GHSA-3xhh-7mrv-c865](https://github.com/flarum/framework/security/advisories/GHSA-3xhh-7mrv-c865): a crafted image, such as an avatar, can make the server use a lot of memory. It is not in the block above because it does affect Flarum 1.x, and it will not be fixed there. The fix is to [upgrade to Flarum 2](/update).

If you can't upgrade yet, running the latest 1.x version is still safer than staying on an older one. To accept the risk and install it, add this line at the top of the same `ignore` list yourself:

```json
"PKSA-1jkk-vp1c-nj8k": "GHSA-3xhh-7mrv-c865: affects Flarum 1. Accepted until we upgrade to Flarum 2.",
```

New installs of Flarum 1.x need the same entry: run `composer create-project` with `--no-install`, add the entry to the new `composer.json`, then run `composer install`.

:::danger

**If you are on PHP 7.3, 7.4, 8.0 or 8.1, move to PHP 8.3 or later.** These versions are end of life and get no security fixes, from PHP or from the libraries above. Ignoring these advisories keeps updates working while you move; it is not a reason to stay. See [Server Requirements](install.md#server-requirements).

:::

---

Çıktı kısaysa ve şunları içeriyorsa:

```
Nothing to modify in lock file
```

Veya `flarum/core`'u güncellenmiş bir paket olarak listelemiyor ve en son flarum sürümünü kullanmıyorsunuz:

- Yukarıdaki 2. adımı tekrar gözden geçirin, tüm üçüncü taraf uzantılarının sürüm dizelerinde bir yıldız işaretine sahip olduğundan emin olun.
- `flarum/core` sürüm gereksiniminin belirli bir alt sürüme kilitlenmediğinden emin olun (örneğin `v0.1.0-beta.16` kilitlidir, `^1.0.0` ise kilitli değildir). If you're trying to update across major versions of Flarum, follow the related major version update guide above.

---

Diğer hatalar için `composer why-not flarum/core YÜKSELTMEK_İSTEDİĞİN_VERSİYON` komutunu çalıştırmayı deneyin

If the output looks something like this:

```
flarum/flarum                     -               requires          flarum/core (v0.1.0-beta.15)
fof/moderator-notes               0.4.4           requires          flarum/core (>=0.1.0-beta.15 <0.1.0-beta.16)
jordanjay29/flarum-ext-summaries  0.3.2           requires          flarum/core (>=0.1.0-beta.14 <0.1.0-beta.16)
flarum/core                       v0.1.0-beta.16  requires          dflydev/fig-cookies (^3.0.0)
flarum/flarum                     -               does not require  dflydev/fig-cookies (but v2.0.3 is installed)
flarum/core                       v0.1.0-beta.16  requires          franzl/whoops-middleware (^2.0.0)
flarum/flarum                     -               does not require  franzl/whoops-middleware (but 0.4.1 is installed)
flarum/core                       v0.1.0-beta.16  requires          illuminate/bus (^8.0)
flarum/flarum                     -               does not require  illuminate/bus (but v6.20.19 is installed)
flarum/core                       v0.1.0-beta.16  requires          illuminate/cache (^8.0)
flarum/flarum                     -               does not require  illuminate/cache (but v6.20.19 is installed)
flarum/core                       v0.1.0-beta.16  requires          illuminate/config (^8.0)
flarum/flarum                     -               does not require  illuminate/config (but v6.20.19 is installed)
flarum/core                       v0.1.0-beta.16  requires          illuminate/container (^8.0)
flarum/flarum                     -               does not require  illuminate/container (but v6.20.19 is installed)
flarum/core                       v0.1.0-beta.16  requires          illuminate/contracts (^8.0)
flarum/flarum                     -               does not require  illuminate/contracts (but v6.20.19 is installed)
flarum/core                       v0.1.0-beta.16  requires          illuminate/database (^8.0)
flarum/flarum                     -               does not require  illuminate/database (but v6.20.19 is installed)
flarum/core                       v0.1.0-beta.16  requires          illuminate/events (^8.0)
flarum/flarum                     -               does not require  illuminate/events (but v6.20.19 is installed)
... (bu biraz böyle devam edecek)
```

It is very likely that some of your extensions have not yet been updated.

- Revisit step 1 again, make sure all your extensions have versions compatible with the core version you want to upgrade to. Remove any that don't.
- Güncelleme adımında belirtilen tüm bayraklarla birlikte `composer update` komutunu çalıştırdığınızdan emin olun.

Bunların hiçbiri sorununuzu çözmezse, [Destek forumumuzdan](https://discuss.flarum.org/t/support) bizimle iletişime geçmekten çekinmeyin. `php flarum info` ve `composer why-not flarum/core YÜKSELTMEK_İSTEDİĞİN_VERSİYON` komutlarının çıktısını eklemeyi unutmayın.

### Errors After Updating

Güncellemeden sonra forumunuza erişemiyorsanız, [sorun giderme talimatlarımızı](troubleshoot.md) izleyin.
