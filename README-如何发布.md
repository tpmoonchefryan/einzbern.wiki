# 如何把这些页面发布到 GitHub Wiki

本目录是 TCRN Workflow 的 Wiki 页面源文件，共 9 页。它不属于任何一个受门约束的仓库，改动这里不会触发门。

## 前置：Owner 手工建第一页

`has_wiki` 已经打开（2026-09-03 由 gh api 设置），但**开开关不会创建 wiki 的 git 仓**。实测：

```
git ls-remote https://github.com/tpmoonchefryan/tcrn-workflow.wiki.git
remote: Repository not found.
```

必须先在浏览器里建出第一个页面，wiki 仓才存在。步骤：

1. 打开仓库页面顶部的 **Wiki** 标签
2. 点 **Create the first page**
3. 标题填 `Home`，内容随便写一个字，保存

这一步只能人工完成。

## 之后：推送全部 9 页

```bash
cd /private/tmp && git clone https://github.com/tpmoonchefryan/tcrn-workflow.wiki.git && cp "/Users/ryanlan/Code/platform-docs/wiki/tcrn-workflow/"*.md tcrn-workflow.wiki/ && rm -f tcrn-workflow.wiki/README-如何发布.md && cd tcrn-workflow.wiki && git add -A && git -c user.name=tpmoonchefryan -c user.email=253097889+tpmoonchefryan@users.noreply.github.com commit -m "docs: 初始 Wiki 页面集" && git push
```

推送前请注意：**这是对外发布**，与本地测试是分开的关卡。

## 页面清单

| 文件 | 内容来源 |
| --- | --- |
| `Home.md` | 新写，导航 |
| `快速开始.md` | 新写，含旧 README 的 Quick start 命令 |
| `架构总览.md` | 旧 README 的 Architecture in 60 seconds，含 mermaid 图 |
| `命令参考.md` | 新写，137 个动词按用途分类 |
| `判据与门.md` | 新写，122 条判据 + 24 道 P1 门 + 九组验收门 |
| `仓库布局.md` | 旧 README 的 Repository layout + AGENTS.md 的两条边界 |
| `已知限制.md` | 旧 README 的 Known limits 与 What this does not govern |
| `常见问答.md` | 新写，含旧 README 的 Plain answers 若干条 |
| `信任链与发版.md` | 旧 helper README 的 How the trust chain fits together |

## 尚未迁移的内容

旧 README 39,193 字节里，以下几节尚未搬到 Wiki，仍只存在于 git 历史（`git show <改造前提交>:README.md`）：

- `Using it for real work` 的完整操作流程
- `Numbers that are checked, not promised` 的逐条数字
- `Status, honestly` 里 Claude Code 与 Codex 的逐项证据分级

这三节的共同点是**证据分级叙述**，需要逐条核对当前实测值才能搬，不宜照抄。建议单独开单。
