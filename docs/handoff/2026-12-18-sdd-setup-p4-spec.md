# 2026-12-18 SDD 체계 구축과 P4 명세 초안

| 항목 | 내용 |
|---|---|
| 날짜 | 2026-12-18 (2026-12-16 ~ 12-18 작업 포함) |
| 브랜치 | `phase/p4` (공통 문서는 `main`) |
| 관련 | P4 tasks.md T1–T3 준비, SRS v0.1, SPEC-P4 v0.1 |
| 마지막 커밋 | `main` `5252e32` [spec] inbox(docs/inbox) 작업공간과 규칙 추가 / `phase/p4` `38cf800` Merge branch 'main' into phase/p4 |

## 1. 목표

SimpleFOC 분석 결과를 SDD용 시스템 요구사양서와 개발 규칙으로 정리하고, P4 단계 명세 초안과 결정 대기 항목을 마련한다.

## 2. 완료한 것

이 기간에 작성한 것은 모두 문서다. 코드 변경, 빌드, 시험은 없다.

| 파일 | 함수·항목 | 내용 | 확인 방법 |
|---|---|---|---|
| `docs/specs/SRS.md` | SRS v0.1 | 요구사항 73개(13개 영역)와 제약 7개, 단계 할당(P4/P5/P6), 추적성, TBD-1~11 | `981f697` (main) |
| `docs/process.md` | 1–5절 | 브랜치 규칙, 명세서 구조·ID 규칙, 작업일지, inbox, 변경 이력 | `981f697`, `3c8cfa7`, `5252e32` (main) |
| `CLAUDE.md` | 규칙 요약 | Claude 세션이 따를 규칙과 기술 제약 | 위 세 커밋 (main) |
| `docs/specs/decisions/TEMPLATE.md` | ADR 양식 | | `981f697` (main) |
| `docs/handoff/README.md`, `TEMPLATE.md` | 작업일지 규칙·양식 | | `3c8cfa7` (main) |
| `docs/inbox/README.md` | inbox 규칙 | | `5252e32` (main) |
| `README.md` | v8 | PWM 드라이버에서 Dead time 삭제, EN 핀 제어 추가, 3PWM/6PWM 노트 | `85eda54` (main) |
| `.claude/settings.json` | `permissions.defaultMode` | `plan` | `85eda54` (main), `jq`로 값 확인 |
| `docs/specs/phases/P4/spec.md` | SPEC-P4 v0.1 | 범위(요구사항 44 + 제약 6), P4 해석, AT-P4-01~16, 설계 검사 13항목, TBD 8개, 기술 확인 3건 | `42bcac2` (phase/p4) |
| `docs/specs/phases/P4/design.md` | 목차 | 내용 없음 | `42bcac2` |
| `docs/specs/phases/P4/tasks.md` | T1–T10 | 모두 "대기" | `42bcac2` |
| `docs/specs/phases/P4/verification.md` | AT 16행, SYS-ID 50행 | 모두 "미검증" | `42bcac2` |
| `docs/inbox/2026-12-18-review-p4-decisions.md` | Q01–Q20, C01–C03 | P4 결정·검토 항목 모음. 결정 칸 비어 있음 | 작업 트리에 있음, **커밋 안 됨** |
| 브랜치 | `main`, `phase/p4` | 두 브랜치 모두 `origin`에 푸시됨 | `git branch -vv`에서 `[origin/...]` 일치 확인 |

## 3. 남은 것

1. inbox `2026-12-18-review-p4-decisions.md`의 결정 칸 채우기 (사용자). 선행 관계는 그 파일 0절 표에 있음
2. 기술 확인 C01–C03 수행: eHRPWM 동기화·`pwm_apply_atomic()` 지원, BBB 핀맵 충돌, GM2804 정격
3. 결정에 따라 ADR 작성 (tasks.md T1) → SRS 8.1절 TBD 표 갱신 (main)
4. Q11·Q14·Q20처럼 SRS를 바꾸는 결정이 나오면 main에서 SRS 수정 후 `phase/p4`로 병합
5. `design.md` 작성 (T3)
6. inbox 파일 커밋 여부 결정

## 4. 시도했지만 실패한 방법과 이유

없음.

## 5. 결정 사항과 근거

| 결정 | 근거 |
|---|---|
| 단계 브랜치는 한 번에 하나만, `pN-done` 태그 후 다음 단계를 main에서 생성 | P5·P6 코드는 이전 단계 코드 위에 쌓임 |
| SRS와 process.md는 main에서만 수정, 단계 브랜치는 main을 병합해 가져옴 | 단계 브랜치끼리 명세가 어긋나지 않게 하기 위함 |
| 명세 구조: SRS → ADR → 단계별 spec/design/tasks/verification. 단계 명세는 SYS-ID만 인용 | 요구사항 원본을 하나로 유지 |
| 시각 자료(HTML)는 저장소에서 관리하지 않음 | 사용자 결정. 게시한 아티팩트(https://claude.ai/artifact/HnSPXDBnfuBCk8Wc9LUuzK)는 claude.ai에만 있음 |
| 작업일지는 `docs/handoff/`, 리뷰·결정 질문은 `docs/inbox/` | 사용자 결정 |
| README v8 변경은 브랜치 분리 전 작업이라 main에 커밋 | process.md 1.2절 3항 |
| 개루프 P4에서 `current_sp` = 전압 한계(V)로 해석 (inbox Q17, 최종 결정 대기) | SimpleFOC `FOCMotor.cpp:405–406`(`velocityOpenloop`이 voltage 모드에서 `voltage_limit` 반환), `:760`(`current_sp`에 대입) 확인 |

참고로 확인한 사실:
- SimpleFOC 기본 전원 전압 `DEF_POWER_SUPPLY 12.0f` (`common/defaults.h:4`), `voltage_limit` 기본값도 전원 전압 (`FOCMotor.cpp:12`), 정렬 전압 `DEF_VOLTAGE_SENSOR_ALIGN 3.0f` (`defaults.h:46`)
- SimpleFOC 기본 PWM 주파수 25 kHz (`stm32_mcu.h:35`, `esp32_driver_mcpwm.h:59`, `teensy_mcu.h:8`)
- `kernel/drivers/spi/SPI0.dtbo`가 `git status`에 `M`으로 보였으나 내용 차이는 없었음 (`git diff` 결과 없음)

## 6. 다음 세션에서 먼저 실행할 명령

이 기간에 빌드·시험 명령은 실행하지 않았다. 아래는 상태 확인용으로 실제로 실행한 명령이다.

```bash
cd /Users/DaeyoonHong/git/03_BLDC/00_BLDC
git switch phase/p4
git status --short
git log --oneline --graph -8 --all
```
