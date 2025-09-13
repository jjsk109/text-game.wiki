# 1. Getting Started (설치 & 실행)
* index.html을 브라우저에서 열면 바로 실행 가능
* 필요한 환경: 브라우저만 있으면 됨 (Vanilla JS 기반)
* 실행 예시 스크린샷
<img width="702" height="447" alt="image" src="https://github.com/user-attachments/assets/8f8be616-0a2b-4787-a4b3-409a68f09aec" />

# 2. 프로젝트 구조 (Developer Guide)
## 폴더 구조
* index.html → 게임 실행 진입점
* js/ → 게임 로직
  * main.js : 메인 엔진
  * gameState.js : 상태 관리
  * episode.js : 스토리/에피소드 처리
  * recruitable.js : 동료 모집 관련
  * country.js : 세계관 국가 데이터
  * nickEvnet.js : (아마 이벤트 처리, 오타로 보임: 내가 만든 이벤트 파일)
* episode/ → 스토리 JSON
  * mainEpisode/ : 주요 스토리 흐름
    * story_flow.json, story_flow_country.json, recruitable.json, story_expansion_modules.json
  * subEpisode/ : 적(라이벌?) 관련 에피소드 JSON
* style/ : CSS
* image/ : 이미지 리소스 (국가 깃발 등)
* readme/ : 참고 이미지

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
## 🎮 단기 목표 (0~3개월)
- [ ] 기본 스토리 JSON 구조 안정화 (`story_flow.json`)
- [ ] recruitable.json 관련 버그 수정
- [ ] README / Wiki 정리 (설치 가이드, 스토리 작성법)

## ⚔️ 중기 목표 (3~6개월)
- [ ] 세이브/로드 기능 (localStorage 활용)
- [ ] UI 개선 (텍스트 표시 속도, 대화창 스타일)
- [ ] 새로운 국가 추가 (`episode/mainEpisode/story_flow_country.json`)
- [ ] 테스트 자동화 (스토리 JSON 검증 스크립트)

## 🌍 장기 목표 (6개월+)
- [ ] 번역/다국어 지원 (KR → EN)
- [ ] 모바일 UI 최적화
- [ ] 커뮤니티 참여형 스토리 모듈 (외부 기여자가 JSON 바로 추가 가능)
- [ ] 배포 자동화 (GitHub Pages로 Play 가능하게)

---

## 📌 아이디어 박스
> 정식 목표는 아니지만, 떠오른 아이디어들  
- [ ] 엔딩 갤러리 추가 (플레이어가 본 엔딩 모아보기)  
- [ ] 멀티플레이 협동 모드 (실시간 스토리 선택)  
- [ ] AI 보조 스토리 제안 시스템  