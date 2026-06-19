# 小鹅通直播回放字幕提取

这是一个可公开分享的 Codex skill 仓库，用于把已授权的小鹅通直播回放整理成：

- 清洁文字稿
- 章节摘要
- 关键要点
- 待办清单
- 金句
- 阅读版合集

## 仓库结构

```text
.
|-- README.md
|-- LICENSE
|-- .gitignore
|-- xiaoetong-live-transcript/
|   |-- SKILL.md
|   |-- README.md
|   |-- agents/
|   |-- assets/
|   |-- references/
```

## 这个仓库适合谁

- 想把已授权的小鹅通回放整理成文字稿的人
- 想在 Codex 里复用一套稳定工作流的人
- 想分享一个可安装、可复用 skill 的人

## 核心原则

- 只处理有权限访问的内容
- 不要求用户提供密码、cookie、token、私密请求头
- 优先字幕和轻量音频路线
- 不鼓励绕过登录、付费、加密或平台限制

## 使用方式

优先查看：

- [xiaoetong-live-transcript/SKILL.md](./xiaoetong-live-transcript/SKILL.md)

如果对方要安装或复用这个 skill，通常需要整个 `xiaoetong-live-transcript` 文件夹，而不是只拿 `SKILL.md` 单文件。

## 分享建议

公开分享时，优先分享这个 skill 文件夹所在位置：

- `xiaoetong-live-transcript/`

如果你是在 GitHub 仓库里分享，通常把这个仓库链接发给对方，再提醒对方重点查看 `xiaoetong-live-transcript/` 即可。
