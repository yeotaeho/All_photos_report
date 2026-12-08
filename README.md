# All_Photos 보고함

All_Photos 작업실의 결과 보고와 작업 기록을 두는 곳이다. 옵시디언(asadal_obsidian)에는 쓰지 않는다. 사용자가 2026-12-04 에 정했다.

결과물(기획서·보고서·PR·판정·설계)을 확인한 봇이 `보고할것\<파트>\` 에 보고 카드를 두고 보고자 봇을 깨운다. 보고자는 카드와 원본을 읽고 단톡방 「모두의 사진」 에 보고한 뒤 카드를 `끝난것\<파트>\` 로 옮긴다. 원본은 저장소에 그대로 두고, 이 폴더는 목차다.

## 구성

```
C:\project\All_Photos-reports\
├─ 보고할것\        보고자가 아직 보고하지 않은 카드
│  ├─ 개발\         엔진·앱
│  ├─ 기획\         기획서·스타일 글 규칙·시장 조사·방향
│  ├─ 디자인\       화면 설계·피그마 시안
│  └─ 하네스\       훅·규칙·스킬·작업 흐름
└─ 끝난것\          보고를 마친 카드(파트는 위와 같다)
   ├─ 개발\ · 기획\ · 디자인\ · 하네스\
   └─ 지난결과\     흐름을 만들기 전 작업실에서 옮겨 온 결과물(INDEX.md)
```

## 누가 언제 쓰나

- 개발·기획·하네스 봇이 작업자 결과를 다시 확인해 받은 뒤 한 장 쓴다. PR 을 열었을 때, 보고서·기획서·판정·설계가 끝났을 때다. 작업자는 쓰지 않는다.
- 파트는 일의 내용으로 고른다. 기획·디자인 봇의 일이라도 화면 설계면 `디자인\`, 기획서나 스타일 글 규칙이면 `기획\` 이다.
- 진행 중 상태와 주인에게 묻는 질문은 카드가 아니다. 그것은 각 봇의 Orca 항목에 둔다.

## 파일 이름

`보고할것\<파트>\YYYY-MM-DD-<짧은 제목>.md`. 보고자는 같은 이름으로 `끝난것\<파트>\` 에 옮긴다.

## 카드 양식

```markdown
# <제목>

- 보낸 봇:
- 날짜:
- 원본: <PR 링크 · 브랜치 · 파일 경로 · Orca 항목 제목>

## 무엇을 했나

## 결과
한두 줄. 숫자는 분모와 함께 쓴다.

## 어떤 방식·기법으로 했나

## 왜 그렇게 했나
버린 대안과 고른 이유. 작업 원장의 계획 네 칸(전례·지금 다른 점·대안·고른 이유)과 작업자 보고서에 있다.

## 주인님이 정할 것
없으면 "없음".

## 근거의 종류와 아직 모르는 것
확인·기억·눈대중·해석·제안을 구분한다.
```

## 보고자 깨우기

카드를 쓴 봇이 같은 때 보낸다.

```
orca orchestration send --to "bot:모두의 사진-보고자" --chat <보고자의 「모두의 사진」 채팅 id> --type handoff --subject "보고 카드: <제목>" --body "C:\project\All_Photos-reports\보고할것\<파트>\<파일 이름>"
```

- 채팅 id 는 `orca bot chats --bot "모두의 사진-보고자"` 에서 제목이 「모두의 사진」 인 줄이다. 2026-12-04 에는 `bot-group-member-8c0263ee-4999-4e25-9df8-7764364bbf34` 였다.
- `--chat` 을 빼면 보고자의 Home 채팅으로 가서 단톡방에 보고되지 않는다.

## 보고자가 하는 일

1. 카드와 원본을 읽는다. PR 은 `gh pr view`·`gh pr diff`, 파일은 저장소에서 읽는다.
2. 단톡방에 보고한다. 어떤 방식·기법으로 했고 왜 그렇게 했는지를 중심으로, 주인님이 정할 것을 마지막에 둔다.
3. 카드를 `끝난것\<파트>\` 로 옮기고 카드 끝에 `보고함: <날짜>` 한 줄을 붙인다.

## 저장소의 보고서·문서 (원본)

원본은 GitHub 의 `dev` 브랜치가 기준이다. 이 PC 의 `C:\project\All_Photos` 는 `main` 이라 dev 보다 늦을 수 있다.

| 무엇 | 링크 |
|---|---|
| 기획 문서(기획서·상태·경위·생각해 볼 것·스토어 조사) | https://github.com/yeotaeho/All_Photos/tree/dev/docs |
| 엔진 보고서(채점 보고·판정) | https://github.com/yeotaeho/All_Photos/tree/dev/engine/reports |
| 엔진 설계·구현 계획 | https://github.com/yeotaeho/All_Photos/blob/dev/engine/DESIGN.md · https://github.com/yeotaeho/All_Photos/blob/dev/engine/PLAN.md |
| 스타일 글 규칙과 목표 파일 | https://github.com/yeotaeho/All_Photos/tree/dev/styles |
| 측정 시험 기록 | https://github.com/yeotaeho/All_Photos/blob/dev/spikes/README.md |
| 결정 기록 | https://github.com/yeotaeho/All_Photos/blob/dev/.claude/rules/decisions.md |
| PR 목록 | https://github.com/yeotaeho/All_Photos/pulls |

## 지킬 것

- 사진, 사진별 측정값, 원본 파일 이름, 계정 이름, 사진 주인의 이름을 쓰지 않는다. 사진은 묶음과 번호로만 가리킨다(예. 지인1 #17). 원본 규칙은 All_Photos 의 `.claude/rules/guardrails.md` 다.
- 비밀값과 사용자 이름이 든 경로를 쓰지 않는다.
- 이 폴더는 git 저장소가 아니다. 지운 카드는 되살릴 수 없으니 옮기기만 한다.
