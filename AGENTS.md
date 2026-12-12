# SideX · Chrome 扩展

SideX 在 X 页面内展示和操作评论。复现时记下页面入口、语言以及侧栏状态。

| 任务 | 入口与判断依据 |
| --- | --- |
| 改交互、页面桥接或权限 | 从[产品说明](README_CN.md)、[扩展清单](manifest.json)找入口。按职责查 [content](content.js)、[page bridge](page-bridge.js) 与 [background](background.js)，权限和数据用途查[隐私政策](PRIVACY_POLICY.md)。 |
| 验证改动 | 从[已有测试](tests/)挑相关用例，项目测试命令见[package.json](package.json)。浏览器内行为需在已加载对应构建的扩展上核实。 |
| 准备商店版本 | 按[打包脚本](scripts/package-store.ps1)和[商店说明](docs/STORE_LISTING.md)核对版本、ZIP 与列表内容。打包、提交审核和商店更新各自记录。 |
