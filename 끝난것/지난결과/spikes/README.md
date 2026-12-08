# 시험 코드 — 버리는 코드다

방향을 정하던 세션에서 한 번씩 돌린 스크립트다. **결과만 유효하고 코드는 참고용이다.** 엔진은 이것을 고쳐 쓰지 않고 [설계](../engine/DESIGN.md)대로 새로 짓는다. 사진을 읽는 스크립트는 파일 이름을 출력하지 않고 묶음 이름과 번호만 찍는다.

| 파일 | 물은 것 | 답 |
|---|---|---|
| `contact_sheets.py` | 사진을 파일 이름 없이 가리킬 수 있나 | 번호를 붙인 축소 모음을 만든다. 번호는 묶음 안에서 파일 이름을 정렬한 순서다 |
| `rule_kinds.py` | 규칙의 "재는 법" 이 종류별로 몇 줄인가, 사진에 촬영 정보가 남아 있나 | 촬영 정보는 102장 중 0장이다. **3칸 표만 읽어 91줄로 센다.** 4칸 표 하나(5줄)가 빠진 것이고 실제는 96줄이다 |
| `vec_judge_spike.py` | 이미지 벡터가 구도 심판이 될 수 있나 | 안 된다. 묶음은 가르지만(0.73) 2배 당김을 대조군과 구별하지 못한다(14/21 대 14/21) |
| `pose_spike.py` | 가벼운 자세·얼굴 모델이 작은 뒷모습을 찾나 | 찾는다. 지인1 의 온몸·반신 12장 전부. 9.4MB 모델로 충분하다 |
| `play_search2.py` | 플레이에 AI 실시간 안내 카메라가 있나 | 있다. 검색어를 바꾸니 나왔다 |
| `play_fetch2.py` | 그 앱들의 설치 수, 값, 리뷰는 어떤가 | [스토어 조사](../docs/market-survey.md)에 정리했다 |
| `ios_chart.py` | 구도 안내 앱이 한국 앱스토어 차트의 몇 위인가 | 11/30 에 구도캠이 사진·비디오 무료 41위였다 |

## 돌리는 법

저장소 뿌리에서 돌린다.

```powershell
uv run --no-project --with pillow python -I -X utf8 spikes\contact_sheets.py C:\tmp\style_set C:\tmp\style_sheets 6 4 320 400
uv run --no-project --with pillow python -I -X utf8 spikes\rule_kinds.py styles C:\tmp\style_set
uv run --no-project --with fastembed --with pillow python -I -X utf8 -W ignore spikes\vec_judge_spike.py C:\tmp\style_set C:\tmp\model_cache 0.12
uv run --no-project --python 3.12 --with mediapipe --with pillow python -I -X utf8 -W ignore spikes\pose_spike.py C:\tmp\style_set C:\tmp\model_cache\mediapipe C:\tmp\style_engine\spike 2
uv run --no-project --with google-play-scraper python -X utf8 spikes\play_search2.py
uv run --no-project --with google-play-scraper python -X utf8 spikes\play_fetch2.py
uv run --no-project python -X utf8 spikes\ios_chart.py
```

- `contact_sheets.py` 의 인자는 사진 폴더, 출력 폴더, 가로 칸 수, 세로 칸 수, 칸 너비, 칸 높이다. 위 숫자는 예시다.
- `vec_judge_spike.py` 의 마지막 인자는 가장자리를 걷어 낼 비율이다. 0 으로 주면 화면 요소에 속은 결과(21/21)를 다시 볼 수 있다.
- `pose_spike.py` 의 인자는 사진 폴더, 모델 폴더, 겹쳐 그린 모음을 쓸 폴더, 사진별로 볼 묶음의 순서다. 모델이 없으면 처음에 내려받는다.
- `rule_kinds.py` 의 인자는 스타일 폴더와 사진 폴더다.
- 스크립트는 이 저장소로 옮긴 뒤 다시 돌려 보지 않았다. 옮기기 전에 돌던 그대로이고, 위 명령의 경로만 새 자리에 맞췄다.
- 스토어 스크립트의 검색어와 앱 아이디는 파일 안의 목록을 고쳐 쓴다.
