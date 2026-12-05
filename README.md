# AM Tech Radar
1. GitHub에 공개 저장소 `am-tech-radar` 생성. ZIP을 풀어 숨김 폴더 `.github`까지 저장소 루트에 업로드.
2. Settings → Pages → Source: GitHub Actions.
3. Settings → Secrets and variables → Actions → New repository secret: OPENAI_API_KEY (유료 API 키, 선택 사항이나 한국어 요약에는 필수).
4. Actions → Update AM Radar → Run workflow. 성공 후 Pages 주소 접속.
5. iPhone Safari 공유 → 홈 화면에 추가. Android Chrome 메뉴 → 홈 화면에 추가.
매일 21:00 UTC(한국 06:00) 수집 후 23:00 UTC(한국 08:00) 요약 및 게시 실행 목표. 수동 실행은 수집과 게시를 연속 수행. GitHub 스케줄 지연 가능. 수동 수집은 Actions의 Run workflow를 눌러야 하며 저장소 권한 필요. 앱의 최신 게시물 확인은 이미 게시된 데이터를 다시 불러온다. 알림은 앱 실행 중 새 게시물을 발견할 때만 동작하며 닫힌 앱의 푸시 알림은 미구현. 뉴스는 Google News RSS, 논문은 OpenAlex 검색을 사용하며 기관/보고서 전용 수집은 미구현. 원문 전문은 수집하지 않는다. API 키를 프런트엔드나 저장소에 넣지 말 것. API 비용 발생 가능. 초기 데이터는 비어 있으며 최초 실행 필요. 외부 API 및 실제 GitHub 배포는 검증하지 않음.
