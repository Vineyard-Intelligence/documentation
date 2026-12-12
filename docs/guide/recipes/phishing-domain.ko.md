# 피싱 도메인에서 인프라까지

*Kestrune Post* 택배를 사칭한 스미싱이 `hxxps://kestrune-redelivery[.]example/redeliver`(`2026-11-03` 관측)로 유도합니다. 목표는 공유 호스팅 잡음을 걸러내고 같은 운영자의 연관 인프라를 식별하는 것입니다. *(모든 이름과 주소는 [가상 예제](index.md#about-the-examples)입니다.)*

## 설치할 팩 {#before-you-start}

**Project → Add from Marketplace…**에서 설치합니다(필요한 Type Pack은 자동 동반 설치).

| 팩 | 기능 | 요구 사항 |
|---|---|---|
| **Infrastructure pivoting** *(Skill Pack)* | AI 에이전트용 인프라 조사 플레이북 | 없음 |
| **Domain Recon** | DNS 레코드, RDAP 등록 정보, crt.sh 서브도메인 | 키 불필요 |
| **IP Recon** | RDAP IP, Shodan InternetDB, IP 위치 | 키 불필요 |
| **IP to ASN (Team Cymru - DoH Based)** | IP의 소속 ASN 조회 | 키 불필요 |
| **CDN / WAF Detection (cdncheck)** | CDN/WAF 앞단 판별 | 키 불필요 |
| **Shared-Attribute Clustering** | 등록기관·NS·ASN·인증서·파비콘 공유 노드 연결 | 키 불필요(그래프 전용) |
| **AlienVault OTX** | 패시브 DNS 이력 | 무료 OTX API 키 |
| **Web Recon**, **Ad Tags** *(선택)* | 파비콘·헤더·DOM 해시 및 추적 ID | 데스크탑 앱(대상 직접 접속) |

1~6단계는 공개 리졸버·패시브 인텔리전스만 조회하며 피싱 사이트에 접속하지 않습니다. 7단계(**Web Recon** / **Ad Tags**)는 사용자 PC에서 페이지를 직접 요청합니다.

## 단계별 진행 {#steps}

### 1. 도메인 등록 {#seed}

**Types**에서 **Domain**을 클릭하고 `domain_name`에 `kestrune-redelivery.example`(복원된 형태)을 입력합니다. 7단계를 실행할 예정이면 **URL** 노드(`https://kestrune-redelivery.example/redeliver`)도 추가합니다. *(보고서의 대량 IOC는 [지표 붙여넣기](../canvas.md#paste-indicators)를 사용하세요.)*

### 2. 도메인 해석 {#resolve}

도메인을 선택하고 **R**을 눌러 **DNS Lookup (A / AAAA / NS / MX)**, **RDAP Domain**, **Certificate Transparency Subdomains**를 실행한 뒤 **Tasks**에서 검토·적용합니다([변경 사항 검토](../running-plugins.md#reviewing-a-runs-changes)).

확인할 점:
- **RDAP Domain:** 스미싱 관측 며칠 전의 `created_date`(`2026-10-30`)는 단일 캠페인용 신규 도메인의 전형입니다.
- **A / AAAA / NS / MX:** `resolves to`로 연결된 IP(`203.0.113.47`, `2001:db8:4f2::47`)와 `has record` 네임서버(`ns1/ns2.dovrapark-dns.test`).
- **crt.sh:** `subdomain`으로 연결된 인증서 발급 서브도메인(`track.*`, `pay.*`, 최대 150개).

### 3. IP 소유권 확인 {#whose-address}

두 IP를 선택해 **IP → ASN**, **RDAP IP**, **Shodan InternetDB**, **Detect CDN/WAF (IP)**를 실행합니다.

- **Detect CDN/WAF (IP)**가 Cloudflare 같은 CDN/WAF를 표시하면 IP 피벗을 멈추고 **Find the origin behind a CDN** 스타터를 사용하세요.
- 일반 호스팅이면 **Autonomous System**(`AS64500`), **Netblock**(`203.0.113.0/24`), Shodan 포트·CVE·태그를 확인합니다.

### 4. 이웃 도메인 탐색 {#neighbours}

`203.0.113.47`에서 **OTX Passive DNS**를 실행합니다(플러그인 **Settings**에 OTX 키 입력).

- 같은 시기에 유사 패턴으로 묶이는 도메인(`kestrune-parcel-fee.test`, `kestrune-customs.example`)을 후보로 추립니다. 무관한 도메인이 수십 개면 공유 호스팅입니다.
- 시드 도메인에 DNS Lookup의 `resolves to` 라벨을 유지하려면 OTX의 **Update** 행은 체크 해제하세요.

### 5. 공유 속성 클러스터링 {#compare}

후보 도메인에 **RDAP Domain**을 실행한 뒤 시드와 함께 선택해 **Shared-Attribute Clustering**(**Whole-graph / input via form**)을 실행합니다.

- 라벨의 모든 공유 속성을 확인하세요. 대형 등록기관보다 소규모 DNS 호스트 네임서버와 동시기 등록 조합이 훨씬 강한 단서입니다.
- 클러스터링 링크는 직접 관측이 아니라 공유 속성 표시이므로 `unassessed` 등급(점선)으로 반영됩니다([증거 등급](../properties.md#evidence-grades)).

### 6. AI 에이전트로 근거 평가 {#ask-the-agent}

**Run ▸ Skill packs → Infrastructure pivoting**에서 **Related, or just shared hosting?** 스타터를 고르고 `kestrune-redelivery.example`과 `kestrune-parcel-fee.test`를 입력해 질문합니다.

각 공유 속성의 희소성 추정, 결론("동일 운영자") 대신 관측 사실로 라벨링된 엣지, 미설치 플러그인으로 건너뛴 홉 안내를 확인하세요.

### 7. 페이지 핑거프린팅 *(데스크탑 앱, 선택)* {#fingerprint}

URL 노드에서 **Favicon Hash**, **HTTP Header Hash (HHHash)**, **DOM Structure Hash**, **Ad Tag Extract**를 실행합니다(대상 서버에 직접 접속).

- 공유 **Tracking ID**는 강한 단서지만 복제된 피싱 키트에 사칭 브랜드의 분석 ID가 그대로 남을 수 있습니다.
- 선택을 해제(**Esc**)한 뒤 **Shared-Attribute Clustering**을 다시 실행하면 유사 파비콘(`similar favicon`, 퍼셉추얼 해시 64비트 중 ≤10비트 차이)이 연결됩니다.

## 마무리 및 주의사항 {#pitfalls}

**Summarise the footprint** 스타터로 홉별 요약을 생성하고, **View ▸ Saved views**로 배치를 저장하거나 **Edit ▸ Copy labels, defanged**로 티켓용 IOC를 복사합니다. 등록 정보나 페이지에서 핸들·이메일이 나오면 [계정·핸들 피벗](account-pivot.md)으로 이어가세요.

- **CDN 앞단과 공유 호스팅은 귀속 근거가 아닙니다:** 대형 등록기관·네임서버·ASN은 무관한 사이트가 함께 씁니다.
- **패시브 DNS와 CT 로그는 과거 기록입니다:** `first_seen`/`last_seen` 날짜를 확인하세요.
- **사칭 대상 브랜드 보호:** 사칭된 정상 도메인(`kestrunepost.example`)은 **Setup → Session scope → Hosts nothing may collect from**에 추가해 수집을 차단하세요.
