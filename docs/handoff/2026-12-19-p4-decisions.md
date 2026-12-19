# 2026-12-19 P4 결정 검토와 명세 반영

| 항목 | 내용 |
|---|---|
| 날짜 | 2026-12-19 (2026-12-18 저녁 작업 포함) |
| 브랜치 | `phase/p4` (SRS·CLAUDE.md는 `main`) |
| 관련 | tasks.md T1·T2, SRS v0.2, SPEC-P4 v0.2, ADR-0001~0008 |
| 마지막 커밋 | `main` `9191d82` [spec] SRS v0.2: P4 결정 반영 / `phase/p4` `ee3beae` [spec] P4 결정 반영: ADR-0001~0008, SPEC-P4 v0.2 |

## 1. 목표

P4 검토·결정 항목(Q01–Q21, C01–C03)을 정하고, 결과를 SRS·ADR·P4 명세에 반영한다.

## 2. 완료한 것

코드 변경, 빌드, 시험은 없다. 문서와 하드웨어 확인만 했다.

| 파일 | 함수·항목 | 내용 | 확인 방법 |
|---|---|---|---|
| `docs/specs/SRS.md` | v0.2 | PWM-002·003 완화, PERF-001 기본값으로, PERF-002 폐기, PERF-007 추가, 8.1절 TBD 상태, 8.2절 확인 결과 | `9191d82` (main) |
| `docs/specs/decisions/ADR-0001~0008` | 8개 | PWM 25 kHz, 위상 어긋남 1주기, loopFOC 1 kHz·주기별 시험, SinePWM→SVPWM, 주기 초과 5회, duty 오차 1카운트, 호스트 모델 (a), 표준 PWM API | `ee3beae` |
| `docs/specs/phases/P4/spec.md` | v0.2 | AT-P4-06·07·09·12 수정, AT-P4-15 폐기, 설계 검사 1개 추가, TBD 결정값, 기술 확인 결과 | `ee3beae` |
| `docs/specs/phases/P4/design.md` | 4·6·8절 | 핀 배정·전원, 동기·갱신 방식, duty 단위, ioctl, 최고 속도 폐기 | `ee3beae` |
| `docs/specs/phases/P4/tasks.md` | T1, T2 | 완료로 변경 | `ee3beae` |
| `docs/specs/phases/P4/verification.md` | AT-P4-15, PERF-002·007 | 폐기 표시, PERF-007 행 추가 | `ee3beae` |
| `docs/inbox/2026-12-19-question-p4-pending.md` | Q09, Q14 | 보류 항목만 남김. 이전 검토 파일은 삭제 | `ee3beae` |
| `CLAUDE.md` | 답변 방식 | 간결하게, 주제 유지, 한 번에 한 가지 | `b37c673` (main) |
| BBB 핀 확인 | pinmux-pins | pin 8, 9, 16, 18, 19 `(MUX UNCLAIMED) (GPIO UNCLAIMED)`, pin 84–87 `48030000.spi` | BBB에서 `sudo grep ... pinmux-pins` 출력 (사용자 실행) |
| 커널 소스 확인 | `pwm-tiehrpwm.c`, `core.c`, `pwm.h`, `am33xx-clocks.dtsi` (v6.12) | `chip->atomic` 없음, 동기화 레지스터 미사용, TBCLK 모듈별 클럭, 다채널 API 없음 | raw.githubusercontent.com의 v6.12 소스 열람 |
| DRV8313 데이터시트 | SLVSBA5D 전기적 특성 | V_IH 2.2–5.25 V, V_IL ≤ 0.7 V, 풀다운 100 kΩ, nFAULT 오픈 드레인 | TI PDF에서 텍스트 추출 |

## 3. 남은 것

1. 모터 두 선 사이 저항 측정 → Q09(TBD-7) 결정 → ADR 추가
2. `design.md` 나머지(1·2·3·5·7절, Device Tree 오버레이) 작성 (T3)
3. 개발 중 모터 온도 관찰 → Q14 결정
4. 핀먹스 MODE 번호를 BBB 문서 원문으로 재확인 (오버레이 작성 시)
5. AT-P4-12에서 3채널 PWM 갱신 소요 시간 실측 (C01-3)

## 4. 시도했지만 실패한 방법과 이유

| 시도 | 결과 | 이유 |
|---|---|---|
| `ssh debian@192.168.6.1`로 BBB 접속 | `Operation timed out` | BBB 주소가 아님. 사용자 로그에서 BBB는 `192.168.7.2` (README 236행 주소와 다름, 확인 필요) |
| AM335x TRM(spruh73q.pdf) 웹 조회 | `maxContentLength size of 10485760 exceeded` | 10 MB 초과. TBCLK 동기화(SYNCI/SYNCO, PWMSS_CTRL)는 TRM으로 미확인 |
| iFlight GM2804 제품 페이지 조회 | HTTP 404, TLS 오류 | 페이지 이동. 사양은 사용자가 제공한 사양표로 확인 |
| `b550d1d` 커밋 시 Q03 결정 기록 | Q03 칸이 비어 커밋됨 | 스크립트의 문자열 길이 계산 오류. `02d4e72`로 보완 |

## 5. 결정 사항과 근거

| 결정 | 근거 |
|---|---|
| Vdc 12 V, PWM P9_14·P9_16·P8_19, EN P9_15 | 사용자 결정. 핀 충돌 없음 확인 (2절) |
| TBD-1, 2, 4, 5, 9, 10, 11 | ADR-0001~0007 |
| 3채널 갱신은 표준 PWM API, PWM-003 완화 | ADR-0008. 사용자 방침 "C01 문제 수용, 알고리즘 구현 우선" |
| 최고 속도 사양 폐기, 단계별 주기 시험 | ADR-0003. 사용자 결정 (학습용, 제어 안정성 중시) |
| 사용자 인터페이스는 ioctl(문자 장치) | 사용자 결정. `design.md` 6절 |
| AT-P4-09에 관측용 엔코더 판정 추가 | 사용자 결정. SPEC-P4 v0.2 |
| TBD-7, 연속 운전 보호는 보류 | 사용자 결정. inbox `2026-12-19-question-p4-pending.md` |

## 6. 다음 세션에서 먼저 실행할 명령

이 기간에 빌드·시험 명령은 실행하지 않았다. 아래는 상태 확인용이다.

```bash
cd /Users/DaeyoonHong/git/03_BLDC/00_BLDC
git switch phase/p4
git status --short
cat docs/inbox/2026-12-19-question-p4-pending.md
```
