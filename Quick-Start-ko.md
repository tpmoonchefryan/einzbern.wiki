# 빠른 시작

[简体中文](Quick-Start) · [English](Quick-Start-en) · [日本語](Quick-Start-ja) · 한국어 · [Français](Quick-Start-fr)

## 툴체인

고정 버전: **Node 24.16.0**, **pnpm 11.3.0**. 의존성 라이프사이클 스크립트는 계속 꺼져 있어, 설치 중에 서드파티 코드가 전혀 실행되지 않습니다.

```sh
pnpm install --offline --frozen-lockfile --ignore-scripts
```

## 프레임워크가 스스로 증명하게 하기

```sh
pnpm verify:p1
```

이 명령 하나가 24개 게이트를 완전 오프라인으로 실행하며, 예상 밖의 일이 있으면 멈춥니다. 첫 실행은 약 3분 걸립니다.

무엇을 증명했는지 보려면 `verification-map.yaml`을 읽으세요. 122개 판정 기준이 각각 관측 가능한 리즌 코드에 묶여 있습니다.

## 빌드하고 명령 목록 뽑기

```sh
pnpm build
node scripts/tcrn-workflow.mjs commands
```

> [!IMPORTANT]
> `commands`는 바이트 안정적인 명령 카탈로그를 출력합니다: 모든 동사, 모든 플래그, 플래그의 값 종류, 그 동사가 쓰기인지 여부, 가용성. 이 출력이 "무엇이 존재하는가"에 대한 유일한 권위이며, 문서가 아닙니다.

## 첫 워크스페이스

```sh
# 생성 및 검증
node scripts/tcrn-workflow.mjs validate --workspace <경로>

# 현재 버전을 읽습니다. 다음 쓰기에 필요합니다
node scripts/tcrn-workflow.mjs status --workspace <경로>

# 작업 레코드 생성
node scripts/tcrn-workflow.mjs work-create \
  --workspace <경로> --expected-version <방금 읽은 버전> \
  --at <시각> --project-id <프로젝트> --external-key <키> \
  --kind Story --status planned --scope "<범위>"
```

`--expected-version`은 예의가 아니라 동시성 제어 그 자체입니다. 누가 먼저 썼다면 여러분의 쓰기는 조용히 덮어쓰는 대신 거부됩니다. 그래서 순서는 언제나 **버전을 읽고 → 곧바로 쓰기**이며, 그 사이에 다른 작업을 끼워 넣지 않습니다.

## 검색

```sh
node scripts/tcrn-workflow.mjs work-list --workspace <경로> --search "<키워드>" --scope-bytes 65536
```

> [!WARNING]
> 큰 체인에 `export`를 쓰지 마세요. 전부 아니면 전무이며, 정규 형식이 1 MiB를 넘으면 거부됩니다(`INPUT_OVERSIZED`). `work-list`, `event-list`, `conference-position-list`, `conference-minutes-list`로 페이징하세요.

## 처음에 자주 겪는 문제

| 증상 | 원인 | 조치 |
| :--- | :--- | :--- |
| `INVALID_TRANSITION` | 상태 그래프는 `planned → ready → active → done`이며 건너뛸 수 없습니다 | 생성 시점부터 진행 중으로 하려면 `work-create --status active`로 출생 상태를 설정하세요 |
| 쓰기가 거부됨 | `--expected-version`이 옛 값입니다 | `status`를 다시 읽고 곧바로 쓰세요 |
| 읽기에서 체인 손상이라고 나옴 | 여러분이 생각한 엔진 사본이 아닐 수 있습니다 | 작업 트리의 사본과 설치된 사본은 별개이며 버전이 다른 경우가 흔합니다. 어느 쪽을 호출했는지 확인하세요 |
| 널리지 읽기가 거부됨 | 체인에 쓰기가 있으면 널리지 읽기는 뒤처진 것으로 판정됩니다 | 활성 워크스페이스에서 `--allow-trailing`을 붙이는 것은 정상 상태이지 고칠 고장이 아닙니다 |
