# Quantumult X 配置

自用的 Quantumult X 合并版配置，国内直连、国外代理，AI 服务自动避开香港节点。

## 用途

- 国内 App / 域名 / IP 直连，国外走代理；香港、澳门不做 IP 级一刀切直连，未收录域名走 final 代理；台湾走代理列表。
- AI 策略组候选含美国 / 日本 / 新加坡地区组，避开不支持 OpenAI / Claude 的香港节点。
- 广告拦截由策略组开关控制，可在界面切 direct 关闭；含秋风广告规则。
- MitM hostname 精简为本地必需域，银行 / 金融域不做本地 MitM。

## 使用方法

1. 下载 `QuantumultX.conf` 导入 Quantumult X。
2. 打开配置，找到 `[server_remote]` 一节，把占位符 `https://你的机场订阅地址` 替换为你自己的机场订阅地址，并把该行 `enabled=false` 改为 `enabled=true`。
   - 订阅格式需为 Quantumult X 格式；若机场只给 Clash / 通用订阅，先在机场后台切换或转换格式。
3. 首次导入前确保已有可用代理连接（全局模式即可），否则 GitHub 上的远程规则与资源解析器可能拉不下来。
4. 去广告重写需要 MitM：Quantumult X → 设置 → MitM → 生成并安装证书，再到 iOS「设置 → 通用 → 关于本机 → 证书信任设置」开启完全信任。

> 注意：不要把填好真实订阅地址的配置公开分享，订阅链接等同账号凭据。

## 规则来源致谢

本配置的远程规则、解析器与图标来自以下开源项目，感谢各位作者：

- [秋风广告规则 AWAvenue-Ads-Rule](https://github.com/TG-Twilight/AWAvenue-Ads-Rule) — 广告过滤规则
- [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) — 分流规则（Telegram、OpenAI、Netflix、YouTube、Spotify、Apple、国内/国外网站等）与广告重写
- [ConnersHua/RuleGo](https://github.com/ConnersHua/RuleGo) — 广告拦截规则
- [ddgksf2013](https://github.com/ddgksf2013) — Ai 合集规则与 YouTube 去广告重写
- [KOP-XIAO/QuantumultX](https://github.com/KOP-XIAO/QuantumultX) — 资源解析器与流媒体解锁检测脚本
- [Koolson/Qure](https://github.com/Koolson/Qure) — 策略组图标
- [I-am-R-E/Functional-Store-Hub](https://github.com/I-am-R-E/Functional-Store-Hub) — IP 地理位置查询脚本

各规则的许可与更新以原仓库为准。
