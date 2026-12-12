# Investigation recipes

End-to-end walkthroughs showing which packs to install, what to run or ask the AI agent at each step, what to look for, and common pitfalls.

<div class="vy-cardgrid" markdown>

<div class="vy-card" markdown>
### :material-web: From a phishing domain to its infrastructure
Start from one reported domain: inspect its records and host, pivot to neighboring domains, and separate operator-linked assets from shared hosting.
→ [Phishing domain to infrastructure](phishing-domain.md)
</div>

<div class="vy-card" markdown>
### :material-account-search: Pivoting on an account or handle
Start from a handle and email: sweep accounts across platforms, pivot through profiles and keys, and corroborate identity.
→ [Account or handle](account-pivot.md)
</div>

</div>

## About the examples {#about-the-examples}

All domains (`.example`, `.test`), IP/ASN ranges (`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`, `2001:db8::/32`, `AS64496–AS64511`), handles, emails, and organizations in these recipes are synthetic documentation fixtures. None resolve — follow the steps on your own case.

## Prerequisites {#before-any-recipe}

- A project you can edit (only the project owner can install packs — [Browse & install](../installing.md)).
- For AI agent steps: a model and key configured under **Setup → Settings** ([AI agent](../ai-agent.md#the-ai-agent-panel)), ideally keeping **Review everything** or **Review everything (AI-assisted)** enabled while learning.
- Nothing reaches the graph until you apply it in a review ([Reviewing changes](../running-plugins.md#reviewing-a-runs-changes) and [Evidence grades](../properties.md#evidence-grades)).
