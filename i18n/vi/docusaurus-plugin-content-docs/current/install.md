# Cài đặt

:::tip Kiểm tra nhanh driver?

Feel free to give Flarum a spin on one of our [demonstration forums](https://discuss.flarum.org/d/21101). Or set up your own forum in seconds at [Free Flarum](https://www.freeflarum.com), a free community service not affiliated with the Flarum team.

:::

## Yêu cầu máy chủ

Trước khi bạn cài đặt Flarum, điều quan trọng là phải kiểm tra xem máy chủ của bạn có đáp ứng các yêu cầu hay không. Để chạy Flarum, bạn sẽ cần:

- **Apache** (đã bật mod_rewrite) hoặc **Nginx**
- **PHP 8.3+** with the following extensions: curl, dom, fileinfo, gd, iconv, json, mbstring, openssl, session, sodium (from Flarum 2.1), tokenizer, zip
  - **We recommend the imagick extension too**, for processing uploaded images. Flarum works with gd alone, but with some [limits](config.md#image-processing): it can't read animated WebP images, for example. Flarum only uses imagick once you [turn it on in `config.php`](config.md#image-processing), and still needs gd to install.
- **One of the following databases**, with the PHP extension for it:

  - MySQL 5.7+ / 8.0.30+ (pdo\_mysql)
  - MariaDB 10.3+ (pdo\_mysql)
  - SQLite 3.35.0+ (pdo\_sqlite)
  - PostgreSQL 10.0+ (pdo\_pgsql)

  Before Flarum 2.0.2, the installer also asks for pdo\_mysql whichever database you use.

  On PostgreSQL, create the database with a UTF-8 locale (an `LC_CTYPE` such as `en_US.UTF-8` or `C.UTF-8`). With the `C` or `POSIX` locale, search ignores upper and lower case for ASCII letters only, so `über` doesn't find `Über`.
- **SSH (command-line) access** to run potentially necessary software maintenance commands, and Composer if you intend on using the command-line to install and manage Flarum extensions.

:::tip Recommended database versions

The versions above are the minimums Flarum supports, but older releases such as **MySQL 5.7** and **MariaDB 10.x** are approaching (or past) their upstream end-of-life and are **not recommended** for new installs. For the best performance and longest support window, we recommend running a current LTS-grade release:

- **MySQL 8.4 LTS**
- **MariaDB 11.8 LTS**
- **PostgreSQL 15, 16, 17, or 18**

These are the versions Flarum is actively developed and tested against. Note that Flarum treats **MySQL and MariaDB as distinct database drivers** — make sure your `config.php` `driver` matches the server you're actually connecting to.

:::

## Cài đặt

### Installing by unpacking an archive

If you don't have SSH access to your server, or you prefer not to use the command line, you can install Flarum by unpacking an archive. Below is a list of the available archives, make sure you choose the one that matches your PHP version and public path or lack thereof preference.

Archives are only available for the latest Flarum 2.x release. Older archives are removed, because their dependencies go out of date.

| Flarum Version                        | PHP Version         | Public Path | Type                   | Archive                                                                                                                                                                                                                                         |
| ------------------------------------- | ------------------- | ----------- | ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2.1.1 | 8.6 | No          | TAR.GZ | [flarum-v2.1.1-no-public-dir-php8.6.tar.gz](https://github.com/flarum/installation-packages/releases/download/v2.1.1/flarum-v2.1.1-no-public-dir-php8.6.tar.gz) |
| 2.1.1 | 8.6 | No          | ZIP                    | [flarum-v2.1.1-no-public-dir-php8.6.zip](https://github.com/flarum/installation-packages/releases/download/v2.1.1/flarum-v2.1.1-no-public-dir-php8.6.zip)                       |
| 2.1.1 | 8.6 | Yes         | TAR.GZ | [flarum-v2.1.1-php8.6.tar.gz](https://github.com/flarum/installation-packages/releases/download/v2.1.1/flarum-v2.1.1-php8.6.tar.gz)                             |
| 2.1.1 | 8.6 | Yes         | ZIP                    | [flarum-v2.1.1-php8.6.zip](https://github.com/flarum/installation-packages/releases/download/v2.1.1/flarum-v2.1.1-php8.6.zip)                                                   |
| 2.1.1 | 8.5 | No          | TAR.GZ | [flarum-v2.1.1-no-public-dir-php8.5.tar.gz](https://github.com/flarum/installation-packages/releases/download/v2.1.1/flarum-v2.1.1-no-public-dir-php8.5.tar.gz) |
| 2.1.1 | 8.5 | No          | ZIP                    | [flarum-v2.1.1-no-public-dir-php8.5.zip](https://github.com/flarum/installation-packages/releases/download/v2.1.1/flarum-v2.1.1-no-public-dir-php8.5.zip)                       |
| 2.1.1 | 8.5 | Yes         | TAR.GZ | [flarum-v2.1.1-php8.5.tar.gz](https://github.com/flarum/installation-packages/releases/download/v2.1.1/flarum-v2.1.1-php8.5.tar.gz)                             |
| 2.1.1 | 8.5 | Yes         | ZIP                    | [flarum-v2.1.1-php8.5.zip](https://github.com/flarum/installation-packages/releases/download/v2.1.1/flarum-v2.1.1-php8.5.zip)                                                   |
| 2.1.1 | 8.4 | No          | TAR.GZ | [flarum-v2.1.1-no-public-dir-php8.4.tar.gz](https://github.com/flarum/installation-packages/releases/download/v2.1.1/flarum-v2.1.1-no-public-dir-php8.4.tar.gz) |
| 2.1.1 | 8.4 | No          | ZIP                    | [flarum-v2.1.1-no-public-dir-php8.4.zip](https://github.com/flarum/installation-packages/releases/download/v2.1.1/flarum-v2.1.1-no-public-dir-php8.4.zip)                       |
| 2.1.1 | 8.4 | Yes         | TAR.GZ | [flarum-v2.1.1-php8.4.tar.gz](https://github.com/flarum/installation-packages/releases/download/v2.1.1/flarum-v2.1.1-php8.4.tar.gz)                             |
| 2.1.1 | 8.4 | Yes         | ZIP                    | [flarum-v2.1.1-php8.4.zip](https://github.com/flarum/installation-packages/releases/download/v2.1.1/flarum-v2.1.1-php8.4.zip)                                                   |
| 2.1.1 | 8.3 | No          | TAR.GZ | [flarum-v2.1.1-no-public-dir-php8.3.tar.gz](https://github.com/flarum/installation-packages/releases/download/v2.1.1/flarum-v2.1.1-no-public-dir-php8.3.tar.gz) |
| 2.1.1 | 8.3 | No          | ZIP                    | [flarum-v2.1.1-no-public-dir-php8.3.zip](https://github.com/flarum/installation-packages/releases/download/v2.1.1/flarum-v2.1.1-no-public-dir-php8.3.zip)                       |
| 2.1.1 | 8.3 | Yes         | TAR.GZ | [flarum-v2.1.1-php8.3.tar.gz](https://github.com/flarum/installation-packages/releases/download/v2.1.1/flarum-v2.1.1-php8.3.tar.gz)                             |
| 2.1.1 | 8.3 | Yes         | ZIP                    | [flarum-v2.1.1-php8.3.zip](https://github.com/flarum/installation-packages/releases/download/v2.1.1/flarum-v2.1.1-php8.3.zip)                                                   |

### Installing using the Command Line Interface

Flarum uses [Composer](https://getcomposer.org) to manage its dependencies and extensions. If you're not familiar with it, read [our guide](composer.md) for information on what it is and how to set it up. Sau đó, chạy lệnh này ở một vị trí trống mà bạn muốn cài đặt Flarum:

```bash
composer create-project flarum/flarum:^2.0.0 .
```

Trong khi lệnh này đang chạy, bạn có thể định cấu hình máy chủ web của mình. You will need to make sure your webroot is set to `/path/to/your/forum/public`, and set up [URL Rewriting](#url-rewriting) as per the instructions below.

Khi mọi thứ đã sẵn sàng, hãy điều hướng đến diễn đàn của bạn trong trình duyệt web và làm theo hướng dẫn để hoàn tất cài đặt.

If you wish to install and update extensions from the admin dashboard, you need to also install the [Extension Manager](extensions.md) extension.

```bash
composer require flarum/extension-manager:"*"
```

:::warning

The extension manager allows an admin user to install any composer package. Only install the extension manager if you trust all of your forum admins with such permissions.

:::

## URL Rewriting

### Apache

Flarum includes a `.htaccess` file in the `public` directory – make sure it has been uploaded correctly. **Flarum will not function properly if `mod_rewrite` is not enabled or `.htaccess` is not allowed.** Be sure to check with your hosting provider (or your VPS) that these features are enabled. If you're managing your own server, you may need to add the following to your site configuration to enable `.htaccess` files:

```
<Directory "/path/to/flarum/public">
    AllowOverride All
</Directory>
```

Điều này đảm bảo rằng các ghi đè htaccess được cho phép để Flarum có thể viết lại URL đúng cách.

Methods for enabling `mod_rewrite` vary depending on your OS. You can enable it by running `sudo a2enmod rewrite` on Ubuntu. `mod_rewrite` is enabled by default on CentOS. Đừng quên khởi động lại Apache sau khi thực hiện các sửa đổi!

### Nginx

Flarum includes a `.nginx.conf` file – make sure it has been uploaded correctly. Sau đó, giả sử bạn có một trang web PHP được thiết lập trong Nginx, hãy thêm phần sau vào khối cấu hình máy chủ của bạn:

```nginx
include /path/to/flarum/.nginx.conf;
```

### Caddy

Caddy yêu cầu một cấu hình rất đơn giản để Flarum hoạt động bình thường. Note that you should replace the URL with your own and the path with the path to your own `public` folder. If you are using a different version of PHP, you wil also need to change the `fastcgi` path to point to your correct PHP install socket or URL.

```
www.example.com {
    root * /var/www/flarum/public
    php_fastcgi unix//var/run/php/php7.4-fpm.sock
    header /assets/* {
        +Cache-Control "public, must-revalidate, proxy-revalidate"
        +Cache-Control "max-age=25000"
        Pragma "public"
    }
    file_server
}
```

## Quyền sở hữu thư mục

Trong khi cài đặt, Flarum có thể yêu cầu bạn làm cho một số thư mục có thể ghi được.
Các hệ điều hành hiện nay thường có nhiều tài khoản, có nghĩa là tài khoản bạn đăng nhập không giống với tài khoản mà Flarum đang chạy.
Tài khoản mà Flarum đang chạy PHẢI có quyền đọc + ghi đối với:

- Thư mục cài đặt gốc, vì vậy Flarum có thể chỉnh sửa `config.php`.
- Thư mục `storage`, vì vậy Flarum có thể chỉnh sửa nhật ký và lưu trữ dữ liệu đã lưu trong bộ nhớ cache.
- Thư mục `asset` để các biểu trưng và hình đại diện có thể được tải lên hệ thống tệp.

Các tiện ích mở rộng có thể yêu cầu các thư mục khác, vì vậy bạn có thể muốn cấp đệ quy quyền ghi vào toàn bộ thư mục cài đặt gốc Flarum.

Có một số lệnh bạn sẽ cần chạy để thiết lập quyền đối với tệp. Xin lưu ý rằng nếu cài đặt của bạn không hiển thị cảnh báo sau khi thực hiện chỉ một số trong số này, bạn không cần phải chạy phần còn lại.

Đầu tiên, bạn cần cho phép quyền ghi vào thư mục. Trên Linux:

```bash
chmod 775 -R /path/to/directory
```

Nếu vẫn chưa được, bạn có thể cần kiểm tra xem các tệp của mình có thuộc sở hữu của đúng nhóm và người dùng hay không. By default, in most Linux distributions `www-data` is the group and user that both PHP and the web server operate under. Bạn sẽ cần phải xem xét các chi tiết cụ thể của bản phân phối và thiết lập máy chủ web của mình để đảm bảo. Bạn có thể thay đổi quyền sở hữu thư mục trong hầu hết các hệ điều hành Linux bằng cách chạy:

```bash
chown -R www-data: www-data /path/to/directory
```

Với `www-data` được thay đổi thành thứ khác nếu một người dùng/nhóm khác được sử dụng cho máy chủ web của bạn.

Ngoài ra, bạn sẽ cần đảm bảo rằng người dùng CLI của mình (người dùng mà bạn đăng nhập vào thiết bị đầu cuối) có quyền sở hữu, để bạn có thể cài đặt các tiện ích mở rộng và quản lý cài đặt Flarum thông qua CLI. To do this, add your current user (`whoami`) to the web server group (usually `www-data`) via `usermod -a -G www-data YOUR_USERNAME`. Bạn có thể sẽ phải đăng xuất và đăng nhập lại để thay đổi này có hiệu lực.

Finally, if that doesn't work, you might need to configure [SELinux](https://www.redhat.com/en/topics/linux/what-is-selinux) to allow the web server to write to the directory. Để làm như vậy, hãy chạy:

```bash
chcon -R -t httpd_sys_rw_content_t /path/to/directory
```

To find out more about these commands as well as file permissions and ownership on Linux, read [this tutorial](https://www.thegeekdiary.com/understanding-basic-file-permissions-and-ownership-in-linux/). If you are setting up Flarum on Windows, you may find the answers to [this Super User question](https://superuser.com/questions/106181/equivalent-of-chmod-to-change-file-permissions-in-windows) useful.

:::caution Môi trường có thể khác nhau

Môi trường của bạn có thể khác với tài liệu được cung cấp, vui lòng tham khảo cấu hình máy chủ web của bạn hoặc nhà cung cấp dịch vụ lưu trữ web để biết người dùng và nhóm thích hợp mà PHP và máy chủ web hoạt động.

:::

:::danger Không bao giờ sử dụng quyền 777

Bạn không bao giờ được đặt bất kỳ thư mục hoặc tệp nào ở cấp độ quyền `777`, vì cấp độ quyền này cho phép bất kỳ ai cũng có thể truy cập nội dung của thư mục và tệp bất kể người dùng hoặc nhóm.

:::

## Tuỳ chỉnh đường dẫn

By default Flarum's directory structure includes a `public` directory which contains only publicly-accessible files. Đây là phương pháp tốt nhất về bảo mật, đảm bảo rằng tất cả các tệp mã nguồn nhạy cảm hoàn toàn không thể truy cập được từ web gốc.

Tuy nhiên, nếu bạn muốn lưu trữ Flarum trong một thư mục con (như `yourite.com/forum`) hoặc nếu máy chủ của bạn không cấp cho bạn quyền kiểm soát webroot của mình (bạn đang mắc kẹt với một cái gì đó như `public_html` hoặc `htdocs`), bạn có thể thiết lập Flarum mà không cần thư mục `public`.

If you intend to install Flarum using one of the archives, you can simply use the `no-public-dir` (Public Path = No) [archives](#installing-by-unpacking-an-archive) and skip the rest of this section. If you're installing via Composer, you'll need to follow the instructions below.

Simply move all the files inside the `public` directory (including `.htaccess`) into the directory you want to serve Flarum from. Then edit `.htaccess` and uncomment lines 9-15 in order to protect sensitive resources. For Nginx, uncomment lines 8-11 of `.nginx.conf`.

Bạn cũng sẽ cần chỉnh sửa tệp `index.php` và thay đổi dòng sau:

```php
$site = require './site.php';
```

Chỉnh sửa `site.php` và cập nhật các đường dẫn trong các dòng sau để phản ánh cấu trúc thư mục mới của bạn:

```php
'base' => __DIR__,
'public' => __DIR__,
'storage' => __DIR__.'/storage',
```

Cuối cùng, kiểm tra `config.php` và đảm bảo giá trị `url` là chính xác.

## Nhập dữ liệu

Nếu bạn có một cộng đồng hiện có và không muốn bắt đầu lại từ đầu, bạn có thể nhập dữ liệu hiện có của mình vào Flarum. Trong khi chưa có nhà nhập khẩu chính thức, cộng đồng đã có một số trình chuyển dữ liệu không chính thức:

- [FluxBB](https://discuss.flarum.org/d/3867-fluxbb-to-flarum-migration-tool)
- [MyBB](https://discuss.flarum.org/d/5506-mybb-migrate-script)
- [phpBB](https://discuss.flarum.org/d/1117-phpbb-migrate-script-updated-for-beta-5)
- [SMF2](https://github.com/ItalianSpaceAstronauticsAssociation/smf2_to_flarum)

Chúng có thể được sử dụng cho các phần mềm diễn đàn khác bằng cách chuyển sang phpBB trước, sau đó đến Flarum. Xin lưu ý rằng chúng tôi không thể đảm bảo rằng những điều này sẽ hoạt động cũng như không thể cung cấp hỗ trợ cho chúng.
