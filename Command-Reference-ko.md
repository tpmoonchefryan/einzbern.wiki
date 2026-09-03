# 명령 레퍼런스

[简体中文](Command-Reference) · [English](Command-Reference-en) · [日本語](Command-Reference-ja) · 한국어 · [Français](Command-Reference-fr)

> [!IMPORTANT]
> 권위 있는 목록은 이 페이지가 아니라 `commands`의 출력에 있습니다.

```sh
node scripts/tcrn-workflow.mjs commands
```

바이트 안정적인 명령 카탈로그를 출력합니다: 모든 동사, 모든 플래그, 플래그의 값 종류, 그 동사가 쓰기인지 여부, 가용성. 문서는 코드보다 뒤처질 수 있지만 이 카탈로그는 그렇지 않습니다. 문서에서 동사 이름을 보고 플래그를 짐작하는 것은, 한 번도 유효했던 적 없는 명령을 작성하는 표준적인 방법입니다.

개별 동사에 대해서는:

```sh
node scripts/tcrn-workflow.mjs <동사> --help
```

## 규모

137개 동사 중 **65개가 쓰기**, 72개가 읽기 전용입니다. 카탈로그가 각 동사의 `mutates` 여부를 표시합니다.

> [!WARNING]
> 탐색은 읽기 동사로 하고 쓰기 동사로 하지 마세요. 살아 있는 체인에 대고 "무엇을 하는지 돌려보는" 것은 탐색이 아닙니다. 종결적 상태 전이는 되돌아오지 않습니다. 쓰기 동사를 꼭 시험해야 한다면, 임시 워크스페이스를 만들어 시험하고 버리세요.

## 용도별

| 용도 | 동사 계열 | 개수 |
| :--- | :--- | ---: |
| 작업 레코드 | `work-*` (create / list / show / annotate / transition / batch / draft / delete) | 8 |
| 널리지 | `knowledge-*` (create / list / body / promote / retire / rebase / freshness 등) | 16 |
| 컨퍼런스와 결정 게이트 | `conference-*`, `gate-*` | 11 |
| Claude Code 어댑터 | `claude-adapter-*` | 15 |
| 호스트 중립 어댑터 | `adapter-*` | 12 |
| 페르소나와 프로파일 | `persona-*`, `profile-*` | 12 |
| 워크스페이스 마이그레이션과 재배치 | `migration-*`, `relocation-*` | 9 |
| 산출물과 스냅샷 | `artifact-*`, `snapshot-*` | 9 |
| 설정 | `settings-*`, `machine-settings-*`, `storage-*` | 8 |
| 프로젝트 | `project-*` | 4 |
| 모델 플랜 | `model-plan-*` | 5 |
| 호환과 교환 | `compatibility-*`, `exchange-*` | 7 |
| 리스 | `lease-*` | 3 |
| 기타 | `commands`, `init`, `export`, `event-list`, `status`, `validate` 등 | 나머지 |

## 세 가지 규율

**버전을 읽고 곧바로 쓰기.** 모든 쓰기 동사는 `--expected-version`을 받습니다. 버전을 읽고 쓰기를 내보내는 사이에 다른 작업을 끼워 넣지 마세요. 끼워 넣으면 낡은 값에 대고 쓰는 셈이 되어 거부됩니다.

**상태 그래프는 건너뛸 수 없습니다.** 기존 레코드는 `planned → ready → active → done`을 걷습니다. 새 레코드를 진행 중으로 시작하려면 `planned`에서 `active`로 뛰려 하지 말고 `work-create --status active`를 쓰세요. 엔진은 `INVALID_TRANSITION`을 반환합니다.

**큰 체인을 `export`하지 마세요.** 전부 아니면 전무이며, 정규 형식이 1 MiB를 넘으면 거부됩니다(`INPUT_OVERSIZED`). 대신 페이징하세요: `work-list`, `event-list`, `conference-position-list`, `conference-minutes-list`. `event-list`는 각 이벤트의 세 해시를 그대로 반환하므로, 소비자가 페이지 단위로 전체 체인을 다시 유도할 수 있습니다.

## 카탈로그가 담지 않는 것

카탈로그는 플래그와 값 종류를 나열하지만 **적법한 값**은 나열하지 않습니다. 그것은 소스에서 읽어야 합니다. 작업 상태 전이가 한 예입니다: `planned → ready → active → done`은 이미 존재하는 레코드의 경로이고, `work-create --status`는 출생 상태를 직접 설정합니다. 그래서 생성 시점부터 진행 중인 항목은 `ready`나 `active`에서 시작하는 것이지, 거기까지 걸어가는 것이 아닙니다.
