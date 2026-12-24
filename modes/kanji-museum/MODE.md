# 📜 한자 기원 미술관 (kanji-museum)

JLPT N3 핵심 한자 **48자**를 기원 일러스트 · 자형 변천 · 1줄 요약 · 대표 N3 단어와 함께 12초마다 넘겨 보여 주는 미술관 슬라이드쇼.

- **트리거**: "한자 미술관 띄워 줘", "한자 기원 보여 줘", "N3 한자 슬라이드"
- **복귀**: "시계로 돌아가" / `POST {"mode":"clock"}` / 리모컨 `Escape`·`Backspace`
- **호출 (시리 단축어 / 빔 서버)**:
  ```json
  POST http://192.168.35.7:8765/api/canvas
  {"mode":"iframe","label":"한자 기원 미술관","url":"./modes/kanji-museum/index.html"}
  ```
- **조작**: `←` / `→` 이전·다음 한자 · `Enter` 다음 · `Space` 일시정지/계속 · 12초마다 자동 전환 (하단 진행 바)
- **화면 구성**: 큰 한자 + 음훈(한국어) + 일본어 읽기(히라가나 音/訓) + N3 대표 단어 2~3개 · 흰 카드 기원 일러스트 + 자형 변천(갑골문~해서) + `한 줄 요약`
- **데이터 출처**: 워크스페이스 `tmp/ank/`(JLPT N3 한자기원 요약판 dataset·summaries·media_final)에서 N3 단어 빈도 상위 48자 선별, `downloads/japanese-n3/words_n3.csv` 대표 단어, 일본어 읽기는 `kanjiapi.dev`에서 빌드 시 수집해 `data.js`에 내장(오프라인 동작, 외부 요청 없음).
- **용량**: `index.html` 약 12KB + `data.js` 약 712KB (일러스트/변천 GIF base64 포함, 총 1MB 미만)
- **세로 여백**: 하단 `padding-bottom: clamp(56px, 5.4vw, 88px)` 로 `BUS 49679` 배지 영역과 겹치지 않음. 1280×720 / 1920×1080 16:9 대응.
- **재빌드**: `python3 tmp/beam-modes-build/gen_data.py` → `data.js` 생성
