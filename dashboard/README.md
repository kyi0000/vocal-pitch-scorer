# 거실 TV 대시보드

주소: https://kyi0000.github.io/vocal-pitch-scorer/dashboard/

- `index.html` 하나로 동작합니다 (외부 라이브러리 없음).
- 내용을 바꾸려면 `index.html` 안의 `CONFIG` 를 고칩니다: 오늘의 추천책 목록(books, 하루에 한 권씩 회전), 오늘의 루틴, 다가오는 일정, 가족 일정.
- 날씨·대기질은 Open-Meteo 공개 API(무료, API 키 없음)를 평택 고덕 좌표(37.050, 127.045)로 조회합니다.
- 자정~06:00에는 화면 보호를 위해 화면이 어둡게 전환됩니다.
