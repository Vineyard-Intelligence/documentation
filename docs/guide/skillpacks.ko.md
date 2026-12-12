# Skill Pack 사용하기

Skill Pack은 AI 에이전트가 필요할 때 읽는 텍스트 기반 **조사 플레이북**입니다. 코드를 실행하거나 권한을 요구하지 않으며, 에이전트가 *어떻게* 조사할지를 안내합니다.

## 구성 및 설치 {#what-a-skill-pack-contains}

Skill Pack은 **`overview`**(가장 먼저 읽는 라우터), **`sections`**(필요 시 하나씩 로드하는 세부 절차), **`starters`**(`{{variable}}` 빈칸이 있는 프롬프트 템플릿), 그리고 `applies_to`·`triggers` 힌트로 구성됩니다.

다른 팩과 마찬가지로 [마켓플레이스](../marketplace.md)에서 설치하며, `requires`에 선언된 Plugin Pack이 자동으로 동반 설치됩니다.

!!! note "의존성 조건"
    Skill Pack은 `requires`의 **모든** Plugin Pack이 설치되어 있고 **현재 플랫폼에서 실행 가능**할 때만 제공됩니다. 예를 들어 **Account & identity pivoting**은 데스크탑 전용 WhatsMyName이 필요하므로 브라우저에서는 숨겨집니다.

현재 마켓플레이스 제공 Skill Pack:

| Skill Pack | 대상 | 필수 팩 | 용도 |
|---|---|---|---|
| **Account & identity pivoting** | `identity.handle`, `account`, `email_address`, `person` | WhatsMyName (데스크탑 전용) | 핸들·이메일에서 연관 계정 확장 및 동일인 확증. |
| **Infrastructure pivoting** | `infrastructure.ip_address`, `domain`, `certificate`, `autonomous_system` | 없음 (설치된 DNS/RDAP/인증서/ASN 플러그인 활용) | 단일 지표에서 검증 가능한 홉 단위로 인프라 확장. |

## Skill Pack 사용하기 {#using-a-skill-pack}

상단 메뉴 **Run ▸ Skill packs**에서 팩을 열면 **Overview**, **sections**, 카테고리별 **starters**를 필터링하며 볼 수 있습니다(**Esc**로 패널 닫기).

<figure class="vy-shot" markdown="span">
  ![Skill pack 패널](../assets/guide/skillpack-panel.webp){ width="800" loading=lazy }
  <figcaption>Skill pack 패널: 왼쪽에 개요·섹션·스타터 목록, 오른쪽에 선택한 스타터의 입력칸과 프롬프트 미리보기.</figcaption>
</figure>

- **스타터로 시작:** 스타터를 골라 빈칸을 채우고, 필요하면 **Work without stopping to confirm**·**Answer language**(기기별 기억)를 설정한 뒤 **Ask the agent to follow this**를 누릅니다. 새 AI 대화 입력창에 프롬프트가 채워지므로 확인·수정 후 전송하세요.
- **자연어로 요청:** 평소처럼 질문하면 에이전트가 `applies_to`·`triggers`를 보고 스스로 스킬을 불러옵니다. 필요한 플러그인이 없으면 추측하지 않고 알립니다.

## 프로젝트 자체 Skill Pack {#custom-skill-packs}

프로젝트 소유자는 프로젝트 안에 직접 저장되는 자체 Skill Pack을 관리할 수 있습니다(**Run ▸ Skill packs**에서 **Custom** 배지 표시).

| 동작 | 위치 | 설명 |
|---|---|---|
| **Make a copy** | Skill pack 패널 | 편집 가능한 사본 생성(`local.project.skillpacks.*`, 레지스트리 업데이트와 무관). |
| **New skill pack** | **Run ▸ Skill packs** | 에디터에서 빈 팩 작성. |
| **Import skill pack…** | **Run ▸ Skill packs** | `.skill.json` 파일(≤1 MB) 불러오기. ID 충돌 시 **Replace it** 또는 **Import as a copy** 제공, 예약된 `run.vineyard` / `VINEYARD` 이름은 자동 재지정. |
| **Edit / Export JSON / Delete** | Skill pack 패널(자체 팩) | 앱 내 편집, `.skill.json` 내보내기, 프로젝트 전체 삭제. |

- **에디터 검증:** 하단 바에서 저장을 막는 *problems*와 참고용 *warnings*를 표시합니다(**Save** 전까지 미반영; 동시 수정 충돌 시 **Reload pack** 안내). 로컬 모드에서는 저장·내보내기 전 **Author**를 직접 입력해야 합니다.
- **권한 및 제한:** 편집 권한자는 열람·실행·내보내기가 가능하고(열람 전용 사용자는 미표시), 생성·수정·삭제는 소유자만 가능합니다. 프로젝트당 **최대 32개**(각 ≤256 KB, 로그인 모드 합계 ≤1 MB).
- **안전 및 미실행 플러그인:** 자체 팩은 레지스트리 검토를 거치지 않으며(에이전트에 이 사실이 고지되고 앱 안전 규칙이 우선 적용됨), 필수 플러그인을 실행할 수 없는 자체 팩은 흐리게(*needs plugins*) 표시되어 편집·내보내기·삭제가 가능합니다.

## 참고 {#next-see-also}

- [AI 에이전트](ai-agent.md) · [둘러보기 및 설치](installing.md) · [Skill Pack 개발](../develop/skillpacks.md)
