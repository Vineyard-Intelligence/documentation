# 로그인 모드와 로컬 모드

VINEYARD는 서버에 **로그인**해 사용하거나(웹·데스크탑) 계정 없이 컴퓨터 폴더에 `<id>.vineyard.json` 파일로 저장하는 **로컬 모드**(데스크탑 앱 전용)로 실행할 수 있습니다. 두 모드 모두 플러그인은 로컬에서 실행되고, AI 모델 호출은 제공자로 직접 전송되며, 프로젝트를 열 때 설치된 팩을 레지스트리와 대조합니다.

## 차이점 {#what-differs}

| 영역 | 로그인 모드 (웹 · 데스크탑) | 로컬 모드 (데스크탑 전용) |
|---|---|---|
| **저장 및 동기화** | VINEYARD 서버에 저장되어 기기 간 동기화됩니다(**This device only** 설정 제외). | 선택한 폴더에 프로젝트당 `<id>.vineyard.json` 1개 저장(파일당 최대 256 MB). 클라우드 백업이 없으므로 폴더를 직접 백업하고 파일명을 유지하세요. |
| **협업 및 공유** | 프로젝트 링크, 공개/비공개 설정, 사용자명 초대, 조직(Organizations), 공동작업자 접속 표시, **Messages** 채팅, **Activity log** 지원. | 단독 작업 전용: 공유 링크, 공동작업자, 조직, Messages 패널, Activity log 없음(항상 편집 가능). |
| **대시보드** | **Continue**, **Since your last visit**, **Activity**, 전체 프로젝트 엔티티 검색, 초대, 상단 공지. | **Continue**만 표시. |
| **데스크탑 기능** | 데스크탑 앱에서만 데스크탑 전용 플러그인, AI 셸 명령/파일 도구, 모든 AI·검색 제공자 사용 가능(웹에서는 비활성 표시). | 모든 데스크탑 기능 사용 가능. |
| **VINEYARD 서비스** | VINEYARD 운영 서비스를 호출하는 팩(`Vineyard service` 칩, 예: Telegram)이 세션으로 인증됩니다. | 차단됨(`Account required` 칩). 나머지 팩은 정상 설치·실행. |
| **웹 검색 및 페이지 읽기** | 기본 검색은 VINEYARD 서버 경유 **Serper**(또는 **Brave**). 데스크탑은 직접 페이지 로드, 웹은 `r.jina.ai` 우선 사용. | 서버 검색 비활성(기본 **DuckDuckGo**로 폴백). 페이지는 직접 로드([AI 에이전트 — 웹 검색](ai-agent.md#web-search-and-page-reading)). |
| **키 및 비밀값** | 기기에 계정별로 분리 저장(데스크탑 OS 키체인, 웹 탭 한정), 서버로 전송되지 않음. | 로컬 모드 전용 슬롯에 저장되어 로그인 계정과 분리됨. |

## 모드 전환 {#switching-modes}

### 로컬 모드로 전환 {#from-the-sign-in-screen-to-local-mode}

1. 데스크탑 앱의 **Sign in** 화면으로 이동합니다(로그인 상태라면 아바타 메뉴에서 **Log out**).
2. **Work locally, without an account**를 선택하고 프로젝트 폴더를 지정합니다.
3. **Restart now**(또는 다음 실행 시 전환하려면 **Later**)를 누릅니다.

### 서버로 복귀 {#back-to-a-server}

사이드바 하단 또는 **Settings → About → Storage**에서 **Connect to a server**를 선택합니다. 앱이 재시작되어 **Desktop Settings… → Backend**에 설정된 서버로 다시 연결됩니다.

### 데이터 처리 방식 {#what-happens-to-your-data}

- **이동·삭제 없음:** 서버 프로젝트와 로컬 `.vineyard.json` 파일은 서로 간섭하지 않습니다. 모드 간 그래프 이전은 **Project ▸ Export graph (JSON)** / **Import graph (JSON)…**을 사용하세요(팩은 재설치하고 [자체 Skill Pack](skillpacks.md#custom-skill-packs)은 별도 내보내기/가져오기).
- **엄격한 파일 검증:** 외부에서 손상되거나 잘못 수정된 `.vineyard.json` 파일은 임의 복구 없이 오류 사유와 함께 거부됩니다. 로컬 저장 실패 시 앱 내 변경도 함께 되돌려 화면과 디스크를 일치시킵니다.
- **모드별 격리:** AI 대화, 프로젝트 메모리, 키, 설정은 로컬 모드와 각 계정별로 분리됩니다. **Work locally**를 선택할 때마다 폴더를 지정하며, 같은 폴더를 선택하면 기존 프로젝트가 그대로 열립니다.

## 참고 {#next-see-also}

- [데스크탑 앱](desktop.md) · [시작하기](getting-started.md) · [AI 에이전트](ai-agent.md)
