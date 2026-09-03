# 判定基準とゲート

[简体中文](Criteria-and-Gates) · [English](Criteria-and-Gates-en) · 日本語 · [한국어](Criteria-and-Gates-ko) · [Français](Criteria-and-Gates-fr)

3 つの階層があり、管轄が異なります。

| 階層 | 何か | 数 |
| :--- | :--- | ---: |
| 判定基準 | `verification-map.yaml` の項目。各項目が観測可能なリーズンコードに結び付く | 122 |
| P1 ゲート | `pnpm verify:p1` が順に実行するチェック | 24 |
| 受理ゲート群 | 作業が `done` に到達するために依拠するゲート | 9 |

## 122 件の判定基準

| カテゴリ | 件数 | 管轄 |
| :--- | ---: | :--- |
| `framework-hygiene` | 20 | リポジトリ自身の秩序：許可リスト、フォーマット、履歴、依存 |
| `inertness-proof` | 13 | ホストアダプターが承認前に本当に何もしないこと |
| `runtime-capability` | 89 | エンジンが実際にできること |

各判定基準は `command`、`expectedReasonCode`、`fixturePaths`、`fixtureDigest`、そして**レッドレッグ**を持ちます。

レッドレッグは「どの変更でこの判定基準がレッドになるか」を明示し、その失敗は実際に観測されています。**122 件すべてが持っています。** レッドにできない判定基準は何も証明しません。それは判定基準が無いのと同じです。

判定基準の `fixtureDigest` は、それが依存するファイル群の集約ダイジェストです。依存ファイルが変われば digest が合わなくなり、`VERIFICATION_MAP_DIGEST_MISMATCH` がレッドになります。これが「適用範囲を変えたら証明し直さねばならない」の機械実装です。

## 24 の P1 ゲート

`pnpm verify:p1` は順に実行します：

```
format-check  lint  typecheck  build  test  portal  test-trust
archive  sbom  licenses  vulnerabilities  source
no-sibling-dependency  lifecycle  offline  governance
workspace  privacy  roots  ci  verification-map  history  budget  links
```

想定外があればそこで止まり、先へは進みません。

## 9 つの受理ゲート群

作業が `done` に到達するための基準は、この 9 つです：

| 群 | コマンド | リポジトリ |
| :--- | :--- | :--- |
| `engine-suite` | `pnpm test` | workflow |
| `engine-p1` | `pnpm verify:p1` | workflow |
| `engine-guards` | `pnpm guard-check` | workflow |
| `engine-release` | `node scripts/push-gate.mjs` | workflow |
| `helper-suite` | `pnpm test` | helper |
| `helper-release` | `pnpm push-gate` | helper |
| `platform-layout` | `platform-doctor` | プラットフォームコンテナ |
| `chain-validate` | 各パーティションの `validate` | チェーンコンテナ |
| `product-gates` | `pnpm verify` | プロダクトリポジトリ |

最初の 4 つには包含関係があります：`engine-release` は内部で `engine-p1`、`engine-guards`、`verify:p8` を実行し、`engine-p1` は内部で `engine-suite` を実行します。順に全部走らせると重複します。包含関係は `scripts/policy/gate-containment.json` に、コメントではなく機械可読な宣言として書かれています。

> [!NOTE]
> 「ゲートが通った」とは、この 9 つの名前付き群のことであり、作者がたまたま気にしたテストのことではありません。あるクロスリポジトリの変更で、あるリポジトリ自身の `verify` が丸 1 日レッドのままだったことがあります。原因はまさに、作者が見ていたゲートだけを走らせたことでした。

## ガード

```sh
pnpm guard-check
```

登録済みの 61 のガードを 1 つずつソースから削除または破壊し、そのガードを覆うテストがレッドになることを要求します。61 件すべてがレッドになって、この回はパスです。

> [!CAUTION]
> `guard-check` は実際に作業ツリーを変更します。排他的な操作として扱ってください：他のゲートと並行して走らせない、実行中にファイルを編集したり `git checkout` したりしない。さもなければ得られる結果は偽です。

## 各数字の出どころ

これらのページの数字は引き継がず、実測します。それを出すコマンド：

| 数字 | 出どころ |
| :--- | :--- |
| P1 ゲート数 | `scripts/p1-sequence.mjs` の `P1_TASKS.length` |
| 判定基準数と内訳 | `verification-map.yaml` の `claims` を `category` で分類 |
| ガード数 | `scripts/policy/guard-registry.json` |
| テストファイル数 | `git ls-files 'tests/*.test.mjs'` |
| CLI 動詞数 | `node scripts/tcrn-workflow.mjs commands` |
| ランタイム依存数 | `package.json` の `dependencies` と `optionalDependencies` |

## ゲートの所要時間

9 群を順に全部走らせると約 31 分。包含関係を使って上位 4 ゲートだけを走らせると約 17〜20 分です。

同一マシン上の同一コミットに対する繰り返し計測は、最短 490 秒、最長 653 秒、差は 163 秒でした。**単一の壁時計値では性能変化を判断できません。** 比較には同一実行内のフェーズ別計時を使ってください。
