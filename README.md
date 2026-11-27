# Piki Task Status Dashboard

작업 현황을 한눈에 보는 대시보드입니다.
`index.html` 이 `data.json` 을 읽어 렌더링하며, GitHub Pages 로 배포됩니다.

- `index.html` — 대시보드 화면 (모바일 최적화, 다크/라이트 자동)
- `data.json` — 현황 데이터 (`updated_at`, `active`, `scheduled`, `pending`)
- `dashboard.html` — 데이터를 내장한 오프라인 단일 파일본
- `applications.html` — 지금까지 지원한 공모전·설문·퀴즈·국민심사·체험단·경품 전체 현황 (검색·필터·발표일 타임라인)
- `applications.json` — 지원 현황 데이터 (`updated`, `total`, `items[]`, `channels[]`) · 개인정보 없이 기관·행사명만 기록
