# 판정 기준과 게이트

[简体中文](Criteria-and-Gates) · [English](Criteria-and-Gates-en) · [日本語](Criteria-and-Gates-ja) · 한국어 · [Français](Criteria-and-Gates-fr)

세 층위가 있고, 관장하는 것이 다릅니다.

| 층위 | 무엇인가 | 개수 |
| :--- | :--- | ---: |
| 판정 기준 | `verification-map.yaml`의 항목. 각각 관측 가능한 리즌 코드에 묶임 | 122 |
| P1 게이트 | `pnpm verify:p1`이 순서대로 실행하는 검사 | 24 |
| 수리 게이트 그룹 | 작업이 `done`에 도달하기 위해 의거하는 게이트 | 9 |

## 122개 판정 기준

| 분류 | 개수 | 관장 범위 |
| :--- | ---: | :--- |
| `framework-hygiene` | 20 | 리포지토리 자체의 질서: 허용 목록, 포맷, 이력, 의존성 |
| `inertness-proof` | 13 | 호스트 어댑터가 승인 전에 정말로 아무것도 하지 않음 |
| `runtime-capability` | 89 | 엔진이 실제로 하는 일 |

각 기준은 `command`, `expectedReasonCode`, `fixturePaths`, `fixtureDigest`, 그리고 **레드 레그**를 가집니다.

레드 레그는 "어떤 변경이 이 기준을 레드로 만드는가"를 명시하며, 그 실패는 실제로 관측되었습니다. **122개 전부가 가지고 있습니다.** 레드가 될 수 없는 기준은 아무것도 증명하지 못합니다. 그것은 기준이 없는 것과 같습니다.

기준의 `fixtureDigest`는 그것이 의존하는 파일들의 집계 다이제스트입니다. 의존 파일이 바뀌면 다이제스트가 어긋나고 `VERIFICATION_MAP_DIGEST_MISMATCH`가 레드가 됩니다. 이것이 "적용 범위를 바꿨으면 다시 증명해야 한다"의 기계 구현입니다.

## 24개 P1 게이트

`pnpm verify:p1`이 순서대로 실행합니다:

```
format-check  lint  typecheck  build  test  portal  test-trust
archive  sbom  licenses  vulnerabilities  source
no-sibling-dependency  lifecycle  offline  governance
workspace  privacy  roots  ci  verification-map  history  budget  links
```

예상 밖의 일이 있으면 거기서 멈추고 더 나아가지 않습니다.

## 9개 수리 게이트 그룹

작업이 `done`에 도달하는 기준은 이 아홉입니다:

| 그룹 | 명령 | 리포지토리 |
| :--- | :--- | :--- |
| `engine-suite` | `pnpm test` | workflow |
| `engine-p1` | `pnpm verify:p1` | workflow |
| `engine-guards` | `pnpm guard-check` | workflow |
| `engine-release` | `node scripts/push-gate.mjs` | workflow |
| `helper-suite` | `pnpm test` | helper |
| `helper-release` | `pnpm push-gate` | helper |
| `platform-layout` | `platform-doctor` | 플랫폼 컨테이너 |
| `chain-validate` | 파티션별 `validate` | 체인 컨테이너 |
| `product-gates` | `pnpm verify` | 프로덕트 리포지토리 |

앞의 넷은 서로를 포함합니다: `engine-release`는 내부에서 `engine-p1`, `engine-guards`, `verify:p8`을 실행하고, `engine-p1`은 내부에서 `engine-suite`를 실행합니다. 순서대로 전부 돌리면 중복됩니다. 포함 관계는 `scripts/policy/gate-containment.json`에 주석이 아니라 기계 판독 가능한 선언으로 적혀 있습니다.

> [!NOTE]
> "게이트가 통과했다"는 이 아홉 개의 명명된 그룹을 뜻하지, 작성자가 마침 신경 쓴 테스트들을 뜻하지 않습니다. 어떤 크로스 리포지토리 변경에서 한 리포지토리 자신의 `verify`가 꼬박 하루 레드였던 적이 있는데, 원인은 정확히 작성자가 보고 있던 게이트만 돌렸기 때문이었습니다.

## 가드

```sh
pnpm guard-check
```

등록된 61개 가드를 소스에서 하나씩 제거하거나 망가뜨리고, 그 가드를 덮는 테스트가 레드가 되기를 요구합니다. 61개가 전부 레드가 되어야 이번 회차가 통과입니다.

> [!CAUTION]
> `guard-check`는 실제로 작업 트리를 변경합니다. 배타적 작업으로 다루세요: 다른 게이트와 동시에 돌리지 말고, 실행 중에 파일을 편집하거나 `git checkout`을 하지 마세요. 그러지 않으면 얻는 결과는 거짓입니다.

## 모든 수치의 출처

이 페이지들의 수치는 물려받지 않고 실측합니다. 그것을 만드는 명령:

| 수치 | 출처 |
| :--- | :--- |
| P1 게이트 수 | `scripts/p1-sequence.mjs`의 `P1_TASKS.length` |
| 기준 수와 분류 | `verification-map.yaml`의 `claims`를 `category`로 묶음 |
| 가드 수 | `scripts/policy/guard-registry.json` |
| 테스트 파일 수 | `git ls-files 'tests/*.test.mjs'` |
| CLI 동사 수 | `node scripts/tcrn-workflow.mjs commands` |
| 런타임 의존성 수 | `package.json`의 `dependencies`와 `optionalDependencies` |

## 게이트 소요 시간

아홉 그룹을 순서대로 전부 돌리면 약 31분. 포함 관계를 이용해 상위 네 게이트만 돌리면 약 17~20분입니다.

같은 머신에서 같은 커밋을 반복 측정한 결과는 최소 490초, 최대 653초, 차이 163초였습니다. **단일 벽시계 값으로는 성능 변화를 판단할 수 없습니다.** 비교에는 같은 실행 안의 단계별 계측을 쓰세요.
