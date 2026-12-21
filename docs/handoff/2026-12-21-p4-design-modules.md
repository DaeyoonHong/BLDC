# 2026-12-21 P4 설계: 모듈 구조와 모듈별 기능·인터페이스

| 항목 | 내용 |
|---|---|
| 날짜 | 2026-12-21 |
| 브랜치 | `phase/p4` |
| 관련 | tasks.md T3, design.md 1–3절, ADR-0002·0007·0008, SYS-HAL-001~005 |
| 마지막 커밋 | `20f6b86` [spec] 2026-12-20 작업일지 추가 (아래 작업은 모두 커밋 전) |

## 1. 목표

P4 `design.md`의 모듈 구조(1.1절)와 모듈별 기능·인터페이스(2·3절) 초안을 쓴다.

## 2. 완료한 것

모두 작업 트리에만 있고 커밋하지 않았다. 확인 방법은 `git diff`와 파일 내용 확인이다. 1.1절 초안은 2026-12-20에 썼지만 그날 작업일지와 커밋에서 뺐으므로 여기에 적는다.

| 파일 | 함수·항목 | 내용 | 확인 방법 |
|---|---|---|---|
| `docs/specs/phases/P4/design.md` | 1.1.1 | 소프트웨어 모듈 표: ASW 7(core, state, motion, loop, modulation, transform, math), BSW 7(driver, hal_pwm, hal_time, thread, watchdog, cdev, stats), host 3 | 파일 확인 |
| `docs/specs/phases/P4/design.md` | 1.1.2 | AUTOSAR 계층 형식 모듈 아키텍처 그림(SVG 링크), 의존 규칙, 실행 문맥 표 | 파일 확인 |
| `docs/specs/phases/P4/design.md` | 1.1.3–1.1.6 | 파일 구조, 빌드 구성(`foc.ko`, 호스트 시험, 정답 모델), HAL 스텁 범위(ADR-0007), 미정 3건 | 파일 확인 |
| `docs/images/P4/module-architecture.svg` | 그림 | 1.1.2절 그림 원본 | `xml.dom.minidom` 파싱 통과, `qlmanage`로 PNG 렌더링해 확인 |
| `docs/specs/phases/P4/design.md` | 2절 (2.1–2.7) | ASW 모듈별 기능·제공 인터페이스·사용 인터페이스·정할 것을 문장으로 작성. 함수 이름은 제안 | 파일 확인 |
| `docs/specs/phases/P4/design.md` | 3절 (3.1–3.7) | BSW 모듈별 같은 형식. 기존 핀 배정·갱신 방식·duty 단위는 3.2 hal_pwm 아래(3.2.1–3.2.3)로 이동 | 파일 확인 |
| `docs/specs/phases/P4/design.md` | 2.5, 2.6, 1.1.1 | 좌표 변환 4종(역Park, 역Clarke, Clarke, Park)을 transform으로 모으고, modulation은 중심 이동·duty 변환·포화만 담당 | 파일 확인 |
| `docs/specs/phases/P4/spec.md` | 6절 | 핀먹스 결과의 참조를 `design.md` 3.2.1절로 수정 | `git diff` |
| `docs/specs/decisions/ADR-0002-pwm-phase-skew.md` | 배경 | 같은 참조 수정 (결정 내용 변경 없음) | `git diff` |

## 3. 남은 것

1. design.md 변경 검토 후 커밋 (ADR-0002, spec.md, SVG 포함)
2. design.md 1.2절 HAL ops 시그니처
3. 설계에서 정할 것
   - math: 연산 단계별 Q 포맷 표 (NUM-001)
   - thread: 주기 유지 방법, ioctl과의 동시 접근 보호
   - watchdog: 감시 방식·판정 시간, sleep할 수 없는 문맥의 EN 차단 경로, FAULT 기록 방법
   - cdev: ioctl 명령 목록, 물리값의 정수 단위와 허용 범위
   - stats: 99.9 % 값을 구하는 방법
4. 1.1.6절 미정: SimpleFOC 소스를 가져오는 방법과 버전, 사용자 공간 도구 위치
5. 보류 항목 Q09(TBD-7), Q14 — `docs/inbox/2026-12-19-question-p4-pending.md`

## 4. 시도했지만 실패한 방법과 이유

| 시도 | 결과 | 이유 |
|---|---|---|
| 1.1.2절 그림을 텍스트 그림, Mermaid 블록으로 넣음 | 사용자가 이미지로 넣기로 결정 | Mermaid는 렌더링을 확인하지 못했고 배치 제어가 어려움. SVG로 교체 |

## 5. 결정 사항과 근거

| 결정 | 근거 |
|---|---|
| 1.1.2절 그림은 SVG 이미지로 넣음 (`docs/images/P4/`) | 사용자 결정. 그림 폴더 규칙은 2026-12-20 `f49bd1e` |
| design.md 2·3절은 모듈별 절로 구성하고 문장 형식으로 작성 | 사용자 요청 |
| 좌표 변환은 모두 transform, 변조 방식별 차이는 modulation | 역Clarke가 SinePWM·SVPWM 공통이므로. 사용자 승인 |

## 6. 다음 세션에서 먼저 실행할 명령

```bash
git status --short
git diff --stat
```
