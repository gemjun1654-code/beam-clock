# ✈️ 오사카 D-Day 보드 (osaka-dday)

**2027년 2월 10일 (수) ~ 2월 12일 (금), 오사카 2박 3일 첫 해외여행** 카운트다운 보드.
실시간 시/분/초 카운트다운 · 서울(KST)/오사카(JST) 현재 시각 · 일본 엔화 환율 · 오사카 현재 날씨 · 면세 리펀드/가성비 팁.

- **트리거**: "오사카 디데이 띄워 줘", "오사카 여행 보드", "여행 카운트다운"
- **복귀**: "시계로 돌아가" / `POST {"mode":"clock"}` / 리모컨 `Escape`·`Backspace`
- **호출 (시리 단축어 / 빔 서버)**:
  ```json
  POST http://192.168.35.7:8765/api/canvas
  {"mode":"iframe","label":"OSAKA D-DAY","url":"./modes/osaka-dday/index.html"}
  ```
- **목표 일정**: 출발 `2027-02-10T00:00:00+09:00` ~ 귀국 `2027-02-12T23:59:59+09:00` (2박 3일). 출발 전 `D-N` + 남은 일/시/분/초, 여행 중 `여행 N일차`, 귀국 후 `완료`.
- **실시간 데이터**:
  - 엔화 환율: `GET https://open.er-api.com/v6/latest/JPY` → `100엔 = ₩○○○○` · 30분마다 갱신 · 실패 시 `실시간 환율을 불러오지 못했어요` 표시 후 1분 뒤 재시도
  - 오사카 날씨: `GET https://api.open-meteo.com/v1/forecast?latitude=34.6937&longitude=135.5023&current=temperature_2m,apparent_temperature,relative_humidity_2m,weather_code&daily=temperature_2m_max,temperature_2m_min&timezone=Asia%2FTokyo` → 현재/체감 기온·습도·날씨·오늘 최고/최저 · 10분마다 갱신 · 실패 시 폴백 문구 표시 후 1분 뒤 재시도
  - 현재 시각: KST(서울) · JST(오사카) 0.25초마다 갱신
- **하단 팁 바**: 2026년 11월 시행 일본 소비세 면세 **리펀드 방식**(매장에서 세금 포함 결제 → 출국 시 세관 확인 후 환급, 여권 지참·수하물 위탁 전에) + 첫 여행 가성비 체크 3줄
- **조작**: `R` 환율·날씨 즉시 재요청 (자동 갱신)
- **세로 여백**: 하단 `padding-bottom: clamp(56px, 5.2vw, 84px)` 로 배지 영역과 겹치지 않음. 1280×720 / 1920×1080 16:9 대응.
