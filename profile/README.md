<div align="center">

<img src="https://github.com/403-forbidden-capstone.png?size=200" width="88" alt="403 Forbidden" />

# Re:Spec Alarm

나의 하루를 이해하고, 우리의 하루를 연결하는<br />
AI 대화형 소셜 알람 서비스

<sub>2026 캡스톤디자인 · 포텐셜랩스 산학 협력 · 팀 403 Forbidden</sub>

**[APK v1.0.0 받기](https://github.com/403-forbidden-capstone/respec-alarm-capstone/releases/download/v1.0.0/respec-alarm.apk)** · **[웹에서 바로 보기](https://respec-alarm-capstone.vmgfh878.workers.dev)**

</div>

---

## 프로젝트

약속을 넣으면 개인별 기상 · 준비 · 출발 알람을 설계하고, 함께하는 사람들과 기상 상태를 나누며, AI와 대화로 일정과 하루 기록을 관리하는 Android 알람 앱입니다. 포텐셜랩스의 리스펙 알람을 확장하는 산학 협력 과제입니다.

대학생 38명 자체 설문에서 63.2%가 기상 시각을 매번 직접 역산하고, 63.2%가 타인의 기상 실패로 일정에 문제를 겪었다고 답한 데서 출발했습니다.

## 핵심 기능

| 기능 | 내용 |
|---|---|
| ① 스마트 일정 알람 | 약속 시각에서 역산한 기상 · 준비 · 출발 알람, 맞춤 강도, 실제 기상 판정 |
| ② 소셜 알람 | 공동 약속과 참여자별 알람, 기상 상태 공유, 친구 깨우기 |
| ③ 보이스 AI 어시스턴트 | 실시간 음성 대화로 일정 관리, 개인화 모닝 브리핑, 하루 회고 |
| ④ 기록 및 개인화 | AI 일기 · 주간 요약, 준비시간 개인화, 알람 · 루틴 개선 제안 |

## 이용 시나리오

| 시각 | 단계 | 동작 |
|---|---|---|
| 전날 23:00 | 일정 등록 | AI 대화에서 일정 · 준비물 추출, 확인 후 등록 |
| 전날 23:05 | 알람 자동 제안 | 개인별 준비 · 이동시간으로 역산 |
| 09:10 | 맞춤형 보이스 알람 | 맞춤 강도와 AI 보이스 브리핑 |
| 09:20 | 팀원 기상 확인 | 기상 상태 공유, 친구 깨우기 |
| 09:30 ~ 11:00 | 준비 · 출발 · 도착 | 단계별 알람과 위치 기반 감지 |
| 23:00 | 기록 및 회고 | AI 일기 생성, 생활 데이터 축적 |

## 차별성

| 전환 | 내용 |
|---|---|
| 시간 중심 → 약속 중심 | 약속 시각에서 기상 · 준비 · 이동을 하나의 일정으로 역산 |
| 개인 기상 → 공동 약속 이행 | 각자의 생활 조건은 유지하면서 공동 일정과 행동 상태를 연결 |
| 직접 조작 → AI 대화형 관리 | 일정 등록 · 브리핑 · 회고를 대화로 |
| 고정 설정 → 지속적 개인화 | 생활 기록과 준비시간 예측으로 다음 알람을 보정 |

## 레포

| 레포 | 내용 |
|---|---|
| [respec-alarm-capstone](https://github.com/403-forbidden-capstone/respec-alarm-capstone) | Android 앱, 네이티브 알람 엔진, DB, 준비시간 예측 서비스 |
| [respec-server](https://github.com/403-forbidden-capstone/respec-server) | 알람 계산 · LLM 호출 · 백그라운드 작업을 맡는 알람 서버 |
| respec-alarm-video (비공개) | 시연 영상 제작. 스토리보드 · 촬영 가이드 · 앱 화면 녹화 · Remotion 편집 |

## 팀

| 이름 | 역할 | 맡은 일 |
|---|---|---|
| 유혜린 [@hyeren22](https://github.com/hyeren22) | PM · Machine Learning | 프로젝트 총괄, 일정 및 UI/UX 설계, 준비시간 예측 모델 개발 및 연동 |
| 김지형 [@vmgfh878-art](https://github.com/vmgfh878-art) | Architecture · DevOps | 알람 엔진, 소셜 알람, 서버 설계, 인프라 · 배포, 자체 관리 도구 구축 |
| 이수연 [@tndus628](https://github.com/tndus628) | AI Integration | AI API 연동, 대화 · 일정 추출, 음성 브리핑, AI 일기, DB 설계 |
| 전준성 [@junsung-jeon](https://github.com/junsung-jeon) | Personalization · Docs | 알람 조정 · 루틴 제안 및 음성 안내, 요구사항 · 회의록 · 시연 영상 |

Frontend · Backend · 기능 통합은 공통으로 맡았습니다.

<details>
<summary>유혜린 — 대표 작업</summary>

<br />

| 영역 | 한 일 | PR |
|---|---|---|
| 준비시간 예측 모델 | 생활시간조사 기반 CatBoost 모델을 알람 계산에 연결, 동의 · 입력값 검증 | [#410](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/410) · [#479](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/479) |
| 예측 서버 | 예측 컨테이너, EC2 모델 볼륨 · 헬스체크, ARM64 이미지 게시 | [#480](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/480) · [#538](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/538) |
| 순수 준비시간 | 앱 · 서버 · DB 통합, 변경 시 자동 알람 재계산 | [#577](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/577) · [#602](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/602) |
| 실사용 적용 | Shadow Mode → 기록 10건 이상 계정의 자동 알람에 적용 | [#592](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/592) · [#611](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/611) |

[머지된 PR 전체](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pulls?q=is%3Apr+is%3Amerged+author%3Ahyeren22)

</details>

<details>
<summary>김지형 — 대표 작업</summary>

<br />

| 영역 | 한 일 | PR |
|---|---|---|
| 알람 엔진 | Kotlin 네이티브 알람, 잠금화면 위 울림, 재부팅 복원 | [#62](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/62) · [#161](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/161) |
| 알람 계산 · DB | 스키마 · RLS, 알람 역산 · 저장 · 반복 회차 | [#63](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/63) · [#167](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/167) |
| 위치 기반 감지 | 지오펜스 출발 · 도착 기록 | [#240](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/240) · [#247](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/247) |
| 소셜 알람 | 친구 · 그룹 · 공유 권한, 그룹 상태, 공동 약속, 친구 깨우기 | [#401](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/401) · [#406](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/406) · [#687](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/687) |
| 서버 | 알람 서버 설계 · 이전, 자동 넘김, 장애 대응 | [#522](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/522) · [서버 #9](https://github.com/403-forbidden-capstone/respec-server/pull/9) |
| 인프라 · 관리 도구 | 웹 미리보기 · APK 배포, 개발 보드, 결정 안건 페이지 | [#15](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/15) · [#78](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/78) · [#140](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/140) |

[머지된 PR 전체](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pulls?q=is%3Apr+is%3Amerged+author%3Avmgfh878-art) · [서버 레포](https://github.com/403-forbidden-capstone/respec-server/pulls?q=is%3Apr+is%3Amerged+author%3Avmgfh878-art)

</details>

<details>
<summary>이수연 — 대표 작업</summary>

<br />

| 영역 | 한 일 | PR |
|---|---|---|
| 실시간 AI 대화 | Gemini Live 음성 대화, 글 대화, 사용량 상한 | [#359](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/359) · [#361](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/361) |
| 대화 → 기록 | 대화 JSON 구조화, AI 하루 일기, 주간 요약 | [#369](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/369) · [#414](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/414) · [#658](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/658) |
| 음성 브리핑 | 4단계 기상 음성, 개인화 기상 대본, 그룹 상태 음성 안내 | [#502](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/502) · [#513](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/513) · [#576](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/576) |
| AI 일정 관리 | 대화로 일정 · 알람 수정, 개인 · 그룹 일정 고르기 | [#601](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/601) · [#606](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/606) |

[머지된 PR 전체](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pulls?q=is%3Apr+is%3Amerged+author%3Atndus628)

</details>

<details>
<summary>전준성 — 대표 작업</summary>

<br />

| 영역 | 한 일 | PR |
|---|---|---|
| 알람 조정 제안 | 제안 규칙 → 매일 저녁 생성 → 적용 시 알람 계산 반영 → 화면 카드 | [#465](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/465) · [#500](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/500) · [#509](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/509) |
| 루틴 제안 | 생활 패턴 판단 규칙, 18:00 생성, 루틴 편집 연결 | [#558](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/558) · [#571](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/571) |
| 아침 루틴 음성 진행 | 음성 토큰 발급, 루틴 화면, 기상 확인 뒤 자동 이동 | [#595](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/595) · [#599](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/599) |
| 제안 흐름 검증 | 전체 흐름 자동 점검 | [#520](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pull/520) |

[머지된 PR 전체](https://github.com/403-forbidden-capstone/respec-alarm-capstone/pulls?q=is%3Apr+is%3Amerged+author%3Ajunsung-jeon)

</details>

## 개발 과정

| 시기 | 단계 |
|---|---|
| 9월 | 기획 · 요구사항 (9.11 제안서 발표, 9.18 요구사항 발표) |
| 10월 | 상세 설계 (10.2 발표), 개발 · 기능 구현 |
| 11월 | 통합 · 실사용 테스트 (11.19 4인 실사용 테스트, 11.26 상용 반영 논의) |
| 12월 | 12.4 최종 발표 |

- 포텐셜랩스 미팅 10회, 팀 회의 17회
- 자체 [개발 보드](https://respec-alarm-capstone.vmgfh878.workers.dev/board)로 기능 구현 · 일정 · 인프라 관리
- 자체 [결정 안건 페이지](https://respec-alarm-capstone.vmgfh878.workers.dev/decisions/)에서 안건별 의견 공유 · 투표
- 산출물: [제안서 · 요구사항 분석서 · 상세 설계서](https://github.com/403-forbidden-capstone/respec-alarm-capstone/tree/main/docs/제출물)

## 산학 협력

포텐셜랩스 개발팀과 Slack 스레드 · 정기 미팅으로 기능과 기술을 검토했고, 회사의 위키 구조와 업무 관리 방식을 프로젝트에 들여왔습니다.

| 우리 아이디어 | 리스펙알람 반영 |
|---|---|
| 소셜 알람 · 친구 깨우기 | 목소리 사서함 |
| 맞춤형 알람 강도 | 알람 강도 조절 |
