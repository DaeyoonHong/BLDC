# P4 단계 명세 — 개루프 첫 회전

| 항목 | 내용 |
|---|---|
| 문서 ID | SPEC-P4 |
| 버전 | 0.1 (초안) |
| 기준 SRS | SRS-BLDC-FOC v0.1 |
| 브랜치 | `phase/p4` |
| 상태 | 검토 대기 |
| 완료 조건 | `verification.md`의 SYS-ID 50개(요구사항 44 + 제약 6)와 AT-P4-01~16이 모두 통과, 증거 연결 → main 병합, `p4-done` 태그 |

---

## 1. 목표

센서 없이 3상 PWM만으로 GM2804를 지정 속도로 돌린다. 제어 모드는 `velocity_openloop` + `voltage`다.

이 단계가 끝나면 다음이 갖춰진다.
- 하드웨어와 독립된 고정소수점 제어 코어, 그리고 이를 확인하는 호스트 정답 모델
- HAL 경계(ops 4종)와 그중 PWM·EN·시간 구현
- SCHED_FIFO kthread 제어 루프, 운용 상태, 기본 보호 기능
- 표준 커널에서 측정한 루프 주기·지터 기준값 (PREEMPT_RT 비교 실험의 기준)

## 2. 범위 — SRS 요구사항

SRS 6절에서 P4에 할당된 요구사항과 공통(ALL) 요구사항이다. 문장은 SRS를 본다.

| 영역 | SYS-ID |
|---|---|
| 제약 | CON-001 ~ CON-006 (CON-007은 P5부터 해당) |
| HAL | HAL-001, 002, 003 (ALL) · HAL-004, 005 |
| PWM | PWM-001 ~ 006 |
| 제어 | CTL-001 (ALL) · CTL-003, CTL-006 (SinePWM만), CTL-007, CTL-010 |
| 운용 상태 | STATE-001 (ALL) · STATE-002, 003 |
| 사용자 인터페이스 | IF-001, 002, 003, 004, 006 |
| 안전·보호 | SAFE-001, 004, 005, 006 |
| 성능·타이밍 | PERF-001 ~ 006 |
| 수치 정확도 | NUM-001 ~ 004 |
| 검증 가능성 | VER-001, 002, 003 (VER-003은 ALL) |
| 유지보수성 | MAINT-001 · MAINT-003, 004 (ALL) |

합계: 기능·비기능 요구사항 44개, 제약 6개.

### 2.1 P4에서의 해석

센서와 ADC가 없으므로 일부 요구사항은 P4에서 범위가 좁아진다. 해당 부분은 다음 단계에서 다시 검증한다.

| SYS-ID | P4에서 검증하는 범위 | 나머지 |
|---|---|---|
| HAL-002 | 8개 함수 모두 인터페이스로 정의. 구현은 PWM 설정, duty 쓰기, EN, 경과 시간, 지연 | 각도 읽기 → P5, ADC → P6 |
| CTL-001 | 개루프에서는 move가 목표 속도로 전기각을 적분하고, `current_sp` = 전압 한계(V)를 loopFOC에 넘긴다 | 폐루프 경로 → P5 |
| CTL-006 | SinePWM | SVPWM → P5 |
| STATE-001 | DISABLED, RUNNING, FAULT 전이. ALIGNING은 상태로만 정의하고 진입 경로 없음 | ALIGNING → P5 |
| IF-003 | 운용 상태, 고장 원인, 개루프 전기각, 목표 속도, `current_sp`, 3상 duty | 측정 기계각·속도 → P5, Id/Iq → P6 |
| PERF-004 | 연산 구간과 PWM 쓰기 구간 | SPI → P5, ADC → P6 |

## 3. 인수 시험

| AT | 시험 | 합격 기준 | 방법 | 검증하는 SYS-ID |
|---|---|---|---|---|
| AT-P4-01 | 호스트 빌드·단위 시험 | 제어 코어가 스텁 HAL과 함께 호스트에서 빌드되고 단위 시험이 모두 통과 | T | HAL-004, VER-002 |
| AT-P4-02 | 정답 모델 비교 | 전기각 0–2π, 전압 0–한계를 훑을 때 sin LUT, 역Park, SinePWM duty, 개루프 각도 적분의 결과가 float 정답 모델 대비 TBD-10 이내 | T | NUM-002, VER-001, CTL-006 |
| AT-P4-03 | 포화 처리 | 범위 밖 입력(전압 > 한계, 음수, 최대값)에서 duty가 0–100 %로 포화되고 랩어라운드 없음 | T | NUM-003, PWM-004, CTL-007 |
| AT-P4-04 | float 미사용·경고 없는 빌드 | 대상 커널 트리로 빌드 시 경고 0개. `.ko`에 soft-float 헬퍼(`__aeabi_f*`, `__aeabi_d*`) 심볼과 VFP 명령 없음 | T, I | CON-003, MAINT-004 |
| AT-P4-05 | PWM 주파수 | 3채널 모두 주파수가 TBD-1 (허용 ±1 %) | T (스코프) | PWM-001 |
| AT-P4-06 | 3상 동기 | 같은 duty에서 3채널 상승 에지 차이가 TBD-2 이하 | T (스코프) | PWM-002 |
| AT-P4-07 | duty 갱신 시점 | 3채널 duty를 한 번에 바꿀 때, 바뀐 값이 세 채널 모두 같은 PWM 주기에 나타남 (1000회 반복 중 어긋남 0회) | T (스코프 트리거) | PWM-003 |
| AT-P4-08 | EN과 종료 경로 | 로드 직후 EN 꺼짐·상태 DISABLED / 명령으로 켜고 끔 / RUNNING 중 `rmmod` 시 EN 꺼짐·duty 0 / 로드·언로드 100회 반복 중 오류 없음 | T | PWM-005, PWM-006, STATE-002, SAFE-005 |
| AT-P4-09 | 개루프 회전 | 센서·ADC 없이 모듈이 로드되고, 목표 속도 지정 시 상전압 기본파 주파수 = 목표 기계 속도 × pp (±2 %), 모터가 끊김 없이 회전 | T, D | CTL-003, HAL-005 |
| AT-P4-10 | 전압 한계 | 전압 한계를 넘는 명령에서 출력 진폭이 한계 이하, Vdc 설정값을 바꾸면 선형 한계(Vdc/2)가 따라 바뀜 | T | CTL-007, CTL-010, SAFE-001 |
| AT-P4-11 | 사용자 인터페이스 | IF-001 명령과 IF-002 파라미터를 모두 읽고 쓸 수 있고, IF-003 상태를 읽을 수 있으며, 범위 밖 값은 오류와 함께 거부되고 기존 값이 유지됨 | T | IF-001, IF-002, IF-003, IF-006 |
| AT-P4-12 | 루프 타이밍 실측 | 개루프 운전 10분 동안 주기 통계와 구간별 실행 시간을 수집해 `docs/results/P4/`에 기록. 평균 주기가 목표 ±1 %, 1회 실행 시간 합계 < 목표 주기, 제어 스레드가 SCHED_FIFO | T | IF-004, PERF-001, PERF-003, PERF-004, PERF-005 |
| AT-P4-13 | 주기 초과 보호 | 루프에 인위적 지연을 넣어 TBD-9회 연속 주기 초과 시 FAULT 전환, EN 꺼짐, 원인·시각이 로그와 IF에 남음. 해제 전에는 활성화 명령이 거부되고, 해제 후 DISABLED | T | SAFE-004, SAFE-006, STATE-003 |
| AT-P4-14 | 설계 검사 | 아래 검사 목록을 모두 만족 (4절) | I | HAL-001, HAL-002, HAL-003, CTL-001, STATE-001, NUM-001, NUM-004, PERF-006, MAINT-001, MAINT-003, CON-001, CON-002, CON-004, CON-005 |
| AT-P4-15 | 최고 속도 분석 | 확정된 루프 주기와 pp = 7로 지원 최고 속도를 계산해 `design.md`에 명시. AT-P4-09에서 그 속도까지 회전 확인 | A, D | PERF-002 |
| AT-P4-16 | 빌드·배포 경로 | Docker 컨테이너에서 빌드한 `.ko`가 BBB(6.12.28-bone25)에서 `insmod` 됨 | D | CON-006 |

VER-003은 단계 완료 시 `verification.md` 전체를 검사하는 것으로 확인한다.

## 4. 설계 검사 목록 (AT-P4-14)

- [ ] 제어 코어 소스가 커널 서브시스템 헤더(`linux/pwm.h`, `linux/spi/*`, `linux/iio/*`, `linux/gpio/*`)를 include하지 않는다 — HAL-001
- [ ] ops 구조체 4종에 SimpleFOC HW 함수 8개가 모두 대응되고, 각 ops에 sleep 가능 여부가 주석으로 명시되어 있다 — HAL-002, HAL-003
- [ ] 초기화 전용 ops가 probe 경로에서만 호출된다 — HAL-003
- [ ] move와 loopFOC 사이에 `current_sp` 외의 공유 상태가 없다 — CTL-001
- [ ] 상태 4종이 정의되어 있고 전이가 SRS STATE 요구사항과 일치한다 — STATE-001
- [ ] 연산 단계별 Q 포맷과 값 범위가 `design.md`에 표로 있다 — NUM-001
- [ ] sin LUT가 SimpleFOC `_sin`(Q15, 65항목)에서 출발했다 — NUM-004
- [ ] 제어 루프 경로에 `kmalloc`/`vmalloc` 등 할당이 없다 — PERF-006
- [ ] PWM 채널과 EN GPIO가 Device Tree에서 오고 코드에 핀 번호가 없다 — MAINT-001
- [ ] 이식한 함수마다 원본 SimpleFOC 함수 이름이 주석에 있고 MIT 고지가 있다 — MAINT-003, CON-001
- [ ] 6PWM·dead time 코드가 없다 — CON-002
- [ ] 제어 루프가 kthread에서 돌고 hrtimer 콜백·IRQ에서 sleep 가능 API를 부르지 않는다 — CON-004
- [ ] 사용하는 커널 API가 표준 서브시스템뿐이다(PRU 없음) — CON-005

## 5. 이번 단계에서 정할 값

각 항목은 `docs/specs/decisions/`에 ADR로 결정한다. ADR이 채택되면 위 합격 기준의 TBD를 그 값으로 읽는다.

| TBD | 항목 | 필요한 AT | 비고 |
|---|---|---|---|
| TBD-1 | PWM 주파수 | AT-P4-05 | |
| TBD-2 | 3상 위상 어긋남 허용치 | AT-P4-06 | eHRPWM TBCLK 동기화 조사 결과에 따름 |
| TBD-4 | loopFOC 주기 — **잠정값** | AT-P4-09, 12, 15 | 최종값은 AT-P4-12 실측 후. P4는 잠정값으로 진행 |
| TBD-5 | 기본 변조 방식 | — | P4는 SinePWM만 구현. ADR은 P5 이후 기본값까지 정함 |
| TBD-7 | 전압 한계 최대값 (Vdc 포함) | AT-P4-10 | 전원 장치 결정 필요 |
| TBD-9 | 주기 초과 허용 연속 횟수 | AT-P4-13 | 엔코더 실패 횟수는 P5에서 |
| TBD-10 | 고정소수점 vs float 허용 오차 | AT-P4-02 | 연산 단계별로 |
| TBD-11 | 호스트 정답 모델 구성 방법 | AT-P4-01, 02 | |

설계에서 정할 항목(요구사항 아님): O3 duty 단위(0–1 실수 대신 eHRPWM 카운트를 쓸지) → `design.md`.

## 6. 기술 확인 (설계 전)

| 항목 | 영향 |
|---|---|
| eHRPWM 3개 모듈 간 3상 동기화 방법 (TBCLK sync) | PWM-002, TBD-2 |
| `pwm-tiehrpwm`의 `pwm_apply_atomic()` 지원 여부 | PWM-003, PERF-004, O3 |
| PWM 3채널·EN GPIO 핀먹스가 기존 SPI0 오버레이와 겹치지 않는지 | MAINT-001 (MAINT-002는 P6에서 최종 확인) |

## 7. 범위 밖

- 엔코더 읽기, 폐루프 속도 제어, 센서 정렬, ALIGNING 진입 → P5
- SVPWM → P5
- 전류 센싱, 전류 루프, 과전류 보호 → P6
- PREEMPT_RT 적용 (P4는 기준값 측정까지만)

## 8. 변경 이력

| 버전 | 날짜 | 내용 |
|---|---|---|
| 0.1 | 2026-12-16 | 초안 |
