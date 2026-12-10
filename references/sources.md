# 来源与更新

整理日期：2026-12-10。该技能为用户定制，不冒充 B站官方技能。

## 写法来源

用户提供的《可直接转给 UP 主 Agent 的执行 prompt》（2026-11-17）及同日确认的项目优化写作偏好：真实基线、分阶段实验、防止虚假达标、真实可操作终点、失败恢复、可复查交付。

样例中的《刘晓艳行动》、Godot 4.5、49 MB PCK、38 MB WASM、主包 10 MB、30% 改善、140 MB 账号额度及横屏布局均非所有 Toy 的默认事实或验收标准。示例只用于提炼方法，不提供当前执行授权。

## 当前官方核验入口

| 资料 | 使用方式与本次核验状态 |
| --- | --- |
| [bilibili/toy](https://github.com/bilibili/toy) | 2026-12-10 已读取公开官方仓库；用来发现创作者工具及工程检查入口 |
| [Toy 内容检查清单](https://github.com/bilibili/toy/blob/main/skills/toy/references/content-checklist.md) | 同日读取线上版本，核对资源子路径、入口、路由、限流和警告边界；平台限额仍应每次复核 |
| [Toy 发布指南](https://www.bilibili.com/toy/publish/guide) | 页面可达但本次网页文本工具未取得正文；不能说已验证其中全部 FAQ／SDK 内容。任务需要时用可用官方页面、用户提供的当前文档或已有工具读取 |
| [官方 Toy 技能入口](https://github.com/bilibili/toy/blob/main/skills/toy/SKILL.md) | 发布工作流的更新入口；具体命令先读取安装版本的自描述；本技能不固定发布 flag 矩阵 |

本机项目曾保存 2026-11-16 的 Toy JS SDK 能力文档及官方仓库副本，提供了身份、存档、容器和能力检测的历史上下文。它们不作为当前 API 签名、容量或权限状态的唯一依据，也不是迁移本技能所必需的文件。

## Godot 参考

2026-12-10 已读取以下 4.5 官方页面和引擎入口。落地时切换到工程实际版本核对；同一主版本的模板与补丁差异也需记录。

- [Web 导出与浏览器限制](https://docs.godotengine.org/en/4.5/tutorials/export/exporting_for_web.html)
- [PCK／ZIP 资源包](https://docs.godotengine.org/en/4.5/tutorials/export/exporting_pcks.html)
- [运行时文件与媒体加载](https://docs.godotengine.org/en/4.5/tutorials/io/runtime_file_loading_and_saving.html)
- [ProjectSettings 资源包挂载](https://docs.godotengine.org/en/4.5/classes/class_projectsettings.html#class-projectsettings-method-load-resource-pack)
- [Godot 4.5 Web Engine 实现](https://github.com/godotengine/godot/blob/4.5-stable/platform/web/js/engine/engine.js)
- [ResourceLoader](https://docs.godotengine.org/en/4.5/classes/class_resourceloader.html) 与 [Preloader](https://github.com/godotengine/godot/blob/4.5-stable/platform/web/js/engine/preloader.js)：进一步核验入口，本次未逐项审查。

## 防止规则过期

每次涉及可变限制、SDK 参数或发布行为时，记录来源日期、实际版本与已验证行为。若资料不一致，结合当前官方材料、工具自描述和可复现平台反馈辨别适用范围；没有证据不擅自宣布旧规则失效。

不要自动更新工程引擎、CLI、官方副本或用户配置来追逐新版本。当前工具缺能力时先说明具体缺口，按用户授权选择升级或可用替代路径。
