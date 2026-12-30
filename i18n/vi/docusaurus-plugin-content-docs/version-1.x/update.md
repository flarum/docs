# Cập nhật

## From the Admin Dashboard

:::info

If you have the extension manager extension installed you can simply run the update from its interface and skip this page entirely.

:::

---

To update Flarum, you'll need to use [Composer](https://getcomposer.org). If you're not familiar with it (although you should be, because you need it to install Flarum), read [our guide](composer.md) for information on what it is and how to set it up.

Nếu cập nhật trên các phiên bản chính (ví dụ: `<= 0.1.0` đến 1.x.x, 1.x.x thành 2.x.x, ...), hãy nhớ đọc "hướng dẫn cập nhật phiên bản chính" thích hợp trước khi chạy các bước nâng cấp chung.

## Các bước chung

**Step 1:** Make sure all your extensions have versions compatible with the Flarum version you're trying to install. Điều này chỉ cần thiết trên các phiên bản chính (ví dụ: bạn có thể không cần kiểm tra điều này nếu nâng cấp từ v1.0.0 lên v1.1.0, giả sử các tiện ích mở rộng của bạn tuân theo cách lập phiên bản được đề xuất). You can check this by looking at the extension's [Discuss thread](https://discuss.flarum.org/t/extensions), searching for it on [Packagist](http://packagist.org/), or checking databases like [Extiverse](https://extiverse.com). Bạn sẽ cần phải xóa (không chỉ tắt) bất kỳ tiện ích mở rộng nào không tương thích trước khi cập nhật. Hãy kiên nhẫn với các nhà phát triển tiện ích mở rộng!

**Step 2:** Take a look at your `composer.json` file. Unless you have a reason to require specific versions of extensions or libraries, you should set the version string of everything except `flarum/core` to `*` (including `flarum/tags`, `flarum/mentions`, and other bundled extensions). Make sure `flarum/core` is NOT set to `*`. If you're targeting a specific version of Flarum, set `flarum/core` to that (e.g. `"flarum/core": "v0.1.0-beta.16`). If you just want the most recent version, use `"flarum/core": "^1.0"`.

**Bước 3:** Nếu cài đặt cục bộ của bạn sử dụng [bộ mở rộng cục bộ](extenders.md), đảm bảo rằng chúng được cập nhật với những thay đổi trong Flarum.

**Step 4:** We recommend disabling third-party extensions in the admin dashboard before updating. Bước này không bắt buộc, nhưng sẽ giúp gỡ lỗi dễ dàng hơn nếu bạn gặp sự cố.

**Bước 5:** Đảm bảo rằng phiên bản PHP của bạn được hỗ trợ bởi phiên bản Flarum mà bạn đang chuẩn bị nâgn cấp, và kiểm tra nó bằng cách sử dụng Composer 2 (`composer --version)`.

**Bước 6:** Cuối cùng, chạy lệnh sau để cập nhật:

```
composer update --prefer-dist --no-plugins --no-dev -a --with-all-dependencies
php flarum migrate
php flarum cache:clear
```

**Bước 7:** Nếu có thể, hãy khởi động lại máy chủ PHP và opcache của bạn.

## Hướng dẫn cập nhật phiên bản chính

### Cập nhật từ Beta (`<=0.1.0`) lên Ổn định v1 (^1.0.0)

1. Thực hiện các bước 1-5 ở trên.
2. Thay đổi chuỗi phiên bản của tất cả các tiện ích mở rộng đi kèm (`flarum/tags`, `flarum/mentions`, `flarum/likes`, vv) trong `composer.json` từ `^0.1.0` thành `*`.
3. Đổi phiên bản của `flarum/core` trong `composer.json` từ `^0.1.0` thành `^1.0`.
4. Xoá dòng `"minimum-stability": "beta",` từ tệp `composer.json`
5. Thực hiện bước 6 và 7 ở trên.

## Các vấn đề gặp phải

Có 2 nơi chính mà bạn có thể gặp lỗi khi cập nhật Flarum: khi đang chạy chính lệnh cập nhật hoặc khi truy cập diễn đàn sau khi cập nhật.

### Gặp lỗi khi cập nhật

Sau đây, chúng ta sẽ xem xét một số loại sự cố thường gặp khi cố gắng cập nhật Flarum.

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

Nếu đầu ra ngắn và chứa:

```
Nothing to modify in lock file
```

Hoặc không liệt kê `flarum/core` như một gói cập nhật và bạn không sử dụng phiên bản flarum mới nhất:

- Xem lại bước 2 ở trên, đảm bảo rằng tất cả các tiện ích mở rộng của bên thứ ba đều có dấu hoa thị cho chuỗi phiên bản của chúng.
- Make sure your `flarum/core` version requirement isn't locked to a specific minor version (e.g. `v0.1.0-beta.16` is locked, `^1.0.0` isn't). Nếu bạn đang cố gắng cập nhật các phiên bản chính của Flarum, hãy làm theo hướng dẫn cập nhật phiên bản chính có liên quan ở trên.

---

Cho các lỗi khác, thử chạy `composer why-not flarum/core PHIÊN_BẢN_BẠN_MUỐN_NÂNG_CẤP_LÊN`

Nếu đầu ra giống kiểu như này:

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
... (this'll go on for a bit)
```

Rất có thể một số tiện ích mở rộng của bạn chưa được cập nhật lên phiên bản mới nhất.

- Xem lại bước 1, đảm bảo rằng phiên bản của các tiện ích mở rộng của bạn tương thích với phiên bản core mà bạn đang cần cập nhật. Hãy xoá bất kỳ tiện ích nào không tương thích.
- Đảm bảo rằng bạn đang chạy `composer update` với tất cả các flag được chỉ định trong bước cập nhật.

If none of this fixes your issue, feel free to reach out on our [Support forum](https://discuss.flarum.org/t/support). Make sure to include the output of `php flarum info` and `composer why-not flarum/core VERSION_YOU_WANT_TO_UPGRADE_TO`.

### Gặp lỗi sau khi cập nhật

Nếu bạn không thể truy cập diễn đàn của bạn sau khi cập nhật, làm theo [hướng dẫn khắc phục sự cố](troubleshoot.md).
