# TODOS

## High Priority

### [ ] Piston fetch timeout (AbortController 5초)
**What:** /api/execute에 5초 AbortController timeout 추가
**Why:** Piston이 슬립 상태(Railway 무료 티어)면 프론트가 무한 로딩. 학습 사이트에서 치명적 UX 결함.
**Pros:** 학생이 즉시 "연결할 수 없습니다" 메시지를 받아 상태를 앎
**Cons:** 없음
**Context:** /api/execute 라우트에서 fetch() 호출 시 signal: AbortSignal.timeout(5000) 사용. 에러 시 503 반환 + 프론트에 재시도 버튼 표시.
**Depends on:** Piston 연동 구현 후

### [ ] Piston stderr → 학생 코드 에디터에 표시
**What:** Piston 실행 결과의 stderr를 파싱해서 코드 에디터 하단에 빨간 박스로 표시
**Why:** 문법 오류 시 학생이 "오류 없음" 대신 "예상치 못한 오류"만 보임. 학습 방해.
**Pros:** 학생이 어디서 에러났는지 바로 확인 가능 (Python traceback 등)
**Cons:** Java/Python/JS stderr 형식이 달라 파싱 처리 필요
**Context:** Piston 응답: { run: { stdout, stderr, code } }. stderr가 있으면 결과 영역에 표시. assert 실패와 구분해서 "실행 오류" vs "테스트 실패" 메시지를 다르게 표시.
**Depends on:** Piston 연동 구현 후
