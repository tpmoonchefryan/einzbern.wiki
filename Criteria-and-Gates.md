# 判据与门

简体中文 · [English](Criteria-and-Gates-en) · [日本語](Criteria-and-Gates-ja) · [한국어](Criteria-and-Gates-ko) · [Français](Criteria-and-Gates-fr)

三个层次，管的东西不同。

| 层次 | 是什么 | 数量 |
| :--- | :--- | ---: |
| 判据 | `verification-map.yaml` 里的条目，每条绑一个可观测的原因码 | 122 |
| P1 门 | `pnpm verify:p1` 顺序跑的检查 | 24 |
| 验收门组 | 一件工作能落 `done` 所依据的门 | 9 组 |

## 122 条判据

| 类别 | 条数 | 管什么 |
| :--- | ---: | :--- |
| `framework-hygiene` | 20 | 仓库自身的秩序：白名单、格式、历史、依赖 |
| `inertness-proof` | 13 | 宿主适配器在被批准之前确实什么都不做 |
| `runtime-capability` | 89 | 引擎实际做得到的事 |

每条判据带 `command`、`expectedReasonCode`、`fixturePaths`、`fixtureDigest`，以及一条**红腿**。

红腿写明「什么改动会让这条判据变红」，而且那次变红是实测过的。**122 条全部带红腿。** 一条无法变红的判据不能证明任何事——它和没有这条判据是一回事。

判据的 `fixtureDigest` 是它所依赖文件的聚合摘要。依赖的文件改了，摘要就对不上，`VERIFICATION_MAP_DIGEST_MISMATCH` 会红。这是「改了覆盖范围就必须重新证明」的机器实现。

## 24 道 P1 门

`pnpm verify:p1` 依次跑：

```
format-check  lint  typecheck  build  test  portal  test-trust
archive  sbom  licenses  vulnerabilities  source
no-sibling-dependency  lifecycle  offline  governance
workspace  privacy  roots  ci  verification-map  history  budget  links
```

任何一处意外都会停下，不继续往后跑。

## 九组验收门

一件工作要落 `done`，依据的是这九组：

| 组 | 命令 | 仓 |
| :--- | :--- | :--- |
| `engine-suite` | `pnpm test` | workflow |
| `engine-p1` | `pnpm verify:p1` | workflow |
| `engine-guards` | `pnpm guard-check` | workflow |
| `engine-release` | `node scripts/push-gate.mjs` | workflow |
| `helper-suite` | `pnpm test` | helper |
| `helper-release` | `pnpm push-gate` | helper |
| `platform-layout` | `platform-doctor` | 平台容器 |
| `chain-validate` | 每个分区 `validate` | 链容器 |
| `product-gates` | `pnpm verify` | 产品仓 |

前四组之间有包含关系：`engine-release` 内部就跑 `engine-p1`、`engine-guards` 和 `verify:p8`，而 `engine-p1` 内部跑 `engine-suite`。顺序全跑会重复执行；包含关系写在 `scripts/policy/gate-containment.json` 里，是机器可读的声明，不是注释。

> [!NOTE]
> 「门通过了」指的是这九个具名组，不是作者恰好在意的那些测试。曾有一次跨仓改动让某个仓库自己的 `verify` 红了整整一天，原因正是只跑了作者盯着的那道门。

## 守卫

```sh
pnpm guard-check
```

它把 61 个已注册守卫逐个从源码里移除或改坏，要求这个守卫对应的那个测试变红。61 个全部变红，这一轮才通过。

> [!CAUTION]
> `guard-check` 会真的改动工作树。当独占操作对待：不要和别的门并发跑，也不要在它运行期间编辑文件或执行 `git checkout`，否则拿到的是假结果。

## 每个数字的出处

这些页面上的数字不许沿用，必须实测。产出它们的命令：

| 数字 | 出处 |
| :--- | :--- |
| P1 门数 | `scripts/p1-sequence.mjs` 的 `P1_TASKS.length` |
| 判据数与分类 | `verification-map.yaml` 的 `claims`，按 `category` 分组 |
| 守卫数 | `scripts/policy/guard-registry.json` |
| 测试文件数 | `git ls-files 'tests/*.test.mjs'` |
| CLI 动词数 | `node scripts/tcrn-workflow.mjs commands` |
| 运行时依赖数 | `package.json` 的 `dependencies` 与 `optionalDependencies` |

## 门要跑多久

顺序跑完九组约 31 分钟。利用包含关系只跑四条顶层门约 17 到 20 分钟。

同一份提交在同一台机器上的多次实测，最快 490 秒、最慢 653 秒，极差 163 秒。**单次墙钟不足以判断性能变化**，比较要用同一轮进程内的逐段计时。
