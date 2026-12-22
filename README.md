# Loon 分流规则集

每个文件可以独立订阅。复制表格中的「订阅」链接，在 Loon 的「规则」页面添加规则订阅，再选择对应策略。

| 规则集 | 条数 | 覆盖范围 | 链接 |
| --- | ---: | --- | --- |
| [Google Voice](GoogleVoice.list) | 2 | 网页入口和电话服务域名，不包含共享的 Google 域名。 | [订阅](https://raw.githubusercontent.com/RiverYu99/loon-rules/main/GoogleVoice.list) |
| [Apple 商店与账户](AppleStore.list) | 6 | Apple ID、App Store、iTunes 与静态资源。 | [订阅](https://raw.githubusercontent.com/RiverYu99/loon-rules/main/AppleStore.list) |
| [Apple 系统更新](AppleUpdate.list) | 19 | 系统更新、签名校验与恢复下载的精确主机名。 | [订阅](https://raw.githubusercontent.com/RiverYu99/loon-rules/main/AppleUpdate.list) |
| [Apple 开发者](AppleDeveloper.list) | 3 | 开发者网站及下载入口，包含中国大陆下载域名。 | [订阅](https://raw.githubusercontent.com/RiverYu99/loon-rules/main/AppleDeveloper.list) |
| [国内 AI](ChinaAI.list) | 4 | DeepSeek、千问、豆包和 Kimi 的主域名及其子域名。 | [订阅](https://raw.githubusercontent.com/RiverYu99/loon-rules/main/ChinaAI.list) |
| [开发工具与镜像](DevTools.list) | 11 | Homebrew、Hugging Face、Docker Hub 和镜像下载。 | [订阅](https://raw.githubusercontent.com/RiverYu99/loon-rules/main/DevTools.list) |
| [开发依赖与包管理](Packages.list) | 6 | PyPI、Python 包托管、Dart、Flutter 与 CocoaPods。 | [订阅](https://raw.githubusercontent.com/RiverYu99/loon-rules/main/Packages.list) |
| [广告拦截](AdBlock.list) | 12 | 仅匹配列出的广告主机，不扩展到整个站点。 | [订阅](https://raw.githubusercontent.com/RiverYu99/loon-rules/main/AdBlock.list) |

## 匹配方式

- `DOMAIN` 只匹配完整主机名。
- `DOMAIN-SUFFIX` 匹配指定域名及其子域名。
- 如果已有 Google 等通用订阅，请把 Google Voice 和开发依赖放在前面，以便优先匹配。

规则文件只包含匹配条件。各项策略由订阅者在 Loon 中设置。
