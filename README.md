# Loon 规则镜像与兜底

作者：Cameron。由 AI 辅助维护。

## 内容

- `rules/`：MagicRule 规则集镜像（20 条），每日检查上游，有更新才同步，提交信息带日期与更新条数。
- 根目录 `fallback*.list`：镜像失效时的兜底规则，严格排在镜像订阅之后使用。
- `local/muse-local-rules.list`：手机 muse.lcf 本地分流规则快照（按策略组分组，仅备份/查阅，不被订阅）。

## 订阅地址

镜像：`https://raw.githubusercontent.com/Gory403562/loon-rules/main/rules/<规则名>.list`
兜底：`https://raw.githubusercontent.com/Gory403562/loon-rules/main/fallback-<策略>.list`

文件路径保持稳定，不要随意移动或改名，Loon 配置按 raw 地址订阅。回滚用固定提交号的 raw 链接（把 `main` 换成提交号）。

插件在 [loon-plugins](https://github.com/Gory403562/loon-plugins)，Scripting 脚本在 [scripting-scripts](https://github.com/Gory403562/scripting-scripts)。
