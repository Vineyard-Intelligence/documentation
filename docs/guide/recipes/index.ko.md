# 조사 레시피

설치할 팩, 단계별 실행 및 AI 에이전트 질의, 결과에서 볼 지점, 흔한 함정까지 조사의 처음과 끝을 따라가는 실습 가이드입니다.

<div class="vy-cardgrid" markdown>

<div class="vy-card" markdown>
### :material-web: 피싱 도메인에서 인프라까지
신고된 도메인 하나에서 출발해 레코드·호스트를 확인하고, 이웃 도메인으로 피벗하며 공유 호스팅과 동일 운영자를 구분합니다.
→ [피싱 도메인에서 인프라까지](phishing-domain.md)
</div>

<div class="vy-card" markdown>
### :material-account-search: 계정·핸들 피벗
핸들과 이메일에서 출발해 플랫폼 전반의 계정을 탐색하고, 프로필과 키로 피벗해 동일인 여부를 확증합니다.
→ [계정·핸들 피벗](account-pivot.md)
</div>

</div>

## 예제 데이터 안내 {#about-the-examples}

레시피에 등장하는 도메인(`.example`, `.test`), IP·ASN 대역(`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`, `2001:db8::/32`, `AS64496–AS64511`), 핸들·이메일·조직명은 모두 문서용 가상 데이터입니다. 실제로 해석되지 않으므로 본인 사건에 대입해 따라하세요.

## 시작 전 준비 {#before-any-recipe}

- 편집 권한이 있는 프로젝트(팩 설치는 프로젝트 소유자만 가능 — [둘러보기 및 설치](../installing.md)).
- AI 에이전트 단계용 모델·키 설정(**Setup → Settings**, [AI 에이전트](../ai-agent.md#the-ai-agent-panel)). 익숙해지기 전에는 **Review everything** 또는 **Review everything (AI-assisted)** 유지를 권장합니다.
- 모든 결과는 검토에서 적용해야 그래프에 반영됩니다([변경 사항 검토](../running-plugins.md#reviewing-a-runs-changes), [증거 등급](../properties.md#evidence-grades)).
