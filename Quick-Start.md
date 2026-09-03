# 快速开始

简体中文 · [English](Quick-Start-en) · [日本語](Quick-Start-ja) · [한국어](Quick-Start-ko) · [Français](Quick-Start-fr)

## 工具链

固定版本：**Node 24.16.0**、**pnpm 11.3.0**。依赖的生命周期脚本全程关闭，安装过程不执行任何第三方代码。

```sh
pnpm install --offline --frozen-lockfile --ignore-scripts
```

## 让框架自己证明一遍

```sh
pnpm verify:p1
```

这一条命令跑 24 道门，全程离线，任何一处意外都会停下。首次运行大约 3 分钟。

想看它证明了什么，读 `verification-map.yaml`——122 条判据，每条绑一个可观测的原因码。

## 构建并列出命令

```sh
pnpm build
node scripts/tcrn-workflow.mjs commands
```

> [!IMPORTANT]
> `commands` 输出的是字节稳定的命令目录：每个动词、每个标志、标志的取值种类、是否是写操作、以及可用性。这是「有什么」的唯一权威，文档不是。

## 第一个工作区

```sh
# 建立并校验
node scripts/tcrn-workflow.mjs validate --workspace <路径>

# 读当前版本号，下一步写入要用它
node scripts/tcrn-workflow.mjs status --workspace <路径>

# 新建一条工作记录
node scripts/tcrn-workflow.mjs work-create \
  --workspace <路径> --expected-version <刚读到的版本> \
  --at <时间> --project-id <项目> --external-key <键号> \
  --kind Story --status planned --scope "<范围>"
```

`--expected-version` 不是可选的礼节，它是并发控制。别人先写了，你的写入会被拒绝，而不是静默覆盖。所以顺序永远是**读版本 → 立刻写**，中间不要插入别的操作。

## 检索

```sh
node scripts/tcrn-workflow.mjs work-list --workspace <路径> --search "<关键词>" --scope-bytes 65536
```

> [!WARNING]
> 大链不要用 `export`。它是全有或全无的，规范形式超过 1 MiB 会拒绝（`INPUT_OVERSIZED`）。分页读用 `work-list`、`event-list`、`conference-position-list`、`conference-minutes-list`。

## 常见的第一个错误

| 现象 | 原因 | 怎么办 |
| :--- | :--- | :--- |
| `INVALID_TRANSITION` | 状态图是 `planned → ready → active → done`，不能跳 | 新建时想直接进行中，用 `work-create --status active` 设定出生状态 |
| 写入被拒绝 | `--expected-version` 用的是旧值 | 重读 `status` 再立刻写 |
| 读取报链损坏 | 跑的可能不是你以为的那份引擎副本 | 工作树里的和已安装的常常不同版本，先确认你调用的是哪一份 |
| 知识读取被拒 | 任何链写入都会让知识读取判定为落后 | 活跃工作区里带 `--allow-trailing` 是常态，不是故障 |
