# 2026-12-20 BSW/ASW 영역 구분과 명세 반영

| 항목 | 내용 |
|---|---|
| 날짜 | 2026-12-20 |
| 브랜치 | `main`, `phase/p4` |
| 관련 | SRS v0.3, SPEC-P4 v0.3, SYS-STATE-005, SYS-SAFE-002~008, AT-P4-08·13·14, T8·T11, ADR-0002 |
| 마지막 커밋 | `ae963fc` Merge branch 'main' into phase/p4 (이 작업일지 커밋 전) |

## 1. 목표

명세를 공통 / ASW / BSW 영역으로 나누고, 그 결정을 SRS와 P4 단계 명세에 반영한다.

## 2. 완료한 것

| 파일 | 함수·항목 | 내용 | 확인 방법 |
|---|---|---|---|
| `docs/inbox/2026-12-20-question-bsw-asw-split.md` | Q01–Q04 | 검토·결정 후 반영하고 삭제 (`1e52b7c`에서 추가, `b4753ea`에서 삭제) | git 이력 |
| `docs/specs/SRS.md` v0.3 | 1.3절, 1.4절, 2.1절 | 용어 ASW·BSW·공통 추가, 영역 표기 규칙, 구성도에 ASW/BSW 표기 | `1e52b7c` diff |
| `docs/specs/SRS.md` v0.3 | 4·5절 | 공통 / ASW / BSW 하위 절로 재배치. 요구사항 ID와 문장은 유지 (SYS-ID 행 81 → 84, 증가분은 신규 3개) | 재배치 스크립트에서 기존 ID 74개 누락 없음 확인, `grep -c '^\| SYS-'` |
| `docs/specs/SRS.md` v0.3 | SAFE-002·003·004·006 | 판단만 남기고 출력 차단·로그 부분 분리 | `1e52b7c` diff |
| `docs/specs/SRS.md` v0.3 | STATE-005, SAFE-007, SAFE-008 | 신규 (BSW): 상태에 따른 EN·duty 제어, 주기 초과·루프 정지 감지, 고장 로그 | `1e52b7c` diff |
| `docs/specs/SRS.md` v0.3 | 6절, 8.2절, 9절 | 할당표·확인 항목에 신규 ID 반영, 변경 이력 0.3 | `1e52b7c` diff |
| `docs/process.md` | 2.2절, 2.3절 | 영역 구분 규칙, 코드 구조(`asw/`, `include/`, `bsw/kernel/`, `host/`) 추가. 이후 절 번호 2.4–2.7로 변경 | `1e52b7c` diff |
| `docs/specs/phases/P4/spec.md` v0.3 | 2–4절 | 범위·인수 시험·설계 검사를 공통/ASW/BSW 절로 구분. SYS-ID 53개(요구사항 47 + 제약 6) | `b4753ea` diff |
| `docs/specs/phases/P4/spec.md` v0.3 | AT-P4-08, AT-P4-13 | AT-08에 STATE-005 추가. AT-13에 루프 정지 감지 시험과 SAFE-007·008, STATE-005 추가 | `b4753ea` diff |
| `docs/specs/phases/P4/tasks.md` | T6·T8·T11 | 영역별 절, T11(`p4/state-logic`, ASW 상태·고장 판단) 추가, T8 선행을 T7·T11로 변경 | `b4753ea` diff |
| `docs/specs/phases/P4/verification.md` | 1·2절 | 영역별 절, STATE-005·SAFE-007·SAFE-008 행 추가 | `b4753ea` diff, "미검증" 행 수 확인 |
| `docs/specs/decisions/ADR-0002-pwm-phase-skew.md` | 배경 | design.md 절 번호 참조만 수정 (결정 내용 변경 없음) | `b4753ea` diff |
| `docs/process.md`, `docs/images/README.md` | 2.1절, 2.7절 | 명세 그림 폴더 `docs/images/` 추가. 학습용 시각 자료(퀴즈·설명용 HTML)와 명세 그림(SVG) 구분 | `f49bd1e` diff |
| `CLAUDE.md` | 답변 방식, 규칙 | md 수정 시 답변에 링크 포함, 시각 자료 규칙 구분 | `f49bd1e` diff |

## 3. 남은 것

1. 신규 요구사항 STATE-005, SAFE-007, SAFE-008 문구 검토 (SAFE-007의 루프 정지 감지 방식은 미정)
2. 보류 항목: Q09(TBD-7 전압 한계, 모터 저항 측정 후), Q14(개루프 연속 운전 보호, 온도 관찰 후) — `docs/inbox/2026-12-19-question-p4-pending.md`
3. `design.md` 작업은 이 작업일지와 커밋에 포함하지 않음 (작업 트리에 남아 있음)

## 4. 시도했지만 실패한 방법과 이유

| 시도 | 결과 | 이유 |
|---|---|---|
| SRS 재배치 스크립트 1차 실행 | `AssertionError: SYS-CON-001`, 파일 변경 없음 | 제약(SYS-CON) 행까지 4·5절 검사 대상에 포함함. 제외 후 재실행해 통과 |

## 5. 결정 사항과 근거

| 결정 | 근거 |
|---|---|
| ASW/BSW 경계 = HAL 경계 (SYS-HAL-001) | 이미 정의된 경계를 재사용 |
| 코드 폴더: `asw/`, `include/`, `bsw/kernel/`, `host/` (Q01) | ASW는 커널에서 실행되지만 호스트에서도 빌드하므로 `kernel/` 밖에 둠 |
| 명세 영역은 절로 구분, ID 유지 (Q02 (B)) | 사용자 결정. ID를 영역별로 다시 매기는 안은 검토 후 유지하기로 함 |
| 판단·실행이 섞인 요구사항은 분리 (Q03 (b)) | 사용자 결정. SAFE-002·003·004·006 분리, STATE-005·SAFE-007·008 신설 |
| ioctl·kthread는 BSW (Q04) | 사용자 결정 |
| 학습용 시각 자료는 저장소 밖, 명세 그림은 `docs/images/`에 SVG | 사용자 결정 |

## 6. 다음 세션에서 먼저 실행할 명령

없음 (명세 작업만 함, 빌드·시험 실행 없음).
