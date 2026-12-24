# 🛰️ 실시간 ISS 우주정거장 궤도 (iss-orbit)

순수 검정 우주 배경 위에 **실시간 ISS(국제우주정거장, NORAD 25544)** 의 지상 위치·궤도를 그리는 라이브 모드. 내장 벡터 세계지도(오프라인) + 실시간 낮/밤 터미네이터 + 서울/별내 기준 거리.

- **트리거**: "ISS 궤도 띄워 줘", "우주정거장 어디 있어", "ISS 라이브"
- **복귀**: "시계로 돌아가" / `POST http://192.168.35.7:8765/api/canvas {"mode":"clock"}`
- **호출 (시리 단축어 / 빔 서버)**:
  ```json
  POST http://192.168.35.7:8765/api/canvas
  {"mode":"iframe","label":"ISS LIVE ORBIT","url":"./modes/iss-orbit/index.html"}
  ```
- **조작**: 별도 키 입력 없음 (자동 실시간 갱신). `F5`/페이지 리로드로 즉시 재연결.
- **실시간 데이터**: `https://api.wheretheiss.at/v1/satellites/25544` — **5초 폴링**
  - 위도·경도·고도(km)·속도(km/h)·일조 상태(DAYLIGHT/ECLIPSE)·**태양 직하점(solar_lat/solar_lon)** 수신
  - 위치 보간: 직전 두 fix의 이동 속도로 다음 fix까지 부드럽게 외삽 (5초 틱 사이 끊김 없음)
  - **폴백**: 요청 실패 시(타임아웃 4.5초) 내장 TLE(epoch `2026-12-23T16:53:35Z`, `celestrak` ISS ZARYA)로 **케플러 2-body + J2 세속 외란** 전파 → "KEPLER EST · RETRY 20s" 표시 후 **20초 재시도** (성공 시 자동 LIVE 복귀)
  - 태양 직하점은 API 값 사용, 폴백 시 저정밀 천문 공식(NOAA)으로 계산
- **화면 구성**
  - **세계지도**: `world-atlas` land-110m TopoJSON을 단순화·양자화한 121개 해안선 폴리라인(3,035점) **오프라인 내장** — 서울 경도(127.125°E) 중심 등장방형 투영, 위경도 그리드·프레임 틱
  - **밤/낮 터미네이터**: 태양 직하점 기준 태양 고도로 계산한 부드러운 밤 그림자 마스크(360×180) + 마칭스퀘어로 뽑은 금빛 터미네이터 경계선 + 태양 글로우 마커(SUN)
  - **ISS 마커**: 발광 헤일로 + 펄스 링 + 십자 틱 + `ISS · 고도 km` 라벨, 최근 약 2분 **궤적 꼬리** + 순간 궤도 지상 궤적(점선)
  - **서울/별내 기준선**: `37.674°N, 127.125°E` 마커에서 ISS까지 대권 호(점선) + **직선 거리(km)** 칩
  - **하단 Telemetry 바**: LATITUDE / LONGITUDE / ALTITUDE(km) / VELOCITY(km/h) / SOLAR STATE(DAYLIGHT·ECLIPSE) / SEOUL ↔ ISS(km), 좌상단 LIVE 상태 점(초록 LIVE·5s, 노랑 KEPLER EST·RETRY, 회색 CONNECTING), 우상단 KST 시계
- **성능/안전**: 2D Canvas, `DPR ≤ 1.5`, 약 38fps 상한, `visibilitychange` 시 래퍼 루프 정지, `overflow: hidden`, 하단 UI `padding-bottom: clamp(56px, 5.2vw, 84px)` (하단 배지 비겹침), 1280×720 / 1920×1080 16:9 대응.
