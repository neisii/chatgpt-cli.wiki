# Blessed 기반 Rich TUI 리팩토링 아키텍처 및 구현 계획

## 🎯 목표
기존 [chat-cli.js](https://github.com/neisii/chatgpt-cli/blob/main/chat-cli.js)를 기반으로,
터미널에서 사용할 수 있는 **리치 TUI** 구현.

- 상단 메뉴(Status Bar): 현재 모델, Help, Quit
- History: 대화 이력(스크롤/선택/복사 가능)
- InputBox: 프롬프트 입력, `Ctrl+J` 줄바꿈, `Enter` 전송, 화살표키 커서 이동 및 편집 가능

---

## 📂 아키텍처

### 파일 구조 제안
- `chat-cli.js` — 기존 CLI 유지 (호환용)
- `core/chat-core.mjs` — OpenAI API 스트리밍 호출, 대화 컨텍스트 관리
- `core/config.mjs` — 모델/프리셋/경로 설정 유틸
- `tui/blessed-app.mjs` — **TUI 엔트리 포인트**

---

## 🖥️ UI 컴포넌트 설계

### 1. 상단 메뉴 (StatusBar)
- 표시: `Model: <현재모델> | F1: Help | q: Quit`
- 상태: `busy=true`일 때 "…thinking" 배지 추가
- 단축키:
  - `F1` / `?` → Help 토글
  - `q` / `Ctrl+C` → 종료

### 2. History
- `blessed.box`로 구현
- User/AI 메시지 구분 (색상 라벨)
- 스크롤: PgUp/PgDn, ↑/↓, 마우스 휠
- 선택/복사: `Shift+Drag` (터미널 기본 복사 기능 안내)

### 3. InputBox
- `blessed.textarea`
- 기능:
  - `Ctrl+J` → 줄바꿈
  - `Enter` → 전송  
    (붙여넣기 첫 줄 전송 방지를 위해 **Paste-guard** 적용)
  - `Ctrl+U` → 입력 전체 비우기
- UX:
  - 화살표키로 문자 간 커서 이동 및 수정 가능
  - 길어질 경우 내부 스크롤 가능
- 전송 후:
  - 입력 비움 + 스크롤 오프셋 초기화
  - 포커스 재설정

---

## ⚙️ 상태/로직

### 상태
- `messages: {role: 'user' | 'assistant', content: string}[]`
- `busy: boolean`
- `model: string`

### 전송 프로세스
1. Enter → Paste-guard (60ms) → 실제 전송 여부 결정
2. InputBox 비움 + 스크롤 오프셋 초기화
3. History에 User 메시지 push
4. `core/chat-core.mjs`의 `streamChat` 실행
5. 토큰 단위 delta 받아 마지막 AI 메시지 갱신
6. 종료 후 busy=false, InputBox 포커스 재설정

---

## 🛠️ 단계별 작업 플랜

1. **core 모듈 분리**
   - `streamChat()` 공용 함수 구현
2. **TUI 엔트리 생성**
   - blessed UI 레이아웃 (Status, History, InputBox, Help)
3. **키바인딩 구현**
   - Enter=전송, Ctrl+J=줄바꿈, Ctrl+U=Clear
   - F1/`?`=Help 토글, q/`Ctrl+C`=종료
4. **스트리밍 연결**
   - History 업데이트, 토큰 단위 출력
5. **스크롤/선택 UX 보완**
   - History: scrollable + 키/마우스 지원
   - InputBox: 멀티라인 + 내부 스크롤
6. **테스트 시나리오**
   - 단문 전송
   - Ctrl+J 줄바꿈 후 Enter 전송
   - 대량 붙여넣기 → Enter (Paste-guard 확인)
   - 화살표키로 중간 수정 가능 여부
   - History 스크롤/복사
   - Help/Quit 동작

---

## ⚠️ 리스크 및 대응
- **붙여넣기 이슈** → Paste-guard로 해결
- **라벨 밀림** → 전송 직후 scroll offset 초기화
- **포커스 분실** → 전송/응답 후 항상 InputBox 재포커스
- **키 시퀀스 차이** → F1/`?` 동시 바인딩 (`question` / `S-/` 등)

---
