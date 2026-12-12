# 데스크탑 앱

VINEYARD 데스크탑 앱(macOS, Windows, Linux)은 [app.vineyard.run](https://app.vineyard.run)과 동일한 앱에 [로컬 모드](modes.md), 키의 OS 키체인 암호화, 데스크탑 전용 플러그인(`web_probe`·CORS 완화), AI 에이전트 명령·파일 도구를 더해 제공합니다.

## 두 가지 설정 창 {#settings-and-desktop-settings}

- **Settings** (**⌘,** / **Ctrl+,** 또는 사이드바 **Settings**): 웹 앱과 동일한 앱 내 설정(계정, AI 에이전트, 키, 화면, 개발자 옵션). 데스크탑에서는 입력 필드에 포커스가 있어도 단축키가 동작합니다.
- **Desktop Settings** (macOS **Vineyard → Desktop Settings…** `⌥⌘,`, Windows/Linux **File → Desktop Settings…**): 데스크탑 래퍼 전용 설정 — **Backend** 서버 주소, **Additional trusted origins**(CORS 완화가 필요한 로컬/사내 서버), **Updates**, **Key storage**.

## 주요 메뉴 동작 {#menus}

- **Edit:** 캔버스에 포커스가 있으면 **Select All**, **Copy**([라벨 복사하기](canvas.md#copying-labels)), **Paste**([지표 붙여넣기](canvas.md#paste-indicators))가 그래프에 적용됩니다(캔버스에는 실행 취소가 없음).
- **View:** 프로젝트 패널(**Types**, **Properties**, **Tasks**, **Messages**, **Node table** — 로컬 모드에서는 **Messages** 없음)을 토글하고 창 전체 배율을 조절합니다(그래프 줌과는 별개).
- **Help:** **Keyboard Shortcuts**(**⌘/** / **Ctrl+/**), **Documentation**, **Release Notes**, **Troubleshooting → Reload / Force Reload**(실수로 실행 중인 작업을 끊지 않도록 Reload에는 단축키가 묶여 있지 않습니다).
- **창 닫기:** Windows·Linux에서는 단일 창 앱이 실수로 종료되지 않도록 **Ctrl+W**가 의도적으로 비활성화되어 있습니다(**Window → Close** 또는 **Alt+F4** 사용).

## 참고 {#next-see-also}

- [단축키 — 데스크탑 앱에서](shortcuts.md#desktop-app) · [로그인 모드와 로컬 모드](modes.md) · [AI 에이전트](ai-agent.md)
