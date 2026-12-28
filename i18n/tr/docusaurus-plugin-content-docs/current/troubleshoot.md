# Sorun Giderme

Flarum yüklenmiyor veya beklenildiği gibi çalışmıyorsa, yapmanız gereken ilk şey, ortamınızın [sistem gereksinimlerini](install.md#server-requirements) karşılayıp karşılamadığını _yeniden kontrol etmektir._ If you're missing something that Flarum needs to run, you'll need to remedy that first.

Ayrıca, [Destek forumunu](https://discuss.flarum.org/t/support) ve [sorun izleyiciyi](https://github.com/flarum/core/issues) aramak için birkaç dakikanızı ayırmalısınız. Birisi sorunu zaten bildirmiş olabilir ve bir düzeltme mevcut veya yolda. İyice araştırdıysanız ve sorunla ilgili herhangi bir bilgi bulamıyorsanız, sorun gidermeye başlamanın zamanı geldi.

## Step 0: Activate debug mode

:::danger Canlı Ortamda Atla

These debugging tools are very useful, but can expose information that shouldn't be public.
These are fine if you're on a staging or development environment, but if you don't know what you're doing, skip this step when on a production environment.

:::

Devam etmeden önce, Flarum'un hata ayıklama araçlarını etkinleştirmelisiniz. Basitçe bir metin düzenleyiciyle **config.php** açın, `debug` değerini `true` olarak değiştirin ve dosyayı kaydedin. Bu, Flarum'un ayrıntılı hata mesajları göstermesine neden olarak size neyin yanlış gittiğine dair bir fikir verecektir.

Boş sayfalar görüyorsanız ve yukarıdaki değişiklik işe yaramadıysa, **php.ini** yapılandırma dosyanızda `display_errors` ayarını `On` olarak değiştirmeyi deneyin.

## 1. Adım: Yaygın düzeltmeler

A lot of issues can be fixed with the following:

- Tarayıcınızın önbelleğini temizleyin
- Arka uç önbelleğini [`php flarum cache:clear`](console.md) ile temizleyin.
- Veritabanınızın [`php flarum migrate`](console.md) ile güncellendiğinden emin olun.
- Yönetici panonuzdaki [e-posta yapılandırmasının](mail.md) doğru olduğundan emin olun: geçersiz e-posta yapılandırması kayıt olurken, parolayı sıfırlarken, e-postaları değiştirirken ve bildirim gönderirken hatalara neden olur.
- `config.php` dosyanızın doğru olup olmadığını kontrol edin. Örneğin, doğru `url` nin kullanıldığından emin olun.
- One potential culprit could be a custom header, custom footer, or custom LESS. If your issue is in the frontend, try temporarily removing those via the Appearance page of the admin dashboard.

Ayrıca önemli hiçbir şeyin yerinde olmadığından emin olmak için [`php flarum info`](console.md) çıktısına da göz atmak isteyeceksiniz.

## 2. Adım: Sorunu yeniden oluşturun

Sorunun yeniden oluşmasını sağlamaya çalışın. Gerçekleştiğinde ne yaptığınıza dikkat edin. Her seferinde mi yoksa sadece ara sıra mı oluyor? Sorunu etkileyebileceğini düşündüğünüz bir ayarı veya bir şeyleri yaptığınız sırayı değiştirmeyi deneyin. Bazı koşullarda olurken diğerleri olmuyor mu?

Yakın zamanda bir uzantı eklediyseniz veya güncellediyseniz, sorunun çözülüp çözülmediğini görmek için geçici olarak devre dışı bırakmalısınız. Tüm uzantılarınızın, çalıştırdığınız Flarum sürümüyle kullanılmak üzere tasarlandığından emin olun. Eski uzantılar, çeşitli sorunlara neden olabilir.

Yol boyunca bir yerlerde sorununuza neyin sebep olduğu hakkında bir fikir edinebilir ve bunu düzeltmenin bir yolunu bulabilirsiniz. Ancak bu olmasa bile, hata raporunuzu doldurduktan sonra, neler olup bittiğini anlamamıza yardımcı olacak birkaç değerli ipucuyla karşılaşacaksınız.

## 3. Adım: Bilgi toplayın

Sorunu çözmek için yardıma ihtiyacınız olacak gibi görünüyorsa, veri toplama konusunda ciddi olmanın zamanı geldi. Aşağıdaki yerlerde hata mesajlarını veya sorunla ilgili diğer bilgileri arayın:

- Asıl sayfada görüntülenir
- Tarayıcı konsolunda görüntülenir (Chrome: Diğer araçlar -> Geliştirici Araçları -> Konsol)
- Sunucunun hata günlüğüne kaydedilir (örneğin `/var/log/nginx/error.log`)
- Recorded in PHP-FPM's error log (e.g. `/var/log/php8.x-fpm.log`)
- Flarum tarafından kaydedildi (`storage/logs`)

Herhangi bir mesajı bir metin dosyasına kopyalayın ve hatanın _ne zaman_ oluştuğu, o sırada _ne yaptığınız_ vb. Hakkında birkaç not alın. Sorunun meydana geldiği ve oluşmadığı koşullar hakkında derlemiş olabileceğiniz tüm bilgileri eklediğinizden emin olun. Sunucu ortamınız hakkında olabildiğince fazla bilgi ekleyin: İşletim sistemi sürümü, web sunucusu sürümü, PHP sürümü ve işleyici, vb.

## 4. Adım: Bir rapor hazırlayın

Sorunla ilgili tüm bilgileri topladıktan sonra bir hata raporu vermeye hazırsınız. Lütfen [Hataları Bildirme](bugs.md) ile ilgili talimatları uygulayın.

Raporunuzu doldurduktan sonra sorunla ilgili yeni bir şey keşfederseniz, lütfen bu bilgiyi orijinal yayınınızın altına ekleyin. Sorunu kendi başınıza çözmüş olsanız bile rapor vermek iyi bir fikirdir, çünkü diğer kullanıcılar da çözümünüzden faydalanabilir. Sorun için geçici bir çözüm bulduysanız, bundan da bahsettiğinizden emin olun.

## Responses held back

From Flarum 2.1, some responses reach the browser as they're written, so that it can show progress along the way, such as each step of clearing the cache. Once per browser session, the admin dashboard checks whether they do, and shows a **Responses held back** warning when the server holds them back and sends them only once they're complete. Things still work, but their progress only shows at the end. Select **Check Again** after changing your setup.

Turn off buffering for the forum wherever it's on:

- PHP's `output_buffering`. Flarum closes empty output buffers for these responses itself, but can't undo one that already holds output.
- Apache's `mod_proxy_fcgi`, in front of PHP-FPM: set `flushpackets=on`.
- nginx's `fastcgi_buffering` or `proxy_buffering`. Flarum sends `X-Accel-Buffering: no` with these responses, which asks nginx not to buffer them.
- A proxy or CDN in front of the site. Flarum sends `Cache-Control: no-cache, no-transform` with these responses, but a proxy may still buffer them.

You don't need to turn compression off. Flarum turns PHP's `zlib.output_compression` off for these responses only, and Apache's `mod_deflate` passes them on as they're written once `flushpackets=on` is set.

On shared hosting, these settings may be ones only your host can change, so ask their support. If they can't, you can [hide the warning](config.md#streaming-warning) from Flarum 2.1.1.
