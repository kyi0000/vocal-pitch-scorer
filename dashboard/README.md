# 거실 TV 대시보드

주소: https://kyi0000.github.io/vocal-pitch-scorer/dashboard/

- `index.html` 하나로 동작합니다 (외부 라이브러리 없음).
- 내용을 바꾸려면 `index.html` 안의 `CONFIG` 를 고칩니다: 오늘의 추천책(books), 오늘의 영어·일본어 한 문장(phrases), 오늘의 한 문장(lines) — 셋 다 하루에 하나씩 회전. 오늘의 루틴(routines), 다가오는 일정(events), 가족 일정(family), 고덕 아침 소식 한 줄(news).
- 날씨·대기질은 Open-Meteo 공개 API(무료, API 키 없음)를 평택 고덕 좌표(37.050, 127.045)로 조회합니다.
- 자정~06:00에는 화면 보호를 위해 화면이 어둡게 전환됩니다.
