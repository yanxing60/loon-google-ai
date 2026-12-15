# Loon Google & AI 分流规则

适用于 iOS Loon 的 Google 与海外 AI 服务完整分流规则（共 504 条规则）。

## 文件说明

- `Loon-Google-AI.plugin`：带插件头与中文分段注释，推荐在 Loon 中作为插件订阅使用。
- `Loon-Google-AI.list`：纯规则版，可粘贴到 Loon 配置 `[Rule]` 段最前面，或用于远程规则。

## Loon 订阅方法

1. 复制本仓库中 `Loon-Google-AI.plugin` 的 Raw 地址。
2. 打开 Loon -> 插件 -> 右上角 `+` -> 粘贴地址 -> 安装并启用。
3. 如 `raw.githubusercontent.com` 访问不稳定，可使用 jsDelivr 镜像：把 Raw 地址中的 `https://raw.githubusercontent.com/<用户>/<仓库>/main/` 替换为 `https://cdn.jsdelivr.net/gh/<用户>/<仓库>@main/`。

## 策略说明

- 规则中默认策略均为 Loon 内置 `PROXY`。
- 全局替换 `PROXY` 为自定义策略组名即可（如 `Proxy` / `节点选择`）。
- 拆分 Google 与 AI：把“Google AI 专项”和 AI 相关段落改为 `AI` 组，其余 Google 改为 `Google` 组。
- 文件末尾包含注释状态的 GCP 网段与国内 AI `DIRECT` 直连建议，按需取消注释。