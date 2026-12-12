# 계정·핸들 피벗

[피싱 도메인 레시피](phishing-domain.md)에서 확보한 Telegram 핸들(`@vardelmoth_ops`)과 이메일(`vardelmoth@quillpost.test`)에서 출발해, 동명이인을 걸러내고 동일 운영자의 다른 계정을 찾는 과정입니다. *(모든 이름은 [가상 예제](index.md#about-the-examples)입니다.)*

## 설치할 팩 {#before-you-start}

**데스크탑 앱**(WhatsMyName 및 Skill Pack 필수)에서 **Project → Add from Marketplace…**로 설치합니다.

| 팩 | 기능 | 요구 사항 |
|---|---|---|
| **Account & identity pivoting** *(Skill Pack)* | AI 에이전트용 동일인 확증 플레이북 | WhatsMyName 동반 설치 |
| **WhatsMyName** | ~700개 사이트 핸들 탐색(사용자 PC에서 요청) | 데스크탑 앱 |
| **GitHub** | 저장소, 커밋 신원, GPG 키, 활동 시간대 | GitHub 토큰 |
| **PGP Key Lookup** | 키 디렉터리 공개키·사용자 ID 조회 | 데스크탑 앱 |
| **Disposable Email** | 일회용 이메일 도메인 판별 | 키 불필요 |
| **Telegram** | 참여 없이 프로필 조회 | VINEYARD 로그인 계정 |
| **X (Twitter)** | 공개 프로필·최근 게시물 | 데스크탑 앱 |

## 단계별 진행 {#steps}

### 1. 핸들과 이메일 등록 {#seed}

**Types**에서 **Handle**(`handle: vardelmoth_ops`, `first_seen_context`)과 **Email Address**(`email: vardelmoth@quillpost.test`) 노드를 추가합니다.

### 2. 탐색 전 희소성 판단 {#judge-the-crowd}

흔한 단어나 이름(`shadow`)은 수천 명의 무관한 계정이 걸리므로 의미가 적고, 특이한 핸들(`vardelmoth_ops`)이 탐색 가치가 높습니다.

### 3. 핸들 일괄 탐색 {#sweep}

Handle(또는 `@` 앞부분을 탐색할 Email Address)에서 **WhatsMyName Account Search**를 실행해 검토·적용합니다.
- `same handle` 링크(`recorded` 등급 — 해당 이름의 계정이 존재한다는 기록일 뿐 동일인 증명이 아님)로 **Account** 후보 노드가 생성됩니다.

### 4. 이메일 분석 {#email}

`vardelmoth@quillpost.test`에서 **Disposable Email Check**와 **PGP Key Lookup**을 실행합니다.
- `is_disposable`이 참이면 일회용 주소입니다.
- PGP 키의 `user_id_sources`에서 이메일 인증 여부를 확인하고, 인증된 추가 이메일 주소로 피벗합니다.

### 5. 후보 프로필별 피벗 {#profiles}

- **GitHub:** **GitHub GPG Keys**(인증된 이메일), **Account Repositories**, **Commit Identities**, **Activity Timeline**(`activity_hours_utc`).
- **X (Twitter):** **X Profile**, **X Posts**.
- **Telegram:** Handle에서 **Telegram Resolve**로 `currently resolves to` 계정 조회.

표시 이름·아바타가 아니라 교차 링크된 바이오/웹사이트, 동일한 PGP 지문, 인증된 이메일 같은 독립적 연결고리를 찾으세요.

### 6. AI 에이전트로 동일인 판별 {#decide}

**Run ▸ Skill packs → Account & identity pivoting**을 엽니다.
- **Are these the same person?**, **Rule out a false match**, **Sort candidates by how well they hold up**으로 후보 쌍의 속성 희소성·독립성·추가 확인 방법을 평가합니다.
- 또는 **Deep-dive one handle** / **Start from an email address** 스타터로 2~6단계 전체를 턴별 검토와 함께 실행할 수 있습니다.

### 7. 결론 기록 {#record}

근거가 충분하면 직접 엣지(**⌘-클릭** / **Ctrl-클릭**)를 그리고 결론이 아닌 **증거**(`same PGP key fingerprint`, `bio links this account`)로 라벨링하세요(`asserted` 등급, [증거 등급](../properties.md#evidence-grades)). 서로 다른 플랫폼 계정은 별개 노드로 유지하고 **Merge nodes…**는 동일 엔티티 중복에만 사용하세요.

## 마무리 및 주의사항 {#pitfalls}

**Summarise what the project establishes**(또는 **What would settle the open questions?**) 스타터로 확증 결과와 남은 확인 항목을 정리합니다. 개인 도메인·메일 서버가 나오면 [피싱 도메인에서 인프라까지](phishing-domain.md)로 이어가세요.

- **같은 핸들이나 유사 변형은 동일인 증거가 아닙니다:** 선점·이름 변경 계정이 흔하므로 프로필을 직접 확인하세요.
- **Telegram 사용자명은 주인이 바뀔 수 있습니다:** `currently resolves to`는 현재 소유자만 뜻하며, 전화번호 조회 미검출이 계정 부재를 뜻하지는 않습니다.
- **커밋 이메일은 임의 입력값입니다:** 커밋 작성자 헤더보다 GitHub 인증 이메일(GPG 키 등)이 훨씬 강한 근거입니다.
- **개인정보(PII) 보호:** 서버 프로젝트의 인물 정보는 서버와 공동작업자에게 공유됩니다. 기기 밖으로 나가면 안 되는 사건은 데스크탑 앱의 [로컬 모드](../modes.md)를 사용하세요(단, 로컬 모드에서는 Telegram 팩 미지원).
