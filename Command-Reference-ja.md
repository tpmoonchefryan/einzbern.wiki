# コマンドリファレンス

[简体中文](Command-Reference) · [English](Command-Reference-en) · 日本語 · [한국어](Command-Reference-ko) · [Français](Command-Reference-fr)

> [!IMPORTANT]
> 権威ある一覧はこのページにはありません。`commands` の出力がそれです。

```sh
node scripts/tcrn-workflow.mjs commands
```

バイト安定なコマンドカタログを出力します：すべての動詞、すべてのフラグ、フラグの値種別、その動詞が書き込みかどうか、可用性。ドキュメントはコードより遅れることがありますが、このカタログは遅れません。ドキュメントで動詞名を見てフラグを推測するのは、一度も有効だったことのないコマンドを書く標準的なやり方です。

個別の動詞について：

```sh
node scripts/tcrn-workflow.mjs <動詞> --help
```

## 規模

137 の動詞のうち、**65 が書き込み**、72 が読み取り専用です。カタログは各動詞の `mutates` を示します。

> [!WARNING]
> 探索は読み取り動詞で行い、書き込み動詞では行わないでください。ライブのチェーンに対して「何をするか試す」のは探索ではありません。終端的な状態遷移は戻りません。書き込み動詞をどうしても試す必要があるなら、使い捨てのワークスペースを作り、終わったら捨ててください。

## 用途別

| 用途 | 動詞ファミリー | 数 |
| :--- | :--- | ---: |
| 作業レコード | `work-*`（create / list / show / annotate / transition / batch / draft / delete） | 8 |
| ナレッジ | `knowledge-*`（create / list / body / promote / retire / rebase / freshness など） | 16 |
| カンファレンスと決定ゲート | `conference-*`、`gate-*` | 11 |
| Claude Code アダプター | `claude-adapter-*` | 15 |
| ホスト中立アダプター | `adapter-*` | 12 |
| ペルソナとプロファイル | `persona-*`、`profile-*` | 12 |
| ワークスペース移行と再配置 | `migration-*`、`relocation-*` | 9 |
| 成果物とスナップショット | `artifact-*`、`snapshot-*` | 9 |
| 設定 | `settings-*`、`machine-settings-*`、`storage-*` | 8 |
| プロジェクト | `project-*` | 4 |
| モデルプラン | `model-plan-*` | 5 |
| 互換性と交換 | `compatibility-*`、`exchange-*` | 7 |
| リース | `lease-*` | 3 |
| その他 | `commands`、`init`、`export`、`event-list`、`status`、`validate` など | 残り |

## 3 つの規律

**バージョンを読む、すぐ書く。** すべての書き込み動詞は `--expected-version` を取ります。バージョンを読んでから書き込みを発行するまでの間に別の操作を挟まないでください。挟めば古い値に対して書くことになり、書き込みは拒否されます。

**ステートグラフは飛ばせません。** 既存のレコードは `planned → ready → active → done` を歩きます。新しいレコードを進行中で始めたいなら、`planned` から `active` へ飛ぼうとするのではなく `work-create --status active` を使ってください。エンジンは `INVALID_TRANSITION` を返します。

**大きなチェーンを `export` しないでください。** オールオアナッシングであり、正規形式が 1 MiB を超えると拒否されます（`INPUT_OVERSIZED`）。代わりにページングしてください：`work-list`、`event-list`、`conference-position-list`、`conference-minutes-list`。`event-list` は各イベントの 3 つのハッシュをそのまま返すので、消費側はページごとにチェーン全体を再導出できます。

## カタログが持たないもの

カタログはフラグとその値種別を列挙しますが、**正当な値**は列挙しません。それはソースから読むしかありません。ワークステータスの遷移がその一例です：`planned → ready → active → done` は既に存在するレコードの経路であり、`work-create --status` は出生状態を直接設定します。したがって、作成時点で進行中の項目は `ready` または `active` から始まるのであって、そこまで歩かされるわけではありません。
