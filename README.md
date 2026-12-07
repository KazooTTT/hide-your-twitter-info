# hide-your-twitter-info

Hide your Twitter information. Prevent others from seeing your ID, nickname, and profile picture in public places.

在公共场合不太想别人知道自己的 Twitter 账号，于是写了一个油猴脚本，把首页里自己的 ID、昵称、头像屏蔽掉。

## 安装

[Greasy Fork](https://greasyfork.org/scripts/461892-hide-your-twitter-info)

装好 Tampermonkey / Violentmonkey 后打开上面的链接点安装即可，脚本会匹配 `twitter.com` 与 `x.com`。

## 生效范围

只处理首页（`/home`）时间线里的自己的信息：

- 自己的 ID（`@handle`）
- 昵称
- 头像

每项都能单独开关，Tampermonkey 菜单里点一下就切换，设置存在 `GM_setValue` 里，刷新后保留。

## before

![before](https://user-images.githubusercontent.com/31075337/225345383-97edb35d-c6a3-44a5-82f5-efb42781c2e2.png)

## after

![after](https://user-images.githubusercontent.com/31075337/225345337-ad07e2b8-819d-49fb-8012-e7aa2127751a.png)

## 原理

往 `<head>` 里注入一小段 CSS，按选择器把对应元素 `display: none`。没有网络请求，也没有额外权限。

## License

[MIT](./LICENSE)
