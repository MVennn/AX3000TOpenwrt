# docs/ 索引

> **一句话**：这里只有索引与定位，不放正文 —— 每篇文档一句话说明「它管什么」，
> 规则本身按 [DOC-RULES.md](DOC-RULES.md) 的单一正本原则只在对应文档里定义。

文档分四类。每篇开头都有一个「一句话」引言块，先看它再决定要不要往下读。

> 本仓是脱敏后的公开参考实现：原始设备证据、内部进度台账、审计报告与 `.work/private-history.bundle` 私有完整历史镜像不随公开仓发布。

---

## 一、架构与基线

| 文档 | 一句话定位 |
|---|---|
| [HARDWARE.md](HARDWARE.md) | 硬件与固件基线：型号 / SoC / 内存 / 拓扑，每条带来源与时点，换环境须重验 |
| [OPERATIONS.md](OPERATIONS.md) | 路由器状态速查：当前配置值、访问入口、需要的包、自检命令，改动即刷新 |
| [TUNING-RESEARCH.md](TUNING-RESEARCH.md) | 路由调优研究与 GitHub 高星项目对照：外部研究逐条对齐本机实测，只列真正待落地项 |

## 二、功能专项

| 文档 | 一句话定位 |
|---|---|
| [DEPLOY.md](DEPLOY.md) | 部署映射正本：本地路径 → 路由器目标路径 → 被谁调用 → 回退方式，外加目录职责 |

## 三、流程与规范

| 文档 | 一句话定位 |
|---|---|
| [DOC-RULES.md](DOC-RULES.md) | 文档规则正本：分类定位、单一正本映射表、链接纪律、变更触发矩阵、体量预算 |
| [MAINTENANCE.md](MAINTENANCE.md) | 备份区保留策略与清理流程：命名约定、修剪阈值、改完即删、不做什么清单 |
| [BACKUP-VAULT.md](BACKUP-VAULT.md) | 私有金库 `vault/`：不可再生的回退材料放哪、怎么取回、为什么绝不入库 |
| [TROUBLESHOOTING.md](TROUBLESHOOTING.md) | 排障手册：十个高频现象按「现象 → 步骤 → 原因 / 解法」写，命令可直接粘贴 |
| [PITFALLS.md](PITFALLS.md) | 机制级坑与红线正本：tmpfs OOM / `/var` 软链 / 静默回退 / overlay 余量 |
| [SECRETS.md](SECRETS.md) | 凭据位置清单与轮换建议：只写存放位置与读取方式，不写任何明文值 |
| [VERSIONING.md](VERSIONING.md) | 版本晋升正本：三段式进位、版本号只维护在 CHANGELOG、什么时候不动版本号 |
| [release-notes/README.md](release-notes/README.md) | Release 说明格式正本：四动词、一行一条、按对象拆行、覆盖率红线、固定尾巴 |

## 四、参考资料

| 位置 | 一句话定位 |
|---|---|
| [release-notes/](release-notes/README.md) | 面向使用者的 Release 说明，文件名 = `versionName`（不带 `v`，见格式正本） |
| [release-notes/0.8.0.md](release-notes/0.8.0.md) | 最近一份 Release 说明：守护只读体检/预演与健康快照 JSON、刷机保留清单补齐 |
| [release-notes/0.7.0.md](release-notes/0.7.0.md) | 0.7.0 说明：guardian 补回流量归因 cron 自愈、日志降噪、排障手册十个高频现象 |
| [release-notes/0.6.0.md](release-notes/0.6.0.md) | 上一版 Release 说明：四张自建 nft 表与生成器、健康快照入库、刷机保留清单补齐、门禁 GBK 自毁修复 |
| [release-notes/0.5.0.md](release-notes/0.5.0.md) | 上一版 Release 说明：AI API 数据面探活、备份修剪三修与 /root/backup 扩管、tmp-watch 迁 tmpfs |
| [release-notes/0.4.1.md](release-notes/0.4.1.md) | 上一版 Release 说明：锁回收、探针状态码、恢复门控、脚本健壮性 |
| [release-notes/0.4.0.md](release-notes/0.4.0.md) | 上一版 Release 说明：干净出口运行时解析、站点健康守卫与 7890 收口 |
| [release-notes/0.3.1.md](release-notes/0.3.1.md) | 上一版 Release 说明：候选列表去掉会打架的节点 |
| [release-notes/0.3.0.md](release-notes/0.3.0.md) | 上一版 Release 说明：干净出口改走 HY2 池 |
| [release-notes/0.2.0.md](release-notes/0.2.0.md) | 上一版 Release 说明：干净出口自动切换与内存闸门 |
| [release-notes/0.1.0.md](release-notes/0.1.0.md) | 首版 Release 说明：你现在能拿到什么 |
| 仓库根 [CHANGELOG.md](../CHANGELOG.md) | 开发者记录：按对象拆行的变更清单（**版本号本身**在这里维护） |
| [UPSTREAM.md](UPSTREAM.md) | 上游行为对照正本：依赖的 OpenWrt / LuCI 行为逐条给出源码路径供核对 |
| 仓库根 [NOTICE](../NOTICE) | 第三方声明：引用的开源项目、来源、许可证与为何使用 |
| 仓库根 [LICENSE](../LICENSE) | 许可证全文（MIT），与 [NOTICE](../NOTICE) 的第三方声明配套 |
| 仓库根 [third-party/](../third-party/README.md) | 上游项目索引（本仓不 vendor 源码）；若将来 vendor 上游，每个子目录补一份 `UPSTREAM.md` |

---

## 版本 / 发版规则的正本归属（已收口）

本节记录原「待补」表的最终去向，避免后人再去找一篇不存在的 `RELEASE.md`。

| 文档 | 状态 | 说明 |
|---|---|---|
| `docs/VERSIONING.md` | **已建** —— 见上表 | 版本三段式进位规则 |
| `docs/RELEASE.md` | **不单独建** | 发版与交付规则**并入** [VERSIONING.md](VERSIONING.md)（版本号进位 / 版本号在哪维护 / 什么时候不动版本号 / 打 tag）+ [release-notes/README.md](release-notes/README.md)（Release 说明格式）—— 发版规则本就是版本晋升的一部分，另立一篇只会让两处口径分叉 |

---

> 新增 / 删除文档后**必须同步更新本索引**（规则见 [DOC-RULES.md](DOC-RULES.md)）；
> 新文档至少要被一处既有文档引用，不允许孤儿。
