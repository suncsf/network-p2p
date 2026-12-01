# 2026-12-01 当日核心索引

> 关键词 → 记忆文件 映射；只放索引和摘要，详细内容见记忆文件。

| 关键词 | 记忆文件 | 摘要 |
| --- | --- | --- |
| 源映射警告 | [调试串台.md](调试串台.md) | DevTools/调试器「无法读取源映射 ENOENT」30 条，路径全指 feishu_cli，系调试器 webRoot 错配，无害 |
| 调试串台 | [调试串台.md](调试串台.md) | network-p2p 工作区 attach 到了 feishu_cli 的 Electron 窗口，两项目共用 9222 调试端口所致 |
| REMOTE_DEBUGGING_PORT | [调试串台.md](调试串台.md) | 两项目 launch.json 均为 9222，后启动的应用占用端口，attach 端串台 |
| 调试端口冲突 | [调试串台.md](调试串台.md) | 解法：不同时调试两项目，或其中一个改 9223（launch env + attach port 同步改） |
| feishu_cli | [调试串台.md](调试串台.md) | F:\project\feishu_cli = feishu-agent-workbench，同构 electron-vite 项目，依赖含 element-plus/marked/dompurify |
| webRoot | [调试串台.md](调试串台.md) | `${workspaceFolder}/src/renderer` 把 feishu_cli 的 @fs URL 拼到本项目路径下读 .map，故 ENOENT |

## 当日要点

- 诊断「源映射无法读取」警告：确认本项目依赖完整、无 feishu_cli 引用、全链路无符号链接，根因为两项目共用 9222 调试端口导致调试器串台；无代码变更，警告可忽略。
