# 보관 — 작업실(All_Photos)에서 옮겨 온 결과물

2026-12-04 에 사용자 요청으로 작업실의 보고서·결과서·시험 기록을 이 폴더로 모았다(처음 이름은 archive, 같은 날 끝난것지난결과 로 옮김). dev 브랜치 커밋 `86e5f2f` 의 파일을 바이트 그대로 복사했고, 폴더 구조는 저장소 안 경로를 따른다. 원본은 저장소에 그대로 있다.

| 무엇 | 파일 | 저장소의 원본 |
|---|---|---|
| 엔진 v0 첫 보고 (뒷모습 여행, 숫자 고치기 전) | `engine/reports/back-view-trip-r0.md` | `engine/reports/` |
| 엔진 v0 숫자 고침 1·2·3차 보고 | `engine/reports/back-view-trip-r1.md` ~ `r3.md` | `engine/reports/` |
| 엔진 v0 판정 | `engine/reports/back-view-trip-verdict.md` | `engine/reports/` |
| 측정 시험 기록 (시험 코드, 돌린 명령, 결과) | `spikes/README.md` | `spikes/` |
| 스토어 조사 보고서 | `docs/market-survey.md` | `docs/` |

## 옮기지 않은 것

- 사진별 값과 겹쳐 그린 모음 — 저장소 밖 `C:\tmp\style_engine\` 에 그대로 둔다(사진 규칙).
- 계속 고쳐 쓰는 문서 — 기획서(`docs/plan.md`), 상태·경위·생각해 볼 것(`docs/status.md`·`history.md`·`open-questions.md`), 엔진 설계·계획(`engine/DESIGN.md`·`PLAN.md`). 복사하면 원본과 금방 어긋난다.
- 작업 원장(`.claude/runs/*.json`) — 하네스 훅과 스크립트가 읽는 상태 파일이다.
- 진행 중인 것 — 측정 확장 설계(`engine/DESIGN-v1.md`, 작업 폴더 `feat-v1-measure-design`, 아직 커밋 전).
- 시험 코드(`engine/tests/`) — 코드라 저장소에서만 돈다.

## 새 결과

엔진은 보고를 `engine/reports/` 에 쓰게 짜여 있다(`engine/src/style_engine/score.py`). 앞으로의 새 결과는 보고 카드가 `보고할것\<파트>\` 로 들어오고, 원본은 저장소에 남는다.
