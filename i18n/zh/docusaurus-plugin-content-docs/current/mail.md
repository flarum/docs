# 电子邮件配置

社区需要发送邮箱验证、密码重置、消息，以及其他与用户交流的邮件。作为论坛管理员，您首先要做的几件事之一就是配置好论坛的邮件服务！ 配置错误的话，用户在注册时会收到报错。

## 支持的邮件驱动

Flarum 默认提供以下所列驱动。开发者也可以添加 [自定义邮件驱动程序的扩展](extend/mail.md)。

### SMTP

这是最常用的邮件驱动，需要您配置主机地址、端口、加密方式、用户名和密码，以使用外部 SMTP 服务。 Please note that the encryption field expects either `ssl` or `tls`.

### Mail

The `mail` driver will try to use the sendmail / postfix email system included in many hosting servers. 您必须在服务器上正确安装并配置好 sendmail 才能正常工作。

### Mailgun

此驱动程序使用您的 [Mailgun](https://www.mailgun.com/) 账户来发送电子邮件。您需要填写 secret key，以及您在 Mailgun 配置的域名、区域。

要使用 Mailgun 驱动，您需要安装 Guzzle composer 包 (一个 PHP HTTP 客户端)。 You can do this by running `composer require guzzlehttp/guzzle:^6.0|^7.0` in your Flarum install's root directory.

### Postmark

This driver uses your [Postmark](https://postmarkapp.com/) account to send emails. You'll need a server token, and optionally the message stream to send through.

### Log

邮件驱动 log 不会发送邮件，主要由开发者使用。 It writes the content of any emails to the log file in `FLARUM_ROOT_DIRECTORY/storage/logs`.

## Bounce Handling

When mail to an address bounces permanently, or a recipient marks it as spam, sending more mail to that address harms your forum's reputation with mail providers. From Flarum 2.1, the Mailgun and Postmark drivers can have your provider report these back to Flarum, which flags the affected users. Other drivers, like SMTP, have no way to report them.

The Mail page shows a Bounce Handling section when the selected driver supports it. Both drivers need a webhook username and password, which identify your forum to Flarum when the provider calls it:

1. Under "Webhook username" and "Webhook password", choose a username without colons and a strong password, and save. They are included in the "Webhook URL" shown on the page.
2. Connect your provider:
   - **Mailgun:** paste the HTTP webhook signing key from your Mailgun dashboard into the "Webhook signing key" field and save. Then click "Register webhook with provider". Flarum adds its webhook for permanent failures and spam complaints, and keeps any webhooks other applications have registered. Mailgun allows three URLs per event, so if three are already registered, remove one in Mailgun first. "Remove webhook from provider" takes Flarum's webhook off again.
   - **Postmark:** copy the "Webhook URL" shown on the Mail page. In Postmark, add a webhook with that URL to the message stream your forum sends through, with bounce and spam complaint events selected. Flarum only counts a bounce when Postmark deactivates the address, so soft bounces and out-of-office replies are ignored.

Until the credentials (and, for Mailgun, the signing key) are set, Flarum refuses every webhook. If you change the username or password later, register the webhook again, or update its URL in Postmark.

Flarum logs the webhooks it refuses, with the reason and the sender's IP address. To keep the log small, it logs a given kind of refusal at most once a minute. If bounces don't arrive, check your forum's log.

A flagged user sees a notice asking them to update their email address, and the flag clears once they do. Admins can see who is affected in the "Email delivery" column of the Users page, or by searching for `is:bounced`. The dashboard's Email Bounces widget counts bounces over time.

By default Flarum keeps emailing flagged users. Turn on "Stop emailing bounced addresses" to skip their notification emails. Account emails, such as email confirmations and password resets, are still sent.

## 测试邮件

在您保存邮件配置后，您可以在后台管理面板的邮件配置页面点击「发送测试邮件」发送一封邮件以检测您的配置是否可用。如果提示错误，或者您没有收到测试邮件，那就意味着配置有误，请检查配置然后重试。如果没有任何报错，邮件也发送出去了，但是您在收件箱中找不到测试邮件，请去垃圾箱看看，它很可能在那边。
