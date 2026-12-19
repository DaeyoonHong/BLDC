# P4 작업 목록

작업 하나가 작업 브랜치 하나다(`p4/<작업>`). 브랜치는 `phase/p4`에서 갈라져 `phase/p4`로 합친다. 순서는 위에서 아래가 기본이고, 같은 묶음 안은 병행할 수 있다.

| # | 작업 | 브랜치 | 선행 | 관련 | 상태 |
|---|---|---|---|---|---|
| T1 | P4 ADR 작성: TBD-1, 2, 4, 5, 7, 9, 10, 11 | `phase/p4` 직접 | — | spec 5절 | 완료 (ADR-0001~0008). TBD-7은 보류: 모터 저항 측정 후 ADR 추가 |
| T2 | 기술 확인: TBCLK 동기화, `pwm_apply_atomic()`, 핀먹스 | `phase/p4` 직접 | — | spec 6절 | 완료 (spec 6절 결과). 갱신 시간 실측은 T10 |
| T3 | `design.md` 작성 | `phase/p4` 직접 | T1, T2 | — | 대기 |
| T4 | 호스트 정답 모델 구성 | `p4/host-model` | T3 | AT-P4-01, 02 | 대기 |
| T5 | HAL ops 헤더 정의 | `p4/hal` | T3 | AT-P4-14 | 대기 |
| T6 | 고정소수점 코어: sin LUT, 역Park, SinePWM, 개루프 각도 적분 | `p4/foc-core` | T4, T5 | AT-P4-02, 03 | 대기 |
| T7 | PWM·EN 드라이버와 Device Tree 오버레이 | `p4/pwm-driver` | T5 | AT-P4-05~08 | 대기 |
| T8 | 제어 kthread, 상태, 보호 기능, 계측 (주기별 시험 지원) | `p4/control-loop` | T6, T7 | AT-P4-09, 10, 12, 13 | 대기 |
| T9 | 사용자 인터페이스 | `p4/user-if` | T8 | AT-P4-11 | 대기 |
| T10 | 통합 시험과 실측, `verification.md` 채우기 | `phase/p4` 직접 | T9 | AT 전체 | 대기 |

상태 값: 대기 / 진행 / 완료. 완료 시 PR 또는 병합 커밋을 같은 행에 적는다.
