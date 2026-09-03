# 命令参考

简体中文 · [English](Command-Reference-en) · [日本語](Command-Reference-ja) · [한국어](Command-Reference-ko) · [Français](Command-Reference-fr)

> [!IMPORTANT]
> 权威清单不在这一页，在 `commands` 的输出里。

```sh
node scripts/tcrn-workflow.mjs commands
```

它输出字节稳定的命令目录：每个动词、每个标志、标志的取值种类、是否是写操作、可用性。文档可能落后于代码，这个目录不会。在文档里看到一个动词名就去猜它的标志，是写出一条从未合法过的命令的标准方式。

单个动词的用法：

```sh
node scripts/tcrn-workflow.mjs <动词> --help
```

## 规模

137 个动词，其中 **65 个是写操作**，72 个只读。目录会标出每个动词是否 `mutates`。

> [!WARNING]
> 探索用只读动词，不要用写动词。对着活链「跑跑看它做什么」不是探索——终结性的状态转换回不来。确实需要试写操作，就建一个临时工作区试完丢掉。

## 按用途分类

| 用途 | 动词族 | 数量 |
| :--- | :--- | ---: |
| 工作记录 | `work-*`（create / list / show / annotate / transition / batch / draft / delete） | 8 |
| 知识 | `knowledge-*`（create / list / body / promote / retire / rebase / freshness 等） | 16 |
| 会议与决策门 | `conference-*`、`gate-*` | 11 |
| Claude Code 适配器 | `claude-adapter-*` | 15 |
| 宿主中立适配器 | `adapter-*` | 12 |
| 人格与画像 | `persona-*`、`profile-*` | 12 |
| 工作区迁移与搬迁 | `migration-*`、`relocation-*` | 9 |
| 产物与快照 | `artifact-*`、`snapshot-*` | 9 |
| 设置 | `settings-*`、`machine-settings-*`、`storage-*` | 8 |
| 项目 | `project-*` | 4 |
| 模型计划 | `model-plan-*` | 5 |
| 兼容与交换 | `compatibility-*`、`exchange-*` | 7 |
| 租约 | `lease-*` | 3 |
| 其它 | `commands`、`init`、`export`、`event-list`、`status`、`validate` 等 | 其余 |

## 三条使用纪律

**读版本 → 立刻写。** 每个写动词都要 `--expected-version`。读到版本号和发出写入之间不要插入别的操作，否则拿到的是过期版本，写入会被拒绝。

**状态图不能跳。** 已存在的记录走 `planned → ready → active → done`。想让新记录一出生就在进行中，用 `work-create --status active`，而不是试图从 `planned` 直接跳到 `active`——引擎会返回 `INVALID_TRANSITION`。

**大链不要用 `export`。** 它是全有或全无的，规范形式超过 1 MiB 就拒绝（`INPUT_OVERSIZED`）。改用分页读：`work-list`、`event-list`、`conference-position-list`、`conference-minutes-list`。`event-list` 逐字返回每条事件的三个哈希，消费者可以自己逐页重新推导整条链。

## 命令目录不带的东西

目录列出标志和它的取值种类，但不列出**合法取值**。那些只能从源码读。状态转换就是一例：`planned → ready → active → done` 是已存在记录的路径，而 `work-create --status` 直接设定出生状态，所以一条新建时就在进行中的记录起点是 `ready` 或 `active`，不是被一步步走过去的。
