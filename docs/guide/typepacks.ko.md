# Type Pack 사용하기

**Type Pack**은 그래프가 인식하는 **노드 엔티티 타입**(IP 주소, 도메인, 악성코드, 인물 등)을 정의하는 JSON 번들입니다. 엣지에는 타입이 없으며 관계는 자유 텍스트 라벨로 기록합니다.

## Type Pack이 제공하는 요소 {#what-a-type-pack-gives-you}

각 엔티티 타입은 다음을 정의합니다.

- **`label_property`** (및 선택적 `label_template`) — 캔버스에 노드 이름으로 표시할 필드.
- **속성과 검증** — 선언된 타입, 허용 선택지(enum), 정규식 패턴, 숫자 범위. 유효하지 않은 편집은 [Properties 패널](properties.md)에서 거부됩니다. 노드는 선언되지 않은 추가 필드도 가질 수 있습니다.
- **`icon`과 `color`** — 캔버스와 패널에 표시되는 시각 요소.

## 설치 및 노드 생성 {#installing-a-type-pack}

[마켓플레이스](installing.md)에서 Type Pack을 설치하면 **Types** 패널에 카테고리별로 묶여 표시됩니다(하나의 팩이 여러 카테고리를 채울 수 있음). 상단의 **Search types…**로 검색하고 타입을 클릭하면 새 노드가 생성·선택됩니다. 캔버스에서 숨긴 타입은 흐리게 표시됩니다.

<figure class="vy-shot" markdown="span">
  ![ip_address 툴팁이 표시된 Types 패널](../assets/guide/types-panel.webp){ width="410" loading=lazy }
  <figcaption>Types 패널은 타입을 카테고리별로 묶어 보여주며, 마우스를 올리면 설명·카테고리·출처 Type Pack을 표시합니다.</figcaption>
</figure>

## 기본 제공 Type Pack {#the-reference-packs}

공식 Type Pack은 하나의 `category.name` 네임스페이스를 공유하며 엣지로 자유롭게 연결할 수 있습니다.

| 팩 | 카테고리 | 타입 수 | 다루는 대상 |
|---|---|---|---|
| **Infrastructure** | `infrastructure`, `web` | 15 | IP, 도메인, 호스트, ASN, 넷블록, DNS/WHOIS, TLS 인증서, SSH 키, 기술 스택, URL, HTTP/파비콘/DOM 해시, 추적 ID |
| **Threat** | `threat` | 10 | STIX 기반 악성코드, 위협 행위자, 지표, 캠페인, 작전, 취약점 |
| **Identity** | `identity` | 7 | 인물, 조직, 계정, 핸들, 이메일, 전화번호 |
| **Financial** | `financial` | 2 | 거래소/VASP 및 은행 계좌 |
| **Cryptocurrency** | `cryptocurrency` | 4 | 멀티체인 주소, 트랜잭션, 토큰, 비수탁 서비스 |
| **Endpoint** | `endpoint` | 6 | 호스트 / DFIR 아티팩트(프로세스, 파일, 레지스트리 키 등) |
| **Geospatial** | `geo` | 3 | 장소 및 물리적 위치 정보 |
| **Social Media** | `social` | 5 | 플랫폼 무관 계정, 게시물, 해시태그, 그룹, 미디어 |
| **Telegram** | `telegram` | 4 | 계정, 채널, 슈퍼그룹, 게시물 |

### 주요 팩 참고 사항 {#pack-notes}

- **Infrastructure (`infrastructure.*`, `web.*`):** 국제화 도메인(유니코드와 punycode는 동일 도메인으로 취급)을 지원합니다. `infrastructure.certificate`는 SHA-256으로 식별하며 SHA-1 차단 목록 대조용 `fingerprint_sha1`을 함께 기록할 수 있습니다. `web.favicon_hash`는 검색엔진 해시(MMH3, MD5, SHA-256)와 시각적 유사도 클러스터링용 `phash`/`dhash`를 저장합니다.
- **Financial (`financial.bank_account`):** `bank_code` + `account_identifier`(공백·하이픈 금지; 한국 3자리 은행 코드 등 국가 코드 또는 SWIFT/BIC 사용, IBAN은 생략)로 식별합니다. 사기 계좌 상태 필드(`fraud_registration`, `payment_suspended_at`, `report_channels`, `status_checked_at`, `status_source`)를 제공합니다. AI 제공자로 개인정보가 나가지 않도록 불필요하면 `account_holder`를 비워 두세요.
- **Cryptocurrency (`cryptocurrency.*`):** `network` + 주소/해시(주소는 `network` + `address` + `memo`)로 식별하므로 서로 다른 체인의 같은 문자열이 병합되지 않습니다. 체인이 미확정이면 `evm` 또는 `unknown`을 쓰고 확정 후 `same address on`으로 연결하세요. 수탁 거래소는 `financial.exchange`를 사용하며 `balance`/`fee`는 정밀도 유지를 위해 문자열로 저장됩니다. 16진수·bech32·CashAddr·TON raw는 대소문자를 무시하고 Base58 주소는 원문 그대로 비교합니다.
- **Endpoint (`endpoint.*`):** 호스트명·사용자명·명령줄이 노드 필드에 저장됩니다. 호스트 데이터를 서버에 올리지 않으려면 데스크탑 앱의 [로컬 모드](modes.md)를 사용하세요.

## 식별 및 중복 제거 {#identity-deduplication}

플러그인이나 AI 에이전트가 노드를 추가할 때 **정규화 타입 + 식별 필드**(`identity_properties`가 있으면 해당 조합 — 예: `identity.account`는 `username`+`platform`, `financial.bank_account`는 `bank_code`+`account_identifier` — 없으면 `label_property`)로 중복을 판별해 기존 표기를 유지한 채 속성을 병합합니다.

- 정규화는 대소문자 무시 필드, IDNA/punycode 도메인, RFC 5952 IPv6, URL(경로 대소문자 유지), 16진수/bech32 암호화폐 주소를 통일해 비교합니다.
- 동명이인이 흔한 타입(`identity.person`, `identity.organization`)은 라벨만으로 식별되므로 구분자(예: `홍길동 (1990년생)`)를 붙여 병합을 피하세요.
- 수동으로 추가한 노드는 자동 병합되지 않습니다. 이미 나뉜 중복 노드는 [노드 병합하기](canvas.md#merging-nodes)나 AI 에이전트 중복 도구로 합칠 수 있습니다.

## 버저닝 {#versions}

Type Pack은 SemVer를 따릅니다. Minor/patch 업데이트는 안전하게 속성을 추가하며, **MAJOR** 업데이트는 타입 이름 변경·제거를 뜻합니다(기존 노드는 저장된 타입 문자열을 유지하며 자동 변환되지 않습니다).

## 참고 {#next-see-also}

- [Properties 패널](properties.md) · [캔버스](canvas.md) · [Type Pack 개발](../develop/typepacks.md)
