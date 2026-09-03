# クイックスタート

[简体中文](Quick-Start) · [English](Quick-Start-en) · 日本語 · [한국어](Quick-Start-ko) · [Français](Quick-Start-fr)

## ツールチェーン

固定バージョン：**Node 24.16.0**、**pnpm 11.3.0**。依存関係のライフサイクルスクリプトは常にオフなので、インストール中にサードパーティのコードは一切実行されません。

```sh
pnpm install --offline --frozen-lockfile --ignore-scripts
```

## フレームワークに自己証明させる

```sh
pnpm verify:p1
```

このコマンド 1 つで 24 のゲートを完全オフラインで実行し、想定外があればそこで止まります。初回は約 3 分かかります。

何を証明したのかを見るには `verification-map.yaml` を読んでください。122 件の判定基準が、それぞれ観測可能なリーズンコードに結び付いています。

## ビルドしてコマンドを一覧する

```sh
pnpm build
node scripts/tcrn-workflow.mjs commands
```

> [!IMPORTANT]
> `commands` はバイト安定なコマンドカタログを出力します：すべての動詞、すべてのフラグ、フラグの値種別、その動詞が書き込みかどうか、可用性。この出力が「何が存在するか」の唯一の権威であり、ドキュメントではありません。

## 最初のワークスペース

```sh
# 作成と検証
node scripts/tcrn-workflow.mjs validate --workspace <パス>

# 現在のバージョンを読む。次の書き込みで使います
node scripts/tcrn-workflow.mjs status --workspace <パス>

# 作業レコードを作成する
node scripts/tcrn-workflow.mjs work-create \
  --workspace <パス> --expected-version <いま読んだバージョン> \
  --at <時刻> --project-id <プロジェクト> --external-key <キー> \
  --kind Story --status planned --scope "<スコープ>"
```

`--expected-version` は儀礼ではなく、並行制御そのものです。誰かが先に書いていれば、あなたの書き込みはサイレントに上書きするのではなく拒否されます。したがって順序は常に**バージョンを読む → すぐ書く**であり、その間に別の操作を挟んではいけません。

## 検索

```sh
node scripts/tcrn-workflow.mjs work-list --workspace <パス> --search "<キーワード>" --scope-bytes 65536
```

> [!WARNING]
> 大きなチェーンに `export` を使わないでください。オールオアナッシングであり、正規形式が 1 MiB を超えると拒否されます（`INPUT_OVERSIZED`）。`work-list`、`event-list`、`conference-position-list`、`conference-minutes-list` でページングしてください。

## 最初につまずきやすい点

| 症状 | 原因 | 対処 |
| :--- | :--- | :--- |
| `INVALID_TRANSITION` | ステートグラフは `planned → ready → active → done` で、飛ばせません | 作成時点で進行中にしたい場合は `work-create --status active` で出生状態を設定します |
| 書き込みが拒否される | `--expected-version` が古い値のままです | `status` を読み直して、すぐ書いてください |
| 読み取りでチェーン破損と出る | 実行しているエンジンのコピーが想定と違う可能性があります | 作業ツリーのコピーとインストール済みのコピーは別物で、しばしばバージョンが異なります。どちらを呼んだか確認してください |
| ナレッジの読み取りが拒否される | チェーンへの書き込みがあると、ナレッジ読み取りは遅れていると判定されます | アクティブなワークスペースで `--allow-trailing` を付けるのは通常の状態であり、直すべき故障ではありません |
