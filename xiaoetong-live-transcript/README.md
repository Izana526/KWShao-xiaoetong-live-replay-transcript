# xiaoetong-live-transcript

这是一个可分享的 Codex skill，用来把已授权的小鹅通直播回放整理成文字稿、摘要和阅读版合集。

## 主要能力

- 识别输入来源：回放链接、课程名、字幕、音频、视频、原始转写
- 优先走字幕或轻量音频路线
- 生成清洁文字稿、章节摘要、关键要点、待办和金句
- 在用户授权时清理中间大文件

## 分享时建议怎么给别人

- 最稳的方式：分享整个 `xiaoetong-live-transcript` 文件夹
- 不要只发 `SKILL.md`
- `agents/`、`assets/`、`references/` 最好一起保留

## 安装思路

- 对方可以把这个 skill 文件夹放进自己的 Codex skills 目录
- 或者按 GitHub 仓库路径安装这个 skill

## 使用前边界

- 只处理用户有权限访问的回放内容
- 不要求用户提供密码、cookie、token、私密请求头
- 不绕过登录、付费、加密或平台限制
