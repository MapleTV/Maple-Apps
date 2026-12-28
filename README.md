# Maple TV · Android 电视应用

[下载应用商店](https://github.com/MapleTV/Maple-Apps/releases/latest/download/MapleStore.apk) · [全部版本及源码](https://github.com/MapleTV/Maple-Apps/releases) · [更新清单](https://github.com/MapleTV/Maple-Apps/releases/latest/download/update.json) · [SHA-256](https://github.com/MapleTV/Maple-Apps/releases/latest/download/SHA256SUMS.txt)

国内下载可使用 [Gitee 发行版](https://gitee.com/mapletv/maple-apps/releases) · [Gitee 更新清单](https://gitee.com/mapletv/maple-apps/raw/master/update.json)。两个平台提供相同的安装包、源码和校验值。

首次使用请安装 Maple Store。打开「应用商店 → 设置 → Maple 系列更新 → 检查全部更新」，选择应用并按系统提示确认安装。已安装同签名版本可直接升级。旧版商店请先更新商店本身，再重新打开。Maple Store 1.6.0 起会在安装前核对双平台的签名清单，直接下载最新版完整安装包，优先尝试 Gitee，连接或校验失败时切换 GitHub。打开商店时默认每天检查一次，网络不可用时会保留本地清单。

| 应用 | Android 最低版本 | 安装包 | 对应源码 |
| --- | --- | --- | --- |
| Maple Store · 应用商店 | 11 | [APK](https://github.com/MapleTV/Maple-Apps/releases/latest/download/MapleStore.apk) | [源码 ZIP](https://github.com/MapleTV/Maple-Apps/releases/latest/download/MapleStore-source.zip) |
| 清悦Music · 音乐 | 8.0 | [APK](https://github.com/MapleTV/Maple-Apps/releases/latest/download/MapleMusic.apk) | [源码 ZIP](https://github.com/MapleTV/Maple-Apps/releases/latest/download/MapleMusic-source.zip) |
| Maple Keys · 输入法 | 8.0 | [APK](https://github.com/MapleTV/Maple-Apps/releases/latest/download/MapleKeys.apk) | [源码 ZIP](https://github.com/MapleTV/Maple-Apps/releases/latest/download/MapleKeys-source.zip) |
| Maple Bro · 浏览器 | 7.0 | [APK](https://github.com/MapleTV/Maple-Apps/releases/latest/download/MapleBro.apk) | [源码 ZIP](https://github.com/MapleTV/Maple-Apps/releases/latest/download/MapleBro-source.zip) |
| Maple Files · 文件管理器 | 11 | [APK](https://github.com/MapleTV/Maple-Apps/releases/latest/download/MapleFiles.apk) | [源码 ZIP](https://github.com/MapleTV/Maple-Apps/releases/latest/download/MapleFiles-source.zip) |
| Maple Cast · 投屏 | 6.0 | [APK](https://github.com/MapleTV/Maple-Apps/releases/latest/download/MapleCast.apk) | [源码 ZIP](https://github.com/MapleTV/Maple-Apps/releases/latest/download/MapleCast-source.zip) |
| Maple Player · 视频播放器 | 7.0 | [APK](https://github.com/MapleTV/Maple-Apps/releases/latest/download/MaplePlayer.apk) | [源码 ZIP](https://github.com/MapleTV/Maple-Apps/releases/latest/download/MaplePlayer-source.zip) |
| Maple Live · 电视直播 | 8.0 | [APK](https://github.com/MapleTV/Maple-Apps/releases/latest/download/MapleLive.apk) | [源码 ZIP](https://github.com/MapleTV/Maple-Apps/releases/latest/download/MapleLive-source.zip) |

清悦Music 支持本地曲库和连续单曲推荐。在 Maple Store 1.6.0 或更高版本中直接搜索「清悦」即可安装。音乐应用的安装包不含歌曲或第三方音源合集。可选订阅会在用户确认后从原作者仓库联网获取并运行第三方脚本，再按需检查更新。

Maple Keys 支持离线拼音和手机扫码。旧版商店请先升级到 1.4.3 或以上。初次使用请在系统设置中启用 Maple Keys 并选为默认输入法。只在可信局域网内扫码，避免发送敏感信息。

投屏和视频播放器含 armeabi-v7a 原生库，需要设备支持 32 位 ARM。无线投屏能力、解码格式、节目单和第三方服务可用性视设备及网络而定。请仅使用你有权访问的内容。

## 源码和致谢

每个发行版都在附件中提供与安装包同名的源码压缩包，包含构建说明和相关许可。GitHub 自动生成的仓库归档仅包含发布说明和清单。自行编译需使用自己的签名。

- Maple Bro 改编自 Fedir Tsapana 的 [TV Bro v3.2.0](https://github.com/truefedex/tv-bro/tree/v3.2.0)，遵循源码中的 LICENSE.md。
- Maple Cast 基于 [MiracastReceiver v1.2.21](https://github.com/weekdayjast/MiracastReceiver/tree/v1.2.21)。AirPlay 组件的源码见 [android-airplay-server v0.0.36](https://github.com/jqssun/android-airplay-server/tree/v0.0.36) 和 [UxPlay](https://github.com/FDH2/UxPlay/tree/df67c212a433cf6dda3676dd40c097900d24e645)，改动及构建说明见源码中的 NOTICE.md 和补丁目录。
- Maple Player 基于 [Just (Video) Player v0.220](https://github.com/moneytoo/Player/tree/v0.220)，解码库构建说明在源码的 app/libs 目录。
- Maple Live 含改编自 [mytv-android](https://github.com/mytv-android/mytv-android/tree/49f4232e961f316240721b34180ce2906017c571) 的代码，按 GNU AGPL v3 发布。台标出处见该应用源码说明。
- Maple Keys 参考 [TVKeyboard](https://github.com/Leisurelybear/TVKeyboard) 的操作流程，采用 ZXing Core 生成二维码，使用 jieba 词频与 pypinyin 生成离线拼音索引。各组件许可见输入法源码的 assets 目录。
- 清悦Music 基于 [Walkman TV](https://github.com/SincereXing/walkman-tv/tree/dc187d3f93c4a9d427d7699fac6ea0bc4046564f) 开发，采用 Apache 2.0 许可。订阅选项连接 [pdone/lx-music-source](https://github.com/pdone/lx-music-source)，该第三方项目独立维护。
- 其他组件的作者、许可及使用说明见各自的源码包。本项目独立维护，与上游作者无隶属关系。
