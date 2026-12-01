# Mote's Warehouse — 합본 사이트

Claude 아티팩트 「Mote's Warehouse」(https://claude.ai/artifact/G3zhCdD6HvgxFGDGrJgxjw)의 사본, 2026-12-02 저장.

시작 화면 → 도입부 영상 → 캠퍼스 맵 → 아카이브(웨어하우스) → 사물 업로드가 한 사이트로 이어집니다.

- `index.html` — 셸. 시작 화면, 영상(`intro.mp4`), 영상이 끝나면 마지막 장면에서 멈추고 아래로 스크롤하는 만큼 고운 가루로 흩어지며 캠퍼스 맵이 내려옴.
- `campus.html` — 캠퍼스 맵. 조형관·도서관·북악관·허브 외 + **반송함**(애정도 0%가 된 물건이 모이는 곳, 실제 분실물 보관 건물 위). 오른쪽 위 `[← start]`로 시작 화면.
- `archive.html` — 웨어하우스 워킹스루. 반송함 허브(주황) 포함.
- `upload.html` — Mote 코너(새 분실물 올리기).
- `fonts/`, `img/`(39장) 공용.

페이지끼리 iframe과 상대 경로로 이어져 있으므로 GitHub Pages 링크나 로컬 웹 서버(`python3 -m http.server`)로 여세요.

Map data © OpenStreetMap contributors (ODbL).
