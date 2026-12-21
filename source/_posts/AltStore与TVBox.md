---
title: AltStore与TVBox
date: 2026-12-21 11:06:47
tags:
  - TVBox
categories:
  - 知识
---
![](https://zccguagua.oss-cn-hangzhou.aliyuncs.com/images/games/ylgy01.png "羊了个羊")

## iOS版本TVBox
家里的电视可以用TVBox来看电影电视，Android手机也可以安装TVBox来使用，那么iOS手机是不是也能安装类似的App来使用呢？

可以，但比Android麻烦得多。

### 为什么iOS更复杂
iOS是一个闭源系统，限制很多：

- 只能从App Store安装应用，没有Android那样"允许未知来源"的开关；
- 所有App必须经过Apple签名（代码签名+描述文件），没有签名的`.ipa`装不上；
- App Store审核不允许这类影视聚合App上架，所以只能侧载（sideload）；

在GitHub上是有类似的开源项目的，我搜到了两个空壳：

- [ReelFlow](https://github.com/Ryderwe/ReelFlow-Flutter-Releases)
- [TVS](https://github.com/yuluoos/TVBox-tvs)

### 空壳是什么
"空壳"是指App本身**不内置任何影视资源或订阅源**，只提供一个播放器和脚本运行环境。安装后里面是空的，需要自己导入订阅源才能看电影，和Android上的TVBox一样（TVBox本身其实也是空壳）。

开发者这样做，一是不能也不该分发影视资源（版权和法律风险），二是App Store的审核也不允许。

### 自签名
它们都提供了一个没有签名的iOS安装包`.ipa`文件，需要自己签名安装到手机上。

用**免费Apple ID**自签名的限制：

- 签名后的App**7天**过期，过期后打不开，需要重新签名续签；
- 同一时间最多只能安装**3个**自签App（**包含AltStore自己**，所以实际只能再装2个）；
- 每7天最多注册10个App ID；
- Apple ID需要开启双重认证，签名时可能需要输入App专用密码。

想省事可以购买Apple Developer Program开发者账号：**99美元/年**（国区¥688/年）。付费账号签出来的App有效期**1年**，没有3个App的安装限制，可安装设备也更多（每年每类设备100台）。不过一年到期后仍需续签一次。

## AltStore
[AltStore](https://github.com/altstoreio/AltStore)

这时候找到了一个可以自动签名续签的工具。

它是一个面向未越狱iOS设备的第三方应用商店/侧载工具，由两部分组成：

- **AltStore**：安装在iPhone上的App，用来管理、签名和安装`.ipa`；
- **AltServer**：安装在电脑上（Windows/macOS）的服务端，用你的Apple ID给App签名，并通过iTunes的WiFi同步安装到手机。

只要手机和电脑在同一个WiFi环境下、且电脑上的AltServer在后台运行，AltStore就会自动在后台续签，不用手动操作。

不过注意：免费Apple ID同一时间只能安装3个App（包含AltStore自己），所以除AltStore外只能再装2个。

### 安装AltStore：
电脑端（Windows）：

1. 安装iTunes和iCloud —— 都要从Apple官网下载，**不要用Microsoft Store版本**，否则AltServer可能识别不到手机
2. 下载[AltServer](https://altstore.io/)，安装并运行，运行后右下角系统托盘会出现图标（电脑端的程序叫AltServer）
3. 手机用数据线连接电脑，解锁手机并点击"信任此电脑"；打开iTunes确认能识别到设备
4. 右键托盘中的AltServer图标 → `Install AltStore` → 选择你的iPhone，输入Apple ID和密码（开启双重认证需输入App专用密码）
5. 手机上出现AltStore图标后，首次打开前到 设置 → 通用 → VPN与设备管理 中信任对应的开发者证书，再打开AltStore登录同一个Apple ID（首次打开需允许"本地网络"权限）

如果托盘没有图标或识别不到手机，可以尝试以管理员身份运行AltServer。

### 安装TVBox ipa文件到iOS手机端
1. 手机端安装（推荐）：电脑保持开机并运行AltServer，手机和电脑连接**同一个WiFi**（不用插线；如果WiFi下找不到AltServer，再用数据线连电脑）。先把`.ipa`文件传到手机上（AirDrop隔空投送、iCloud云盘或聊天工具保存到"文件"），打开AltStore → My Apps（我的应用）→ 点击右上角`+` → 选择`.ipa`文件，输入Apple ID密码等待安装
2. 电脑端安装（临时备用）：按住`Shift`点击托盘中的AltServer图标 → `Sideload .ipa` → 选择手机和`.ipa`文件，输入Apple ID密码等待安装

注意：

- **电脑端`Sideload .ipa`安装的应用不会显示在手机AltStore的My Apps（我的应用）中，无法自动续签**，7天后过期需要用AltServer重新Sideload一次；想长期使用，请用上面的手机端方式安装
- `.ipa`存储路径不要有**中文**或特殊字符（踩坑过），建议放在纯英文路径下
- 手机上弹出提示时，到 设置 → 通用 → VPN与设备管理 中允许/信任
- 稍等一会即可安装成功

### 续签注意事项
- 免费账号7天到期后如果还没续签，打开App会提示"无法验证应用"，把手机连到运行AltServer的同一个WiFi下，AltStore会自动刷新续签，也可以在AltStore里手动点击刷新
- 想长期用，电脑上的AltServer需要经常开着（或定期打开刷新）；否则过期了要重新连电脑安装一次
- 付费Apple Developer Program账号可以把有效期延长到1年，但App仍需每年续签一次

## 使用iOS版本的ReelFlow与TVS
使用的时候直接导入TVBox的json订阅源发现用不了，提示只支持**猫源**（JS / MD5 清单 / 本地 ZIP 包）。

### 什么是猫源
猫源（也叫猫爪源，来自CatVod/猫爪项目）是另一种订阅格式，本质是一套**JS爬虫脚本**，和TVBox的JSON配置不一样。TVBox的JSON订阅里站点通常依赖Java的jar包（spider），iOS端运行不了这种jar，所以iOS端的壳一般支持用JS写的猫源。

订阅地址通常以`.js.md5`结尾，所以也叫**md5源**。`index.js.md5`是一个MD5清单文件，里面记录了需要加载的脚本及其MD5校验值；App拉取清单后自动下载并校验JS脚本，再运行这些脚本去抓取站点数据。

- ReelFlow的README说明它兼容猫源（JS / MD5 清单 / 本地 ZIP 包）、Android TVBox订阅源、JSON订阅等，兼容性更广
- TVS的README标明以羊壳（PeekPro）订阅为主，实际用md5源也能用（以各项目最新说明为准）

在GitHub上找到了一些说明：

[md5](https://github.com/jixiejishu/md5)

打开仓库复制其中一个接口地址（如`https://9280.kstore.vip/cat/index.js.md5`），在App的订阅/配置中心里导入，就可以像电视上一样在iOS上使用TVBox了。

提示：

- 源地址可能随时失效，优先使用仓库中标注⭐首选的地址
- 只用来路可信的源，第三方脚本运行时拥有应用内的文件与网络访问权限

## 其他签名工具（补充）
- [Sideloadly](https://sideloadly.io/)：电脑端签名安装`.ipa`，免费Apple ID同样7天有效，需手动重新签名
- [SideStore](https://sidestore.io/)：手机上自动续签，需要配合WireGuard组网
- TrollStore（巨魔）：支持部分iOS版本，可永久签名，但需对应系统版本漏洞

免费Apple ID的7天有效期和3个App限制都是苹果的政策，无论用哪种自签名工具都一样。
