# Blessed 기반 Rich TUI 리팩토링 진행상황

## ✅ 목표
기존 [chat-cli.js](https://github.com/neisii/chatgpt-cli/blob/main/chat-cli.js)를 기반으로,
터미널에서 사용할 수 있는 **리치 TUI** 구현.

---

## 📂 아키텍처 요약
- **core/chat-core.mjs**: OpenAI API 스트리밍 호출 및 컨텍스트 관리
- **tui/blessed-app.mjs**: blessed 기반 TUI 엔트리
- **구성 요소**
  - StatusBar: 현재 모델, Help, Quit
  - History: 대화 이력 (스크롤/복사 가능)
  - InputBox: 프롬프트 입력 (Ctrl+J 줄바꿈, Enter 전송, 화살표 편집)

---

## 📝 체크리스트

### 1. Core 모듈 분리
- [ ] `chat-cli.js`에서 OpenAI 호출/스트리밍 로직 분리
- [ ] `core/chat-core.mjs`에 `streamChat()` 구현
- [ ] 모델/프리셋 관리용 `core/config.mjs` 추가 (선택)

### 2. TUI 레이아웃 구현
- [ ] StatusBar (모델명, Help, Quit)
- [ ] History (대화 이력 표시, 색상 라벨)
- [ ] InputBox (textarea, 멀티라인/전송)

### 3. 키바인딩
- [ ] `Enter` → 전송 (Paste-guard 적용)
- [ ] `Ctrl+J` → 줄바꿈
- [ ] `Ctrl+U` → 입력 비우기
- [ ] `F1` / `?` → Help 토글
- [ ] `q` / `Ctrl+C` → 종료

### 4. 스트리밍 연결
- [ ] User 메시지 → History push
- [ ] AI 응답 스트리밍 토큰 단위 출력
- [ ] 전송 후 InputBox 초기화 + 포커스 재설정

### 5. UX 개선
- [ ] History 스크롤 (PgUp/PgDn, 마우스 휠)
- [ ] 메시지 복사 (`Shift+Drag` 안내)
- [ ] InputBox 내부 스크롤 (긴 입력 대응)
- [ ] 라벨/커서 밀림 방지 (scroll offset 초기화)

### 6. 테스트 시나리오
- [ ] 단문 입력 전송
- [ ] Ctrl+J 줄바꿈 → Enter 전송
- [ ] 대량 붙여넣기 → Enter (첫 줄만 전송 안 되는지 확인)
- [ ] 화살표키로 커서 이동 및 중간 수정 가능
- [ ] History 스크롤/복사 가능 여부
- [ ] Help/Quit 단축키 정상 동작


## Release History

- **tui-v0**  
  - [코드 보기](https://github.com/neisii/chatgpt-cli/blob/tui-v0/tui/blessed-app.mjs)  
  - [태그 페이지](https://github.com/neisii/chatgpt-cli/releases/tag/tui-v0)  
  - 최초 blessed 기반 TUI 도입  
    - Help: F1, Ctrl+/ 토글
    - Save: Ctrl+O 기본 저장, Ctrl+P 파일명 지정 저장
    - Time: Ctrl+T 시스템 시간 주입 On/Off
    - Key Debug: Ctrl+K 키 입력 오버레이