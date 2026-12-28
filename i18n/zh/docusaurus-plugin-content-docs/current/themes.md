# 样式主题

尽管我们一直在努力使 Flarum 变得尽可能美丽，但每个社区可能都希望进行一些调整/修改，以适合他们所需的风格。

## 后台管理面板

[管理面板](admin.md) 的「外观」页面是自定义论坛的绝佳起点。在这里，您可以：

- 选择主题颜色
- Choose the [color scheme](#color-schemes) and toggle a colored header
- 上传标志和站点图标（浏览器标签中显示的图标）。
- 在自定义页眉和页脚添加 HTML。
- 添加 [自定义LESS/CSS](#css-主题) 来改变元素的显示方式。

## Color Schemes

Flarum comes with light and dark color schemes, each with a high contrast version. **System preference** follows the light or dark setting of the visitor's device. Extensions can add more.

On the Appearance page, you decide:

- **The default**: select a preview to choose what everyone sees until they pick for themselves.
- **Which schemes to offer**: use the **Offer** switch under each preview. The default is always offered, and System preference needs both Light Mode and Dark Mode. Anyone using a scheme you turn off gets the default.
- **Allow users to choose their own color scheme**: turn this off to give everyone the default.
- **Show color scheme selector in the header**: guests can only switch from here. Members can also switch in their settings.

Some people need a high contrast scheme to read your forum, so consider leaving those available.

:::info

Before Flarum 2.1.1, choosing any default other than System preference also stopped users from choosing. Forums set up that way stay locked after updating, until you turn on **Allow users to choose their own color scheme**.

:::

## FontAwesome

Flarum uses FontAwesome 7 for icons throughout the interface. By default the Free icon set is bundled and served locally, but this can be switched to a CDN or a FontAwesome Kit (which unlocks Pro icons and custom icons) via the [advanced settings](admin.md) in the admin dashboard, or directly in [config.php](config.md).

See the [FontAwesome](fontawesome.md) page for full details on configuration options and available icon styles.

## CSS 主题

CSS 是一种样式表语言，它告诉浏览器如何显示网页的元素。它允许我们修改所有的东西，从颜色到字体到元素的大小，从定位到动画等等。添加自定义 CSS 是修改您的 Flarum 默认主题的好方法。

CSS 教程不在本文档的讨论范围之内，但是有大量的优质在线资源可供您学习 CSS 的基础知识。

:::tip

Flarum 其实使用了 LESS，它支持变量、条件和函数，可以让您更轻松地编写 CSS。

:::

## 扩展程序

Flarum 灵活的 [扩展系统](extensions.md) 允许您添加、删除或修改 Flarum 的任何部分。如果您想做实质性的主题修改，除了改变颜色/大小/样式之外，一个自定义的扩展绝对是您的最佳选择。要了解如何制作扩展，请查看我们的 [扩展文档](extend/README.md)！
