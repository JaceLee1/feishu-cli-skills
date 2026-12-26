# 安装与检查

[返回项目说明](README.md) · [查看使用示例](usage-guide.md)

阅读指南不需要下载仓库。使用支持 Agent Skills 的宿主时，先核对目标目录是否包含 `SKILL.md`，再按宿主文档导入选定目录。无需以管理员身份运行历史脚本。

| 目录 | 可以导入什么 | 需要另行准备什么 |
|---|---|---|
| [info-monitor](skills/info-monitor/) | 技能说明与示例模块 | 如要调用模块，需要 Node.js、兼容的依赖以及自己的入口程序。 |
| [wechat-radar](skills/wechat-radar/) | 说明与操作边界 | 外部程序未随仓提供。来源或许可不清时停在说明阅读阶段。 |
| [visual-style-ppt-skill](skills/visual-style-ppt-skill/) | 仅可阅读来源说明 | 本目录没有安装入口。 |

## 检查资讯示例

- [monitor.js](skills/info-monitor/scripts/monitor.js) 使用 CommonJS 和 `cheerio`，导出获取、解析和关键词判断函数。
- [feishu.js](skills/info-monitor/scripts/feishu.js) 通过 `require` 引用 `node-fetch`。先核所选版本的模块兼容性，切勿直接接入正式群或写入正式文档。
- [sites.js](skills/info-monitor/references/sites.js) 只定义候选来源。配置数量不代表当前可用数量。
- 本目录没有依赖锁、完整启动器或测试入口。不要直接运行 `npm start`。如已取得源码，在仓库根目录可做以下离线语法检查。

```sh
node --check skills/info-monitor/scripts/monitor.js
node --check skills/info-monitor/scripts/feishu.js
node --check skills/info-monitor/references/sites.js
```

语法通过仍需分别核对依赖、站点访问许可和飞书权限。只做本地筛选不需要飞书凭据。需要停止使用时，在宿主中移除对应入口，撤销单独授予的权限，并核查自己创建的定时任务。
