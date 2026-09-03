# 架构总览

简体中文 · [English](Architecture-en) · [日本語](Architecture-ja) · [한국어](Architecture-ko) · [Français](Architecture-fr)

五层，自下而上。下层冻结，上层默认惰性。

```mermaid
flowchart LR
    subgraph P2["P2 · 冻结的 V1 协议"]
        WM[work-model-v1]
        KM[knowledge-model-v1]
        EX[exchange-v1]
        XT[扩展：依赖 · 会议<br/>指派 · 决策门]
    end
    subgraph P3["P3 · 文件原生引擎"]
        EV[哈希相扣的事件日志]
        LS[单写者租约 + 恢复声明]
        VW[确定性视图]
    end
    subgraph P47["P4-P7 · 能力层"]
        KC[知识核心]
        PF[画像与人格]
        CR[上下文路由]
        CM[兼容模式]
    end
    subgraph P6["P6/P6B · 宿主适配器"]
        CX[Codex 适配器]
        CL[Claude Code 适配器]
    end
    REL[P8 · 可复现发行集]
    P2 --> P3 --> P47 --> P6
    P3 --> REL
    P47 --> REL
```

## 各层在管什么

| 层 | 管什么 | 关键性质 |
| :--- | :--- | :--- |
| **P2 协议** | 工作模型、知识模型、交换格式 | 只增不改。`work-model-v1` 已冻结，每个扩展自行注册，不碰已受理的 schema。 |
| **P3 引擎** | 事件链、租约、视图 | 全部是文件。一个工作区一个写者，竞争者失败关闭后重试。 |
| **P4-P7 能力层** | 知识核心、画像、上下文路由、兼容模式 | 建在引擎之上，不绕过它写文件。 |
| **P6/P6B 宿主** | Claude Code 与 Codex 适配器 | 默认惰性，要显式批准的激活步骤才生效，且可撤销。 |
| **P8 发行** | 可复现产物集 | 由 `pnpm verify:p8` 重建并逐字节比对。 |

## 事件链

工作区的每一次改动都是一条事件，含 `priorHash`、`payloadHash`、`eventHash`。改动历史里的任何一条，后面所有事件的哈希都对不上，重放会拒绝。

链只追加，没有压缩。这带来一个直接后果：**链的规模是有上限的**，见 [已知限制](Known-Limits)。

写入用 CAS：每次写声明它基于哪个版本（`--expected-version`），版本对不上就拒绝。

## 存储形态

事件按字节滚动分段存放为 NDJSON，配边车索引（分段索引、标签索引、时间索引、清单）。读取走快照加尾部重放，不是每次全量重放。

分段上限、快照间隔等是可配置项，不是写死的常量。

## 惰性是默认

> [!IMPORTANT]
> 宿主适配器安装之后什么都不做，直到有人明确批准激活。Codex 还要求逐条批准每一个精确的钩子定义。安装本身从不等于激活。

这一层由 13 条惰性证明判据覆盖，见 [判据与门](Criteria-and-Gates)。

## 只有一条传输面

CLI 是唯一的传输面。`v0.6.0` 加入的 MCP 外观在 `v0.11.18` 撤下，`scripts/tcrn-workflow-mcp.mjs` 已不在树里。任何指向那个文件的指引，描述的是一个不存在的文件。
