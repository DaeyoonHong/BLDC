# P4 설계

| 항목 | 내용 |
|---|---|
| 기준 | SPEC-P4 v0.3 |
| 상태 | 작성 중 — 결정된 항목(3.1절, 3.3절)부터 채움 |

영역 구분은 `docs/process.md` 2.2절을 따른다. 1절은 공통, 2절은 ASW, 3절은 BSW다.

## 1. 공통

### 1.1 모듈·소스 구조

폴더 배치는 `docs/process.md` 2.3절을 따른다 (`asw/`, `include/`, `bsw/kernel/`, `host/`).

_작성 예정: `foc.ko` 빌드 구성(asw + bsw/kernel), 호스트 빌드 구성과 HAL 스텁 범위(ADR-0007)._

### 1.2 HAL ops 정의

_작성 예정: `foc_pwm_ops`, `foc_sensor_ops`, `foc_cs_ops`, 시간 함수의 시그니처, sleep 가능 여부, 호출 컨텍스트. SimpleFOC HW 함수 8개와의 대응표._

## 2. ASW 설계

### 2.1 고정소수점 설계

_작성 예정: 연산 단계별 Q 포맷과 값 범위 표 (NUM-001), 포화 규칙 (NUM-003), sin LUT (NUM-004). duty는 Q 포맷 비율(0–1)로 출력한다 (ADR-0008)._

### 2.2 제어 로직

_작성 예정: move/loopFOC 호출 관계, 개루프 각도 적분, SinePWM 변조, 전압 한계 (CTL-001, 003, 006, 007, 010, SAFE-001)._

### 2.3 상태와 고장 판단

_작성 예정: 상태 전이 (STATE-001~003), 주기 초과 보고 누적과 FAULT 판단 (SAFE-004), 고장 원인 기록 (SAFE-006)._

## 3. BSW 설계

### 3.1 PWM 출력

#### 3.1.1 전원과 핀 배정

- 전원 전압 Vdc: 12 V (SYS-CTL-010 기본값)
- PWM 주파수: 25 kHz (ADR-0001)

| 신호 | eHRPWM | BBB 헤더 | pinctrl pin | 핀먹스 모드 |
|---|---|---|---|---|
| IN1 | EHRPWM1A | P9_14 | 18 | MODE6 |
| IN2 | EHRPWM1B | P9_16 | 19 | MODE6 |
| IN3 | EHRPWM2A | P8_19 | 8 | MODE4 |
| EN | GPIO1_16 | P9_15 | 16 | MODE7 |

- 근거: BBB 문서 7장 Table 87·88 (https://docs.beagle.cc/boards/beaglebone/black/ch07.html). MODE 번호는 오버레이 작성 시 원문으로 재확인.
- 2026-12-19 BBB `pinmux-pins`에서 위 네 핀 모두 `(MUX UNCLAIMED) (GPIO UNCLAIMED)`. SPI0(pin 84–87)은 `48030000.spi` 사용 중.
- 제외한 대안: EHRPWM0 P9_21/22(SPI0), P9_29/31(McASP0), EHRPWM1 P8_34/36(HDMI LCD).
- 로직 레벨: BBB 헤더 3.3 V, DRV8313 V_IH 최소 2.2 V → 호환. 입력 내부 풀다운 100 kΩ이라 BBB 부팅 중 EN·IN은 Low.
- 배선 주의: SimpleFOCMini v1.0은 v1.1·v2.3과 헤더 핀 순서가 다르다. v1.0 보드 실크 기준으로 연결.

#### 3.1.2 3상 동기와 갱신 방식

- 모듈 간 위상 정렬을 하지 않는다. EHRPWM1(IN1, IN2)과 EHRPWM2(IN3)의 주기 시작 시점은 0–1주기 어긋날 수 있다 (ADR-0002).
- 제어 kthread에서 채널별로 `pwm_apply_might_sleep()`를 호출한다. 3채널 반영 시점 차이는 최대 1 PWM 주기 (ADR-0008).
- `pwm-tiehrpwm`은 카운터를 위로만 센다(edge-aligned). SimpleFOC STM32의 center-aligned와 다르며, P6 전류 샘플링 시점 설계에 영향.

#### 3.1.3 duty 단위 (O3)

제어 코어는 duty를 Q 포맷 비율(0–1)로 다룬다. HAL PWM 구현이 `pwm_state`의 ns 단위로 변환한다 (ADR-0008).

_작성 예정: Device Tree 오버레이._

### 3.2 제어 스레드와 출력 차단

_작성 예정: kthread 구조·우선순위·주기 유지 방식 (PERF-001, 005), 주기 초과 감지와 루프 정지 감시 (SAFE-007), 상태에 따른 EN·duty 제어 (STATE-005), 종료 경로 (SAFE-005), 고장 로그 (SAFE-008)._

### 3.3 사용자 인터페이스

방식: 문자 장치 + ioctl. (sysfs는 쓰지 않는다.)

_작성 예정: ioctl 명령 목록, 구조체, 단위 변환, 범위 검사._

### 3.4 계측

_작성 예정: 루프 주기 통계와 구간별 실행 시간 수집 방법 (IF-004, PERF-004), 주기별 시험 지원 (PERF-007, ADR-0003)._

## 4. 폐기 항목

- 최고 속도 분석: 폐기 (SRS v0.2에서 SYS-PERF-002 폐기, ADR-0003).
