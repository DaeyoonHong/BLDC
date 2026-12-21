# P4 설계

| 항목 | 내용 |
|---|---|
| 기준 | SPEC-P4 v0.3 |
| 상태 | 작성 중 — 1절 초안, 2·3절 모듈별 기능·인터페이스 초안 |

영역 구분은 `docs/process.md` 2.2절을 따른다. 1절은 공통, 2절은 ASW, 3절은 BSW다.

## 1. 공통

### 1.1 모듈·소스 구조

> 초안 (2026-12-20). 폴더 배치는 `docs/process.md` 2.3절을 따르고, 여기서는 모듈과 파일 단위를 정한다.

#### 1.1.1 소프트웨어 모듈

| 영역 | 모듈 | 역할 | 관련 SYS-ID |
|---|---|---|---|
| ASW | math | Q 포맷 타입·포화 연산, sin/cos LUT (SimpleFOC `_sin` 기반) | NUM-001, 003, 004 |
| ASW | transform | 좌표 변환 4종: 역Park·역Clarke (P4), Clarke·Park (P6) | NUM-002 |
| ASW | modulation | SinePWM 변조(3상 전압 중심 이동, duty 변환·포화), 전압 한계·선형 한계(Vdc/2) 적용, duty를 Q 포맷 비율(0–1)로 출력. SVPWM은 P5 | CTL-006, 007, 010, SAFE-001 |
| ASW | motion (move) | 개루프: 목표 속도로 전기각 적분, `current_sp` = 전압 한계 | CTL-001, 003 |
| ASW | loop (loopFOC) | 전기각과 `current_sp`로 duty를 계산해 `foc_pwm_ops`로 출력 | CTL-001 |
| ASW | state | 상태 전이(DISABLED / ALIGNING / RUNNING / FAULT), 주기 초과 보고 누적 → FAULT 판단, 고장 원인 기록 | STATE-001~003, SAFE-004, 006 |
| ASW | core | 모터 객체(파라미터·상태)와 공개 API. BSW가 부르는 진입점 | CTL-001, HAL-005 |
| BSW | driver | 플랫폼 드라이버: probe/remove, Device Tree 파싱, ASW·HAL 연결, 모든 종료 경로 정리 | MAINT-001, SAFE-005, HAL-003 |
| BSW | hal_pwm | `foc_pwm_ops` 구현: 3채널 `pwm_apply_might_sleep()`, Q 비율 → ns 변환, EN GPIO | PWM-001~006 |
| BSW | hal_time | 시간 함수 구현 (경과 시간, 지연) | HAL-002 |
| BSW | thread | SCHED_FIFO 제어 kthread: 주기 유지, loop 호출, 주기 초과 감지·보고, 상태에 따른 EN·duty 제어, 고장 로그 | PERF-001, 005, STATE-005, SAFE-007, 008 |
| BSW | watchdog | 제어 루프 정지 감시 (루프 밖). 방식은 3.5절 | SAFE-007 |
| BSW | cdev | 문자 장치 + ioctl: 명령·파라미터·상태, 물리 단위 ↔ Q 포맷 변환, 범위 검사 | IF-001~003, 006 |
| BSW | stats | 루프 주기 통계, 구간별 실행 시간, 주기별 시험 지원 | IF-004, PERF-003, 004, 007 |
| 공통 | hal (헤더) | ops 구조체 4종 정의. 1.2절 | HAL-001~003 |
| host | hal_stub | 호스트용 HAL 스텁 | HAL-004, VER-002 |
| host | ref | SimpleFOC 원본 호스트 빌드 (float 정답 모델) | VER-001 |
| host | test | ASW 단위 시험, 정답 모델 비교 시험 | VER-002, NUM-002 |

P4에서 `foc_sensor_ops`, `foc_cs_ops`는 헤더에 정의만 하고 구현하지 않는다(NULL). ASW는 NULL ops를 허용한다 (HAL-005).

#### 1.1.2 모듈 아키텍처

AUTOSAR 계층 형식으로 나타낸다. RTE 생성기는 없고, 경계 헤더(`include/`)의 함수를 직접 호출한다.

![P4 모듈 아키텍처](../../../images/P4/module-architecture.svg)

원본: `docs/images/P4/module-architecture.svg`

의존 규칙
- ASW는 `include/`의 헤더만 본다. BSW 헤더와 `<linux/*>`를 include하지 않는다 (HAL-001).
- BSW → ASW 호출은 core API(`include/foc_core.h`)로만 한다. ASW → BSW 호출은 HAL ops로만 한다.
- ASW 안에서는 위 그림의 화살표 방향으로만 호출한다.

실행 문맥

| 문맥 | 하는 일 | sleep |
|---|---|---|
| probe / remove | driver: DT 파싱, HAL 초기화 ops, ASW 초기화, kthread·cdev 생성 / 역순 정리 | 가능 |
| 제어 kthread | thread: 주기마다 core API로 move·loopFOC 1회 실행, 주기 초과 보고, 상태 실행 | 가능 (`pwm_apply_might_sleep()`) |
| ioctl | cdev: 명령·파라미터를 core API로 전달, 상태 읽기 | 가능 |
| 감시 | watchdog: 루프 정지 감지 시 EN 차단 | 3.5절에서 정함 |

ioctl과 kthread가 ASW 상태를 함께 건드리므로 동시 접근 방법은 3.4절에서 정한다.

#### 1.1.3 파일 구조

```
include/
  foc_hal.h       ops 구조체 4종 (1.2절)
  foc_core.h      ASW 공개 API
  foc_types.h     Q 포맷 타입·매크로
  foc_ioctl.h     ioctl 번호·구조체 (커널·사용자 공간 공유)
asw/
  foc_math.c      math
  foc_transform.c transform
  foc_modulation.c modulation
  foc_motion.c    motion
  foc_loop.c      loop
  foc_state.c     state
  foc_core.c      core
bsw/kernel/
  foc_drv.c       driver
  hal_pwm.c       hal_pwm
  hal_time.c      hal_time
  foc_thread.c    thread
  foc_watchdog.c  watchdog
  foc_cdev.c      cdev
  foc_stats.c     stats
  Kbuild, Makefile
  dts/foc-p4.dts  Device Tree 오버레이
host/
  hal_stub.c      HAL 스텁
  ref/            SimpleFOC 정답 모델 빌드와 Arduino 스텁
  test/           단위 시험, 비교 시험
  Makefile
```

#### 1.1.4 빌드 구성

| 산출물 | 포함 파일 | 빌드 환경 | 비고 |
|---|---|---|---|
| `foc.ko` | `asw/*.c` + `bsw/kernel/*.c` | Docker 크로스 컴파일 (bb-kernel 트리) | float 금지 (CON-003), 경고 0 (MAINT-004) |
| 호스트 시험 | `asw/*.c` + `host/hal_stub.c` + `host/test/` | 호스트 gcc | ASW 코드는 커널과 같은 소스 |
| 정답 모델 | SimpleFOC 원본 + `host/ref/` 스텁 | 호스트 gcc | float 사용 (호스트 전용) |

#### 1.1.5 HAL 스텁 범위 (ADR-0007)

| 대상 | 스텁 내용 |
|---|---|
| ASW 시험용 `hal_stub.c` | `foc_pwm_ops`: duty 기록만 (시험에서 읽음), EN 상태 기록. 시간 함수: 시험이 제어하는 가상 시계. sensor·cs ops: NULL |
| 정답 모델용 `host/ref/` | Arduino 의존부: `micros()`/`millis()`/`delay()` → 가상 시계, `pinMode()`/`digitalWrite()` → 무동작, `analogWrite()`·드라이버 `setPwm()` → duty 기록, `Serial` → 무동작 |

#### 1.1.6 미정 (확인 필요)

1. SimpleFOC 원본 소스를 저장소에 가져오는 방법 (서브모듈 / 복사 / 빌드 시 내려받기)과 고정할 버전
2. 사용자 공간 명령 도구의 위치 (`process.md` 2.3절 구조에 없음)
3. watchdog 방식과 ioctl·kthread 동시 접근 방법 → 3.4절, 3.5절

### 1.2 HAL ops 정의

_작성 예정: `foc_pwm_ops`, `foc_sensor_ops`, `foc_cs_ops`, 시간 함수의 시그니처, sleep 가능 여부, 호출 컨텍스트. SimpleFOC HW 함수 8개와의 대응표._

## 2. ASW 설계

> 초안 (2026-12-21). 1.1.1절의 ASW 모듈마다 기능, 다른 모듈에 제공하는 인터페이스, 사용하는 인터페이스를 적는다. 함수 이름은 제안이며 구현하면서 바뀔 수 있다. 호출 순서대로 위(core)에서 아래(math)로 적는다.

### 2.1 core — 모터 객체와 공개 API

**기능.** core는 ASW의 유일한 입구다. 모터 하나의 파라미터(전압 한계, Vdc, pp, 목표 속도 등)와 내부 상태(목표 전기각, `current_sp`, 운용 상태)를 모터 객체 하나(`struct foc_motor`)에 모아 두고, BSW가 이 객체를 다룰 수 있는 함수를 제공한다. 제어 주기마다 호출되는 `foc_core_step()`은 운용 상태가 RUNNING일 때만 motion과 loop를 차례로 부르고, 그 밖의 상태에서는 아무 출력도 계산하지 않는다. P4에서 센서·전류 ops가 NULL이어도 초기화와 step이 정상 동작해야 한다 (HAL-005).

**제공하는 인터페이스** (`include/foc_core.h`, BSW가 호출)
- `foc_core_init()`: 모터 객체를 초기 상태(DISABLED)로 만들고, BSW가 넘긴 HAL ops와 기본 파라미터를 연결한다. driver의 probe에서 한 번 호출한다.
- `foc_core_step()`: 제어 1주기를 실행한다. thread가 매 주기 호출한다.
- `foc_core_command()`: 출력 활성·비활성, 목표 속도 설정, 고장 해제 같은 명령을 받는다. cdev가 호출한다. 실제 상태 전이 여부는 state가 판단한다.
- `foc_core_set_param()` / `foc_core_get_param()`: 파라미터를 Q 포맷 값으로 읽고 쓴다. 단위 변환과 범위 검사는 cdev가 먼저 끝낸 상태로 들어온다.
- `foc_core_get_status()`: 운용 상태, 고장 원인, 목표 전기각, 목표 속도, `current_sp`, 마지막 3상 duty를 한 번에 돌려준다 (IF-003).
- `foc_core_report_overrun()`: thread가 감지한 주기 초과를 전달한다. 누적 판단은 state가 한다.

**사용하는 인터페이스.** 내부적으로 state, motion, loop를 호출한다. HAL ops는 직접 부르지 않고 loop와 motion에 넘겨준다.

**정할 것.** ioctl(cdev)과 제어 주기(thread)가 같은 모터 객체를 동시에 건드릴 때의 보호 방법은 3.4절에서 정한다.

### 2.2 state — 운용 상태와 고장 판단

**기능.** state는 운용 상태 네 가지(DISABLED, ALIGNING, RUNNING, FAULT)와 그 전이를 관리한다 (STATE-001). 모듈이 처음 초기화되면 DISABLED다 (STATE-002). 활성화 명령이 오면 RUNNING으로, 비활성화 명령이 오면 DISABLED로 간다. P4에는 ALIGNING으로 들어가는 경로가 없다.

주기 초과 보고가 연속으로 5회(ADR-0005) 들어오면 FAULT로 전환하고 고장 원인을 기록한다 (SAFE-004, SAFE-006). 정상 주기가 한 번 보고되면 연속 횟수는 0으로 돌아간다. FAULT에서는 활성화 명령을 거부하고, 고장 해제 명령이 와야 DISABLED로 돌아간다 (STATE-003).

state는 판단만 한다. 상태가 바뀐 결과로 EN을 끄거나 로그를 남기는 일은 BSW의 thread가 상태를 읽어서 한다 (STATE-005, SAFE-008).

**제공하는 인터페이스** (ASW 내부, core가 호출)
- `foc_state_request()`: 활성화·비활성화·고장 해제 요청을 받아 전이 규칙에 맞으면 상태를 바꾸고, 맞지 않으면 거부 결과를 돌려준다.
- `foc_state_report_cycle()`: 이번 주기가 정상인지 초과인지를 받아 연속 횟수를 세고, 기준에 닿으면 FAULT로 바꾼다.
- `foc_state_get()`: 현재 상태와 고장 원인을 돌려준다.

**사용하는 인터페이스.** 없음.

### 2.3 motion — move (개루프 속도)

**기능.** motion은 SimpleFOC의 move에 해당하는 외부 루프다. P4의 개루프 속도 모드에서는 목표 속도로 전기각을 적분해 목표 전기각을 만들고, `current_sp`를 전압 한계 값으로 정한다 (CTL-001, CTL-003, spec 2.4절).

적분에 쓰는 시간 간격은 지난 호출 이후 실제로 흐른 시간이며, HAL 시간 함수로 잰다. 계산한 전기각은 0~2π 범위로 되돌려 저장한다. 목표 기계 속도에 pp를 곱해 전기 속도로 바꾼 뒤 적분한다.

**제공하는 인터페이스** (ASW 내부, core가 호출)
- `foc_motion_update()`: 목표 전기각과 `current_sp`를 갱신해 모터 객체에 기록한다.

**사용하는 인터페이스.** HAL 시간 함수(경과 시간), math(Q 포맷 곱셈·각도 정규화).

### 2.4 loop — loopFOC

**기능.** loop는 SimpleFOC의 loopFOC에 해당하는 내부 루프다. motion이 정한 목표 전기각과 `current_sp`를 받아 modulation으로 3상 duty를 계산하고, 그 duty를 HAL PWM ops로 내보낸다. P4에서는 각도 센서가 없으므로 목표 전기각을 그대로 쓰고 Ud는 0으로 둔다. move와 loopFOC 사이에 오가는 값은 `current_sp` 하나다 (CTL-001).

**제공하는 인터페이스** (ASW 내부, core가 호출)
- `foc_loop_run()`: 1회 실행. 계산한 duty는 상태 조회용으로 모터 객체에도 남긴다.

**사용하는 인터페이스.** modulation, HAL `foc_pwm_ops`의 duty 쓰기 함수.

### 2.5 modulation — SinePWM 변조

**기능.** modulation은 전압 목표(Uq, Ud)와 전기각을 3상 duty로 바꾼다. P4에서는 SinePWM만 쓰고, SVPWM은 P5에서 추가한다 (CTL-006, ADR-0004).

먼저 Uq를 사용자가 정한 전압 한계와 SinePWM의 선형 한계(Vdc/2) 중 작은 값으로 제한한다 (CTL-007, SAFE-001). 그다음 transform의 역Park와 역Clarke로 3상 전압을 얻는다. 여기까지는 변조 방식과 상관없이 같다.

변조 방식마다 다른 부분은 그 뒤다. SinePWM은 각 상에 Vdc/2를 더해 중심을 옮긴다. P5에서 추가할 SVPWM은 이 중심 이동 방식만 다르다. 마지막으로 상전압을 Vdc로 나눠 0~1 범위의 duty 비율로 만들고, 범위를 벗어나면 포화시킨다 (PWM-004, NUM-003). Vdc는 파라미터로 받는다 (CTL-010).

**제공하는 인터페이스** (ASW 내부, loop가 호출)
- `foc_modulate()`: Uq, Ud, 전기각, Vdc, 전압 한계를 받아 3상 duty(Q 포맷 비율)를 돌려준다.

**사용하는 인터페이스.** transform, math.

### 2.6 transform — 좌표 변환

**기능.** transform은 좌표 변환 네 가지를 모두 맡는다. P4에서는 출력 방향의 두 가지를 쓴다. 역Park는 회전 좌표(d, q)의 전압을 고정 좌표(α, β)로 바꾸고, 역Clarke는 α, β 전압을 120°씩 떨어진 3상 전압(a, b, c)으로 나눈다. 측정 방향의 Clarke(3상 전류 → α, β)와 Park(α, β → d, q)는 P6에서 추가한다. sin과 cos 값은 math에서 얻는다.

**제공하는 인터페이스** (ASW 내부)
- `foc_inv_park()`: Ud, Uq, 전기각을 받아 Uα, Uβ를 돌려준다. modulation이 호출한다.
- `foc_inv_clarke()`: Uα, Uβ를 받아 Ua, Ub, Uc를 돌려준다. modulation이 호출한다.
- `foc_clarke()`, `foc_park()`: P6에서 추가한다. 전류 처리에서 호출한다.

**사용하는 인터페이스.** math.

### 2.7 math — 고정소수점 연산과 삼각함수

**기능.** math는 ASW 전체가 쓰는 고정소수점 기반이다. Q 포맷 타입과 변환 매크로는 `include/foc_types.h`에 두고, 곱셈(곱한 뒤 시프트), 포화, 각도 정규화 같은 연산과 sin·cos를 제공한다. 모든 연산은 범위를 넘을 때 랩어라운드 없이 최댓값·최솟값으로 포화한다 (NUM-003).

sin은 SimpleFOC `_sin`의 65칸 Q15 조회표(1/4 주기)와 선형 보간에서 출발하고, 입력 각도와 출력을 고정소수점으로 바꿔 이식한다 (NUM-004). cos는 각도를 90° 옮겨 sin으로 계산한다. 이식한 함수에는 원본 SimpleFOC 함수 이름을 주석으로 남긴다 (MAINT-003).

**제공하는 인터페이스** (ASW 내부, 모든 ASW 모듈이 호출)
- Q 포맷 곱셈·포화·변환 함수, `foc_sin()`, `foc_cos()`, 각도 정규화 함수

**사용하는 인터페이스.** 없음.

**정할 것.** 연산 단계별 Q 포맷과 값 범위 표 (NUM-001). 각도, 전압, duty, 속도 각각에 어떤 Q 포맷을 쓸지 정하고, 곱셈 중간값이 넘치지 않는지 확인한다.

## 3. BSW 설계

> 초안 (2026-12-21). 1.1.1절의 BSW 모듈마다 기능과 인터페이스를 적는다. BSW 모듈끼리는 `bsw/kernel/` 안의 내부 헤더로 호출하고, ASW는 core API로만 부른다.

### 3.1 driver — 플랫폼 드라이버

**기능.** driver는 모듈 전체의 시작과 끝을 맡는다. Device Tree의 `compatible`이 맞으면 커널이 `probe()`를 호출하고, driver는 다음 순서로 초기화한다. 먼저 Device Tree에서 PWM 채널 3개와 EN GPIO를 가져온다 (MAINT-001). 이때 EN은 Low(출력 꺼짐)로 잡는다. 다음으로 hal_pwm과 hal_time을 초기화하고, 초기화 전용 HAL ops(PWM 주기 설정)를 이 시점에만 호출한다 (HAL-003). 그 뒤 ASW를 `foc_core_init()`으로 초기화하고, stats, cdev, watchdog, thread를 차례로 시작한다.

`remove()`는 시작의 역순으로 정리한다. 가장 먼저 thread를 멈추고, EN을 끄고 duty를 0으로 만든 다음 나머지 자원을 해제한다 (SAFE-005). probe 중간에 실패해도 그때까지 잡은 자원을 같은 규칙으로 정리한다.

**제공하는 인터페이스.** 커널에 등록하는 `probe()` / `remove()` 콜백뿐이다.

**사용하는 인터페이스.** 커널 플랫폼 드라이버·PWM·GPIO API, 다른 BSW 모듈의 시작·정지 함수, core API(`foc_core_init()`).

### 3.2 hal_pwm — PWM·EN 출력

**기능.** hal_pwm은 `foc_pwm_ops`를 구현해 ASW가 계산한 duty를 실제 PWM 신호로 내보내고, EN 핀을 제어한다 (PWM-001~006). ASW가 넘긴 duty는 0~1 Q 포맷 비율이고, hal_pwm이 이를 PWM 주기(25 kHz → 40 µs) 기준의 ns 값으로 바꾼 뒤 채널마다 `pwm_apply_might_sleep()`를 호출한다 (ADR-0008). 3채널을 차례로 쓰므로 채널 간 반영 시점은 최대 1 PWM 주기 어긋날 수 있다.

BSW 안에서 쓰는 안전 정지 함수도 제공한다. 이 함수는 EN을 Low로 만들고 3채널 duty를 0으로 쓴다. thread, watchdog, driver가 출력을 끊을 때 이 함수 하나를 쓴다.

**제공하는 인터페이스**
- ASW에: `foc_pwm_ops`의 duty 쓰기 (1.2절에서 시그니처를 정함)
- BSW에: 초기화(주기 설정, probe 전용), EN 켜기·끄기, 안전 정지

**사용하는 인터페이스.** 커널 PWM API(`pwm_apply_might_sleep()`), GPIO API(`gpiod_set_value()`).

**정할 것.** watchdog이 sleep할 수 없는 문맥에서 안전 정지를 부를 경우, PWM 쓰기는 sleep할 수 있으므로 EN만 끄는 별도 경로가 필요할 수 있다. 3.5절에서 정한다.

#### 3.2.1 전원과 핀 배정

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

#### 3.2.2 3상 동기와 갱신 방식

- 모듈 간 위상 정렬을 하지 않는다. EHRPWM1(IN1, IN2)과 EHRPWM2(IN3)의 주기 시작 시점은 0–1주기 어긋날 수 있다 (ADR-0002).
- 제어 kthread에서 채널별로 `pwm_apply_might_sleep()`를 호출한다. 3채널 반영 시점 차이는 최대 1 PWM 주기 (ADR-0008).
- `pwm-tiehrpwm`은 카운터를 위로만 센다(edge-aligned). SimpleFOC STM32의 center-aligned와 다르며, P6 전류 샘플링 시점 설계에 영향.

#### 3.2.3 duty 단위 (O3)

제어 코어는 duty를 Q 포맷 비율(0–1)로 다룬다. HAL PWM 구현이 `pwm_state`의 ns 단위로 변환한다 (ADR-0008).

_작성 예정: Device Tree 오버레이._

### 3.3 hal_time — 시간 함수

**기능.** hal_time은 HAL 시간 함수를 구현한다. 경과 시간은 커널의 단조 증가 시계(`ktime_get()`)로 재고, 지연은 sleep 가능한 지연 함수로 구현한다. ASW의 motion이 개루프 적분 간격을 잴 때, thread와 stats가 주기와 실행 시간을 잴 때 같은 시계를 쓴다.

**제공하는 인터페이스**
- ASW에: 경과 시간 읽기, 지연 (1.2절에서 시그니처를 정함)
- BSW에: 같은 함수를 그대로 쓴다.

**사용하는 인터페이스.** 커널 시간 API.

### 3.4 thread — 제어 스레드

**기능.** thread는 제어 루프를 돌리는 SCHED_FIFO kthread다 (CON-004, PERF-005). 우선순위와 주기는 파라미터로 바꿀 수 있고, 주기 기본값은 1 kHz다 (PERF-001, ADR-0003). 주기마다 다음 일을 한다.

1. 다음 주기 시작 시각까지 기다린다.
2. 시작 시각을 기록하고 `foc_core_step()`을 호출한다.
3. 이번 주기 길이와 실행 시간을 stats에 넘긴다.
4. 주기 길이가 목표 주기를 넘었는지 판단해 `foc_core_report_overrun()`으로 ASW에 알린다 (SAFE-007).
5. `foc_core_get_status()`로 운용 상태를 읽는다. 상태가 ALIGNING이나 RUNNING이면 EN을 켜고, 그 밖의 상태면 hal_pwm의 안전 정지를 부른다 (STATE-005).
6. 상태가 이번 주기에 FAULT로 바뀌었으면 고장 원인과 시각을 커널 로그에 남긴다. 같은 정보는 cdev의 상태 조회로도 읽을 수 있다 (SAFE-008).
7. watchdog에 살아 있음을 알린다.

**제공하는 인터페이스** (BSW 내부)
- 시작·정지: driver가 호출한다. 정지는 루프가 끝난 것을 확인한 뒤 돌아온다.
- 주기·우선순위 변경: cdev가 호출한다. 주기별 시험(PERF-007)에 쓴다.

**사용하는 인터페이스.** core API, hal_pwm(EN·안전 정지), hal_time, stats, watchdog.

**정할 것**
1. 주기를 유지하는 방법 (예: 절대 시각 기준 hrtimer sleep). 지터에 직접 영향을 준다.
2. cdev와 동시에 모터 객체에 접근할 때의 보호 방법 (예: 뮤텍스, 명령 큐). 제어 주기 안에서 오래 기다리지 않는 방식이어야 한다.

### 3.5 watchdog — 루프 정지 감시

**기능.** watchdog은 thread가 멈췄는지 루프 밖에서 감시한다 (SAFE-007). thread가 주기마다 남기는 신호가 일정 시간 동안 갱신되지 않으면, 루프가 멈춘 것으로 보고 EN을 끄고 FAULT를 기록한다. thread가 정상이면 아무 일도 하지 않는다.

**제공하는 인터페이스** (BSW 내부)
- 시작·정지: driver가 호출한다.
- 살아 있음 알림: thread가 주기마다 호출한다.

**사용하는 인터페이스.** hal_pwm(EN 끄기), hal_time, 고장 기록 경로.

**정할 것**
1. 감시 방식 (예: 별도 hrtimer 콜백, 별도 kthread)과 판정 시간
2. 감시 문맥에서 sleep할 수 없으면 EN만 끄는 경로를 쓸지 (3.2절)
3. thread가 멈춘 상황에서 ASW 상태를 FAULT로 바꾸는 방법

### 3.6 cdev — 사용자 인터페이스

**기능.** cdev는 문자 장치를 만들고 ioctl로 사용자 공간과 통신한다. sysfs는 쓰지 않는다. 사용자 공간은 명령(출력 활성·비활성, 제어 모드 선택, 목표 속도, 정렬 실행, 고장 해제), 파라미터 읽기·쓰기, 상태 읽기, 주기 통계 읽기를 할 수 있다 (IF-001~004).

사용자 공간과 주고받는 값은 물리 단위를 정수로 나타낸 값이다. 커널에서 float를 쓸 수 없기 때문이다. cdev는 받은 값의 허용 범위를 먼저 검사하고, 범위 밖이면 오류를 돌려주고 기존 값을 그대로 둔다 (IF-006). 범위 안이면 Q 포맷으로 바꿔 core API로 넘긴다. 상태를 읽을 때는 반대로 Q 포맷을 물리 단위 정수로 바꿔 돌려준다 (IF-002, IF-003).

**제공하는 인터페이스**
- 사용자 공간에: ioctl 명령들. 번호와 구조체는 `include/foc_ioctl.h`에 두어 사용자 공간 도구와 공유한다.

**사용하는 인터페이스.** core API, stats(통계 읽기), thread(주기·우선순위 변경).

**정할 것**
1. ioctl 명령 목록과 구조체
2. 물리값의 정수 단위 (예: mV, mrad/s)와 파라미터별 허용 범위

### 3.7 stats — 계측

**기능.** stats는 제어 루프의 타이밍을 모은다. thread가 주기마다 넘기는 주기 길이와 실행 시간으로 평균·최대·최소 주기, 지터, 주기 초과 횟수, 1회 실행 시간을 계산한다 (IF-004, PERF-003). 1회 실행 시간은 연산 구간과 PWM 쓰기 구간으로 나눠 잰다 (PERF-004). 주기별 시험(PERF-007, AT-P4-12)을 위해 통계를 0으로 되돌리는 기능과 분포(99.9 % 값)를 구할 수 있는 기록을 제공한다.

**제공하는 인터페이스** (BSW 내부)
- 기록: thread가 주기마다 호출한다. 제어 루프 안에서 불리므로 메모리 할당 없이 미리 잡은 공간에만 쓴다 (PERF-006).
- 구간 시작·끝 표시: 실행 시간을 구간별로 잴 때 쓴다.
- 조회·초기화: cdev가 호출한다.

**사용하는 인터페이스.** hal_time.

**정할 것.** 99.9 % 값을 구하는 방법 (히스토그램 칸 크기와 개수, 또는 원시값을 사용자 공간으로 내보내는 방식).

## 4. 폐기 항목

- 최고 속도 분석: 폐기 (SRS v0.2에서 SYS-PERF-002 폐기, ADR-0003).
