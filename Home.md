# 1. Getting Started (설치 & 실행)
* index.html을 브라우저에서 열면 바로 실행 가능
* 필요한 환경: 브라우저만 있으면 됨 (Vanilla JS 기반)
* 실행 예시 스크린샷

# 2. 프로젝트 구조 (Developer Guide)
* HTML / CSS: UI 및 뷰 담당
* js/: 게임 엔진
  * gameState.js → 상태 저장
  * episode.js → JSON 불러와서 스토리 전개
  * main.js → 메인 루프
  * country.js → 국가 세계관 정보
* episode/: JSON 기반 스토리
  * story_flow.json → 기본 시나리오
  * story_flow_with_conditions.json → 조건 분기 추가된 시나리오
  * recruitable.json → 동료 정보

# 3. 스토리 작성 가이드
* JSON 구조 설명 (선택지, 분기, 조건, 엔딩)
* 새 에피소드 추가 방법: episode/mainEpisode/에 JSON 작성 → episode.js에서 로드
* 예시:
`{
  "id": "start", 
  "text": "당신은 새로운 세계에 눈을 떴다.",`
  "choices": [
    { "text": "마을로 향한다", "next": "village" },
    { "text": "숲으로 간다", "next": "forest" }
  ]
}`

# 4. 기여 가이드
* Fork → 수정 → Pull Request
* 스토리 추가 시 episode/에 JSON 작성
* 버그 수정 시 js/ 내부 파일 수정
* PR 시 체크리스트 (테스트 실행, JSON 형식 검증)

# 5. 세계관 정리
* image/gonfalon/ → 국가별 깃발 (ariant.png, eden.png, mawang.png …)
* 각 국가 설명 (위키에서 서술식으로 정리 가능)

# 6. 로드맵
* 앞으로 추가할 기능 (세이브 기능, 브라우저 저장소 연동, 멀티엔딩 정리)