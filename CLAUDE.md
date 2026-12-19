# CLAUDE.md

BeagleBone Black에서 BLDC 모터를 FOC로 구동하는 Linux 커널 드라이버 학습 프로젝트. 프로젝트 배경은 `README.md`, 개발 규칙은 `docs/process.md`가 원본이다.

## 답변 방식

- **답변은 간결하게.** 질문에 필요한 내용만 쓴다. 배경 설명·부가 정보·선택지 나열을 덧붙이지 않는다.
- **사용자가 논의하는 주제에서 벗어나지 않는다.** 다른 항목·후속 작업·새 문제는 묻지 않으면 꺼내지 않는다.
- **차근차근 진행한다.** 한 번에 한 가지만 다루고, 다음 단계는 사용자가 정한다.

## 반드시 따를 규칙

- **SDD로 진행한다.** 코드를 쓰기 전에 해당 SYS-ID와 단계 명세(`docs/specs/phases/PN/spec.md`)를 확인하고, 커밋·설명에서 ID로 연결한다.
- **요구사항의 원본은 `docs/specs/SRS.md` 하나다.** 단계 명세는 SYS-ID만 인용하고 문장을 복사하지 않는다.
- **SRS와 `docs/process.md`는 main에서만 고친다.** 단계 브랜치(`phase/pN`)나 작업 브랜치(`pN/<작업>`)에서 고치지 않는다.
- **단계 브랜치는 한 번에 하나.** 현재 단계가 `pN-done` 태그로 끝나기 전에는 다음 단계 브랜치를 만들지 않는다.
- **TBD 값을 임의로 정하지 않는다.** 제안은 ADR 초안(`docs/specs/decisions/`)으로 쓰고 사용자 결정을 받는다.
- **구현 중 명세와 어긋나는 점을 발견하면** 코드로 우회하지 말고 먼저 사용자에게 알리고 SRS 수정을 제안한다.
- 시각 자료(HTML)는 저장소에 넣지 않는다.
- **작업일지를 요청받으면** `docs/handoff/YYYY-MM-DD-<주제>.md`에 `docs/handoff/TEMPLATE.md` 양식으로 쓴다. 날짜는 오늘 날짜. 내용은 그날의 커밋·diff·빌드·시험 출력으로 확인한 사실만 쓰고, 확인하지 못한 것은 "확인 필요"로 남긴다.
- **세션을 시작하면** `docs/handoff/`의 가장 최근 작업일지를 먼저 읽는다.
- **리뷰·검토·결정 질문은 `docs/inbox/`에 쓴다** (`YYYY-MM-DD-<종류>-<대상>.md`, 항목마다 "결정:" 칸). 명세 폴더에 리뷰 문서를 만들지 않는다. 결정이 채워지면 명세에 반영하고 inbox 파일은 삭제한다.

## 기술 제약 (SRS 3절 요약)

- 커널 제어 코드에서 float 금지 (ARM32 `-msoft-float`). 고정소수점(Q 포맷)만.
- 제어 루프는 SCHED_FIFO kthread. hrtimer 콜백·IRQ에서 sleep하는 API(`spi_sync`, `iio_read_channel_raw`) 호출 금지.
- 하드웨어 접근은 HAL ops(`foc_pwm_ops`, `foc_sensor_ops`, `foc_cs_ops`, 시간 함수)로만.
- 빌드는 Docker(bb-kernel 매칭 트리)에서 크로스 컴파일, 실행은 BBB(6.12.28-bone25)에서 `.ko`로.
