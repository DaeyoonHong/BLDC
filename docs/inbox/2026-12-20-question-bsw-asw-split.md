# BSW / ASW 영역 구분

| 항목 | 내용 |
|---|---|
| 대상 | `docs/specs/SRS.md` v0.2, `docs/process.md` 2.1절, 단계 명세(spec.md, design.md), 코드 폴더 |
| 작성일 | 2026-12-20 |
| 상태 | 열림 |

**목표:** 코드는 폴더로 분리하고, 명세는 한 파일 안에서 영역을 나눈다.

**경계 기준(제안):** SRS 2.1절의 HAL 경계(SYS-HAL-001)를 BSW/ASW 경계로 쓴다.
- ASW: 제어 코어 (move, loopFOC, 변조, Clarke/Park, PID). HW 독립, 고정소수점.
- BSW: HAL ops 구현, PWM·SPI·ADC·GPIO 드라이버, Device Tree, ioctl 문자 장치, kthread·시간 함수.

## Q01. 코드 폴더 구조

```
asw/          제어 코어 (커널·호스트 공용, 순수 C). <linux/*> include 금지
include/      foc_hal.h ← 경계(ops 구조체), 양쪽 공유
bsw/kernel/   HAL 구현, 플랫폼 드라이버, chardev, kthread → asw와 함께 foc.ko
host/         호스트 빌드: asw + HAL 스텁 + 시험 (SYS-HAL-004)
```

- ASW는 커널(foc.ko 안 kthread)에서 실행되지만, 소스는 커널 전용이 아니므로 `kernel/` 밖에 둔다.
- 기존 `kernel/drivers/`(학습 예제)는 유지.
- 설계 검사 추가: "asw/는 `<linux/*>`를 include하지 않는다" (SYS-HAL-001 검증).
- **제안:** 위 구조
- **결정:** 제안 수용 (2026-12-20)

## Q02. 명세 문서 내 영역 구분 방법

| 방안 | 방식 | 장단점 |
|---|---|---|
| A | 요구사항 표에 "영역" 열(ASW / BSW / 공통) 추가 | ID·절 번호 유지, 추적성 영향 없음 |
| B | 4·5절을 "4.A ASW / 4.B BSW"로 재배치 | 읽기 쉬움, 절 번호 변경으로 참조 수정 필요 |
| C | ID 접두어 변경 (SYS-ASW-CTL-001 등) | 가장 명확, ID 전부 변경 |

- 단계 명세: spec.md는 SRS와 같은 방식, design.md는 "ASW 설계 / BSW 설계" 절로 분리.
- **제안:** A
- **결정:** (B) 모든 명세(SRS, spec.md, design.md 등)에서 영역을 절로 구분 (2026-12-20)

## Q03. 한쪽으로 나누기 어려운 요구사항 (STATE, SAFE)

- **배경:** 판단(ASW)과 실행(BSW, 예: EN 차단)이 한 요구사항에 섞여 있다.
- **선택지:** (a) "공통"으로 표기 / (b) 판단·실행 요구사항으로 분리 (SRS 수정)
- **결정:** (b) 판단·실행 요구사항으로 분리 (SRS 수정) (2026-12-20)

## Q04. ioctl·kthread의 소속

- **선택지:** (a) BSW / (b) 별도 영역(서비스 계층)
- **제안:** (a)
- **결정:** 제안 수용 (a) BSW (2026-12-20)

## 참고

- SRS, process.md 수정은 main에서만 한다. 결정 후 main에서 반영하고 phase/p4로 병합한다.
