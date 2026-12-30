# 更新

## 从管理员控制面板

:::info

如果您安装了扩展管理器扩展，您可以简单地从其界面运行更新并完全跳过此页面。

:::

---

若要更新 Flarum，您需要使用 [Composer](https://getcomposer.org)。您需要使用 [Composer](https://getcomposer.org) 来更新 Flarum。 如果你不熟悉它（尽管你应该是熟悉的，因为你需要它来安装Flarum），阅读 [我们的指南](composer.md) 了解它是什么以及如何设置它。

如果跨主要版本进行更新(如 `<=0.1.0` to 1.x.x, 1.x.x 到 2.x.x.x, ... )，请确保在运行一般升级步骤之前阅读相应的“主要版本更新指南”。

## 一般步骤

**步骤1:** 确保您所有的扩展版本都与您要安装的 Flarum 版本兼容。这只在主要版本之间需要（例如，如果从v1.0.0升级到v1.1.0，你可能不需要检查这个，假设你使用的扩展遵循建议的版本划分）。您可以通过查看扩展的 [讨论线程](https://discuss.flarum.org/t/extensions) 来检查它。 在 [Packagist](http://packagist.org/上搜索，或检查数据库，例如 [Extiverse](https://extiverse.com)。请耐心等待扩展开发者更新！请耐心等待扩展开发者更新！

**步骤2:** 查看您的 `composer.json` 文件。**第2步：** 查看您的 `composer.json` 文件。 除非您有理由要求特定版本的扩展或库； 您应该将除 `flarum/core` 以外的所有版本字符串设置为 `*` (包括 `flarum/tags`, `flarum/mention`和其他捆绑的扩展)。 但请确认 `flarum/core` 未设置为 `*`。 如果你针对的是特定版本的Flarum, 请设置 `flarum/core` 为指定版本(例如， `"flarum/core": "v0.1.0-bet.16`)。 如果你只想要最新的版本，请使用 `"flarum/core": "^1.0"`。请确认 `flarum/core` 没有设置为 `*'。如果你针对的是一个特定版本的Flarum, 设置`flarum/core\`为如此 (例如"flarum/core": "v0.1.0-bet.16")。如果你只是想要最新版本，请使用 "flarum/core": "^1.0"。

**第 3步：** 如果您使用 [本地扩展](extenders.md)，请确保它们更新到最新的 Flarum 中的变更。

**第 4 步：** 我们建议在更新之前在管理面板禁用第三方扩展。 这不是严格需要的，但如果您遇到问题，将更容易调试问题。这不是严格需要的，但如果您遇到问题，将更容易调试问题。

**第 5步：** 请确保您的 PHP 版本被您正在尝试升级到 Flarum 的版本所支持。 并且你正在使用Composer 2(`composer --version)`

**步骤6：** 最后更新，运行：

```
composer update --prefer-dist --no-plugins --no-dev -a --with-all-dependencies
php flarum migrate
php flarum cache:clear
```

**步骤7：** 如果可以，请重启您的 PHP 进程和opcache。

## 主要版本更新指南

### 从 Beta (`<= 0.1.0`) 更新到 Stable v1 (^1.0.0)

1. 执行上文步骤1-5。
2. 在composer.json中，把所有捆绑扩展的版本 (例如：flarum/tags, flarum/mentions, flarum/likes等) 从 `^0.1.0` 改成 `*`。
3. 将`composer.json`中的`flarum/core`的版本字符串从`^0.1.0`改为\`^1.0'。
4. 从 `composer.json` 中删除 `“minimum-stability”：“beta”，`行
5. 执行上文步骤6-7。

## 故障排除

Flarum 正处于测试阶段，有关如何更新的说明将在每次 <a href="https://discuss.flarum.org/t/blog?sort=newest">版本发布公告</a>中公示。

### 更新时出错

这里我们将会处理尝试更新 Flarum 时出现的几种常见问题。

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

如果输出较短且包含：

```
在锁定文件中没有可以修改的
```

或者没有将`flarum/core`列为更新的软件包，并且您没有使用最新的flarum版本：

- 请重新访问上面步骤2，确保所有第三方扩展都有一个星号的版本字符串。
- 请确保您的 `flarum/core` 版本没有被锁定到特定的次要版本 (例如，`v0.1.0-bet.16` 被锁定，`^1.0.0` 没有被锁定)。如果您试图在Flarum的主要版本中更新，请参阅上面相关的主要版本更新指南。

---

对于其他错误，请尝试运行 `composer why-not flarum/core VERSION_YOU_WANT_TO_UPGRADE_TO`

如果输出看起来像这样：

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

很可能您的一些扩展尚未更新。

- Revisit step 1 again, make sure all your extensions have versions compatible with the core version you want to upgrade to. Remove any that don't. 删除任何不存在的内容。
- Make sure you're running `composer update` with all the flags specified in the update step.

如果这些未能解决您的问题，请随时访问我们的 [论坛](https://discuss.flarum.org/t/support)。 Make sure to include the output of `php flarum info` and `composer why-not flarum/core VERSION_YOU_WANT_TO_UPGRADE_TO`.

### 更新时出错

如果您在更新后无法访问您的论坛，请遵循我们的 [故障排除说明](troubleshoot.md)。
