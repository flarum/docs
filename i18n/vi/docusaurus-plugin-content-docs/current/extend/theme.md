# Chủ đề

Flarum "themes" chỉ là phần mở rộng. Typically, you'll want to use the `Frontend` extender to register custom [Less](https://lesscss.org/#overview) and JS.
Tất nhiên, bạn cũng có thể sử dụng các bộ mở rộng khác: ví dụ: bạn có thể muốn hỗ trợ cài đặt để cho phép định cấu hình chủ đề của mình.

Bạn có thể chỉ ra rằng tiện ích của bạn là một chủ đề bằng cách đặt khóa "extra.flarum-extension.category" thành "theme". For example:

```json
{
    // other fields
    "extra": {
        "flarum-extension": {
            "category": "theme"
        }
    }
    // other fields
}
```

Tất cả điều này sẽ làm là hiển thị tiện ích mở rộng của bạn trong phần "theme" trong danh sách tiện ích mở rộng bảng điều khiển dành cho quản trị viên.

## Tùy biến giá trị Less

Bạn có thể xác định các biến Less mới trong các tệp Less của tiện ích mở rộng của mình. Hiện tại không có bộ mở rộng để sửa đổi các giá trị Ít biến hơn trong lớp PHP, nhưng điều này được lên kế hoạch cho các bản phát hành trong tương lai.

## Layout Widths and Breakpoints

Flarum's layout uses a fixed-width `.container` that steps through breakpoint bands. The bands are available as Less variables for use in `@media` queries:

| Variable        | Applies       |
| --------------- | ------------- |
| `@phone`        | below 768px   |
| `@tablet`       | 768–991px     |
| `@desktop`      | 992–1099px    |
| `@desktop-hd`   | 1100px and up |
| `@desktop-xl`   | 1600px and up |
| `@desktop-xxl`  | 2000px and up |
| `@desktop-xxxl` | 3000px and up |

(There are also `@tablet-up` and `@desktop-up` shorthands.)

The container's width in each desktop band is a CSS custom property, so a theme can retune any band from `:root` without re-declaring the media queries:

```less
:root {
  --container-hd: 1240px;   // 1100px and up
  --container-xl: 1440px;   // 1600px and up
  --container-xxl: 1800px;  // 2000px and up
}
```

Independently of the container, the discussion post stream is capped on wide screens so text lines stay a readable length. Themes can adjust or disable that cap:

```less
:root {
  --discussion-content-max-width: 900px; // or `none` to let prose fill the container
}
```

## Logos and Icons

From Flarum 2.1, a theme can set the forum's logos and icons with the `Theme` extender:

```php
use Flarum\Extend;

return [
    (new Extend\Theme())
        ->logo(__DIR__.'/resources/logo.svg')
        ->logoDarkMode(__DIR__.'/resources/logo-dark.svg')
        ->emailLogo(__DIR__.'/resources/logo-email.png')
        ->favicon(__DIR__.'/resources/favicon.png', svg: __DIR__.'/resources/favicon.svg')
        ->appIcon(__DIR__.'/resources/app-icon.png', background: '#0f172a'),
];
```

| Method                                                                           | Sets                                                                                                                                                                                                                                                                                                                                |
| -------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `logo(string\|callable $file)`                                                   | The forum logo. A PNG, JPEG, WebP, GIF or SVG file.                                                                                                                                                                                                                                                 |
| `logoDarkMode(string\|callable $file)`                                           | The logo shown in dark mode. The same formats as `logo()`.                                                                                                                                                                                                                                          |
| `emailLogo(string\|callable $file)`                                              | The logo at the top of emails. Not an SVG, which mail clients can't be relied on to show.                                                                                                                                                                                                           |
| `favicon(string\|callable $file, string\|callable\|null $svg = null)`            | The favicon, from a PNG, JPEG, WebP or GIF, ideally at least 48px square, and optionally an SVG version for browsers that support SVG favicons.                                                                                                                                                                     |
| `appIcon(string\|callable $file, string\|callable\|null $background = null)`     | The icon phones show when the forum is added to a home screen, from a square PNG, JPEG, WebP or GIF at least 512px. The background colour fills its transparent parts on iPhones and iPads and the space around it on Android, and defaults to the one set on the Appearance page.                  |
| `splashScreen(string\|callable $file, string\|callable\|null $landscape = null)` | The splash screen iPhones and iPads show while the forum [opens as an app](#opening-as-an-app), in place of the one drawn from the app icon, from a PNG, JPEG, WebP or GIF, and optionally a landscape one for screens held sideways. Android can only show the app icon, so it keeps showing that. |

A splash screen image is scaled to cover each screen and cropped from the middle, so keep what matters near the centre. Images at least 1320 by 2868 pixels, or 2868 by 1320 for landscape, stay sharp on every screen. It is only shown with an app icon, as the forum only opens as an app with one, and admins can still turn opening as an app off, unless the theme [decides that](#opening-as-an-app).

Each image goes through the same steps as an uploaded one. A raster logo is stored at the [logo size and quality](#logo-size-and-quality), and an SVG logo is used as it is. From Flarum 2.1.2, an SVG logo that has a `viewBox` but no size of its own (no `width` or `height`, or only percentages) is given one at that logo height, as browsers need it to show the logo in the header. The favicon becomes a `.ico` and a PNG, and the app icon becomes Apple's touch icon, the web app manifest's icons and a maskable icon. Without `emailLogo()`, emails use a copy of the logo, unless it is an SVG.

The images are drawn into the forum's assets once, and again only when a file's contents or one of its options change. The files an image no longer uses are kept for 30 days, for cached pages and emails that still show them. An image that can't be read is logged and left out. On the Appearance page, admins see the images the theme sets, marked as set by your extension, but can't change them.

A path that doesn't exist, or an SVG where one isn't allowed, throws an `InvalidArgumentException` when you call the method.

### Choosing Images on Each Request

Instead of a path, any of these arguments can be a callable that returns one. Flarum calls it on each request, with its parameters resolved from the container, so a theme can let admins choose between sets of images:

```php
use Flarum\Extend;
use Flarum\Settings\SettingsRepositoryInterface;

return [
    (new Extend\Theme())
        ->logo(fn (SettingsRepositoryInterface $settings) => __DIR__.'/resources/'.($settings->get('acme-theme.season') ?: 'standard').'/logo.svg')
        ->appIcon(
            fn (SettingsRepositoryInterface $settings) => __DIR__.'/resources/'.($settings->get('acme-theme.season') ?: 'standard').'/app-icon.png',
            background: fn (SettingsRepositoryInterface $settings) => $settings->get('acme-theme.season') === 'winter' ? '#0f172a' : '#ffffff',
        ),
];
```

While a callable returns `null`, the image is the admin's to set, as if the theme didn't set it. When it returns a different file, the image is drawn again, and switching back within 30 days uses the files drawn before.

A callable can be called more than once in a request, so it should be quick and give the same answer each time. It should also give every visitor the same answer: an image that changes from one visitor to the next is drawn again on every request. A path a callable returns that doesn't exist, or an SVG where one isn't allowed, is logged and left out rather than thrown.

### Reading Logos and Icons

`Flarum\Forum\Branding\Branding` gives the URL of each logo and icon, whether an admin uploaded it or a theme set it, as do the forum's `logoUrl`, `faviconUrl` and other attributes in the frontend.

Code written before Flarum 2.1 may read the paths of uploaded images from the `logo_path`, `logo_dark_mode_path`, `favicon_path` and `email_logo_path` settings. While a theme sets one of these images, its setting holds the drawn file, so that code gets the theme's image. An SVG logo is the exception: an upload is never an SVG, so `logo_path` keeps the uploaded logo. When the theme stops setting an image, the setting returns to the upload.

### Web App Manifest

Flarum serves a web app manifest at `/manifest`, which phones read for the name and icons of a home screen shortcut. Its `short_name` is the **Short Name** set on the Basics page, when there is one. While **Open as an app from the home screen** is on in the Appearance page, its `display` is `standalone`, so the forum opens as an app; otherwise it is `browser`. Its `start_url` is the forum's address, or the page an admin chose as the **App Start Page**. With a start page, the manifest also has an `id`, the forum's address, so that browsers still see existing installs as the same app.

An extension can change it with `manifest()`. The callback receives the manifest as an array and returns it changed:

```php
(new Extend\Theme())
    ->manifest(fn (array $manifest) => ['orientation' => 'portrait'] + $manifest),
```

Pages link the manifest once there is an app icon, or an extension has changed it.

### Opening as an App

From Flarum 2.1, the forum opens as an app from the home screen while the admin's **Open as an app from the home screen** setting is on and there is an app icon. It is on for new forums and off for forums upgraded from 2.0. Opened as an app, the forum shows a splash screen while it loads, set with `splashScreen()` or drawn from the app icon, and gets pull-to-refresh.

While it is on, forums served over HTTPS (or from `localhost`) register a [service worker](frontend.md#service-worker) that shows an offline page when the forum can't be reached.

From Flarum 2.1.3, a theme can make the choice itself with `openAsApp()`. Set an app icon too, as the forum only opens as an app with one:

```php
(new Extend\Theme())
    ->appIcon(__DIR__.'/resources/app-icon.png')
    ->openAsApp(),
```

Pass `false` to open the forum in the browser. As with [the logo in the phone header](#turning-it-on-or-off), admins see the choice on the Appearance page but can't change it, the last extension to make one wins, and the argument can be a callable that returns `null` to make none. Keep a callable cheap, as it can run several times in a request, and have it choose the same for every visitor.

`flarum/core` 2.1 conflicts with `fof/pwa` before 2.1, which registers the same `/sw` and `/offline` routes.

## Logo in the Phone Header

On a phone, the header shows the page's navigation, and the logo is in the menu. From Flarum 2.1.2, admins can turn on **Show the logo in the header on phones** on the Appearance page. The logo is then in the header, and the navigation (`.App-titleControl`) in a row below it, which hides while the reader scrolls down and comes back when they scroll up. It is off by default.

:::caution

This is a trial for now. The row's markup, class names and CSS variables may still change.

:::

### Turning It On or Off

A theme can make the choice itself with the `Theme` extender:

```php
use Flarum\Extend;

return [
    (new Extend\Theme())
        ->phoneHeaderLogo(true),
];
```

Pass `false` to keep the logo in the menu. Admins see the choice on the Appearance page, marked as set by your extension, but can't change it. If several extensions make one, the last to load wins.

The argument can also be a callable, or the name of an invokable class. Flarum calls it on each request, with its parameters resolved from the container. Return `null` to make no choice, which leaves it to the other extensions and then to the admin:

```php
use Flarum\Extend;
use Flarum\Settings\SettingsRepositoryInterface;

return [
    (new Extend\Theme())
        ->phoneHeaderLogo(fn (SettingsRepositoryInterface $settings) => $settings->get('acme-theme.layout') === 'classic' ? false : null),
];
```

In the frontend, `app.forum.attribute('phoneHeaderLogo')` says whether the logo is in the phone header.

### Styling the Phone Header

The logo in the phone header is in `.App-phoneLogo`, outside `#home-link`, so styles for `#home-link` don't reach it. Its images have the `Header-logo` class, like those in the header: use that to style both.

Anything that stays below the header on phones has to leave room for the row:

```less
@media @phone {
  .AcmeToolbar {
    position: sticky;
    top: calc(~"var(--header-height-phone) + var(--title-row-offset, 0px)");
  }

  .titleRowHidden .AcmeToolbar {
    top: var(--header-height-phone);
  }
}
```

`--title-row-offset` is the row's height on pages that have one, and isn't set anywhere else, so keep the `0px` fallback. It stays the same while the row is hidden, when `.App` has the `titleRowHidden` class. To change the row's height, 40px by default, set `--title-row-height-phone` on `:root`.

### Changing the Logo

What is inside the links to the home page, in the header and the phone header, is the `Logo` component. Its `view()` shows the logo with `image()`, or the forum's title with `title()` when there is no logo. The `phone` attribute is `true` for the one in the phone header, so you can change both, or only one:

```jsx
import app from 'flarum/forum/app';
import { override } from 'flarum/common/extend';
import Logo from 'flarum/forum/components/Logo';

app.initializers.add('acme-theme', () => {
  override(Logo.prototype, 'view', function (original) {
    if (!this.attrs.phone) return original();

    return (
      <img
        className="Header-logo"
        src={app.forum.attribute('assetsBaseUrl') + '/extensions/acme-theme/mark.svg'}
        alt={app.forum.attribute('title')}
        width={30}
        height={30}
      />
    );
  });
});
```

This shows a smaller mark on phones, from the extension's `assets` folder, and leaves the logo in the header as it is.

The server renders the logo first, and that stays in place unless an initializer changes the component. To have your change there from the start, [override](views.md#overriding-views) the `flarum.forum::frontend.logo` view too.

## Logo Size and Quality

From Flarum 2.1, an uploaded logo, and the dark mode logo, are stored 90px tall as WebP at quality 90. The header shows the logo at most 30px tall, so it stays sharp on screens with up to three times the pixel density. A theme that shows the logo larger can store it taller, or at another quality, with the `Theme` extender:

```php
use Flarum\Extend;

return [
    (new Extend\Theme())
        ->logoSize(height: 126, quality: 95),
];
```

Store the logo at its displayed height times the pixel density it should stay sharp at: a logo shown 42px tall needs 126px for 3x screens. Both arguments are optional, and the one you leave out keeps its default. The quality runs from 1 to 100. An animated logo is stored as GIF, which has no quality setting.

The values apply when a logo is uploaded, or set with `logo()`. A logo that is already stored keeps its size and quality until an admin uploads it again.

## Chuyển đổi giữa các chủ đề

Flarum hiện không có một hệ thống toàn diện hỗ trợ chuyển đổi giữa các chủ đề. Điều này được lên kế hoạch cho các bản phát hành trong tương lai.
