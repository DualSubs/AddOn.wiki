## 简介
  * Microsoft Translate
    * Microsoft Translate 为免费翻译器，可以直连使用，Token有效期为十分钟
    * 启用后，每十分钟自动更新并填写Token，同时会将翻译器自动切换为Microsoft Translate（以免除tvOS用户操作）
  * Akamaized
    * 提供 Akamaized.net 流媒体解决方案的字幕翻译

## 功能列表
  * Microsoft Translate
    * 每十分钟自动更新并填写Token
    * 将翻译器自动切换为Microsoft Translate
  * Akamaized
    * 对于 https://*.akamaized.net/out/v1/${hash}.m3u8 的直播流地址进行字幕翻译

## 使用说明
  * Microsoft Translate
    * 安装后，等待每10分钟自动运行，首次使用需等待10分钟第一次刷新
  * Akamaized
    * 详见[🍿 DualSubs: 🎦 Universal#使用说明](../../Universal/wiki/🍿-DualSubs:-🎦-Universal#使用说明)

## 安装链接
  * Akamaized
    * 🆕V1.0版
      * Surge(Shadowrocket):
        * 🆕点击一键安装(Shadowrocket): [DualSubs.AddOn.Akamaized.sgmodule](https://api.boxjs.app/shadowrocket/install?module=https://github.com/DualSubs/AddOn/raw/main/modules/DualSubs.AddOn.Akamaized.sgmodule "🍿️ DualSubs: ➕ AddOn (Akamaized)")
        * `模块`链接: [DualSubs.AddOn.Akamaized.sgmodule](../raw/main/modules/DualSubs.AddOn.Akamaized.sgmodule "🍿️ DualSubs: ➕ AddOn (Akamaized)")
  * Microsoft Translate
    * 🆕V1.0版
      * Loon:
        * 🆕点击一键安装: [DualSubs.AddOn.Microsoft.Translate.plugin](https://api.boxjs.app/loon/import?plugin=https://github.com/DualSubs/AddOn/raw/main/modules/DualSubs.AddOn.Microsoft.Translate.plugin "🍿️ DualSubs: ➕ AddOn (Microsoft Translate)") 
        * `插件`链接: [DualSubs.AddOn.Microsoft.Translate.plugin](../raw/main/modules/DualSubs.AddOn.Microsoft.Translate.plugin "🍿️ DualSubs: ➕ AddOn (Microsoft Translate)")
      * Quantumult X:
        * 修改配置文件，在`[task_local]`段添加如下内容：
          ```
          */10 * * * * https://github.com/DualSubs/AddOn/raw/main/js/AddOn.Microsoft.Translate.js, tag=🍿️ DualSubs: ➕ AddOn (Microsoft Translate), img-url=https://github.com/Koolson/Qure/raw/master/IconSet/Color/Microsoft.png, enabled=true 
      * Surge:
    * 🆕点击一键安装: [DualSubs.AddOn.Microsoft.Translate.sgmodule](https://api.boxjs.app/surge/install-module?url=https://github.com/DualSubs/AddOn/raw/main/modules/DualSubs.AddOn.Microsoft.Translate.sgmodule "🍿️ DualSubs: ➕ AddOn (Microsoft Translate)")
        * `模块`链接: [DualSubs.AddOn.Microsoft.Translate.sgmodule](../raw/main/modules/DualSubs.AddOn.Microsoft.Translate.sgmodule "🍿️ DualSubs: ➕ AddOn (Microsoft Translate)")
      * Stash:
        * `覆写`链接: [DualSubs.AddOn.Microsoft.Translate.stoverride](../raw/main/modules/DualSubs.AddOn.Microsoft.Translate.stoverride "🍿️ DualSubs: ➕ AddOn (Microsoft Translate)")
      * Shadowrocket:
        * 🆕点击一键安装: [DualSubs.AddOn.Microsoft.Translate.srmodule](https://api.boxjs.app/shadowrocket/install?module=https://github.com/DualSubs/AddOn/raw/main/modules/DualSubs.AddOn.Microsoft.Translate.srmodule "🍿️ DualSubs: ➕ AddOn (Microsoft Translate)")
        * `模块`链接: [DualSubs.AddOn.Microsoft.Translate.srmodule](../raw/main/modules/DualSubs.AddOn.Microsoft.Translate.srmodule "🍿️ DualSubs: ➕ AddOn (Microsoft Translate)")

## 更新日志
  * Microsoft Translate
