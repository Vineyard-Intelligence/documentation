# Working with Type Packs

A **Type Pack** is a JSON bundle defining the **node entity types** your graph recognizes (IP addresses, domains, malware, people, etc.). Edges carry no type — relationships use free-text labels.

## What a Type Pack provides

Each entity type defines:

- **`label_property`** (and optional `label_template`) — the field(s) shown as the node's canvas label.
- **Properties & validation** — named fields with declared types, allowed enum choices, regex patterns, and numeric ranges. Invalid edits are rejected in the [Properties panel](properties.md). Nodes can also hold extra undeclared fields.
- **`icon` and `color`** — visuals used on the canvas and in panels.

## Installing & creating nodes

Install Type Packs from the [Marketplace](installing.md). Installed types appear in the **Types** panel grouped by category (one pack can populate multiple categories), with a **Search types…** filter at the top. Click a type to add a new placeholder node and select it immediately. Hidden types appear dimmed.

<figure class="vy-shot" markdown="span">
  ![Types panel with the ip_address tooltip](../assets/guide/types-panel.webp){ width="410" loading=lazy }
  <figcaption>The Types panel groups types by category; hovering one shows its description, category and type pack.</figcaption>
</figure>

## Reference Type Packs

Official Type Packs share one qualified `category.name` namespace and can be mixed freely across edges:

| Pack | Categories | Types | Models |
|---|---|---|---|
| **Infrastructure** | `infrastructure`, `web` | 15 | IPs, domains, hosts, ASNs, netblocks, DNS/WHOIS, TLS certs, SSH keys, technologies, URLs, HTTP/favicon/DOM hashes, tracking IDs |
| **Threat** | `threat` | 10 | STIX-aligned malware, threat actors, indicators, campaigns, operations, vulnerabilities |
| **Identity** | `identity` | 7 | People, organizations, accounts, handles, emails, phone numbers |
| **Financial** | `financial` | 2 | Exchanges/VASPs and bank accounts |
| **Cryptocurrency** | `cryptocurrency` | 4 | Multi-chain addresses, transactions, tokens, and non-custodial services |
| **Endpoint** | `endpoint` | 6 | Host / DFIR artifacts (processes, files, registry keys, etc.) |
| **Geospatial** | `geo` | 3 | Places and physical context |
| **Social Media** | `social` | 5 | Platform-agnostic accounts, posts, hashtags, groups, media |
| **Telegram** | `telegram` | 4 | Accounts, channels, supergroups, posts |

### Pack notes

- **Infrastructure (`infrastructure.*`, `web.*`):** Supports internationalized domain names (Unicode and punycode fold to the same domain). `infrastructure.certificate` keys on SHA-256 while optionally storing `fingerprint_sha1` for SHA-1 blocklists. `web.favicon_hash` stores search-engine hashes (MMH3, MD5, SHA-256) plus perceptual `phash`/`dhash` for visual similarity clustering.
- **Financial (`financial.bank_account`):** Identified by `bank_code` + `account_identifier` (no spaces or hyphens; use the national bank code such as Korea's 3-digit code or SWIFT/BIC, or leave empty for IBAN). Includes fraud-report fields (`fraud_registration`, `payment_suspended_at`, `report_channels`, `status_checked_at`, `status_source`). Leave `account_holder` blank if the case does not need PII sent to your AI provider.
- **Cryptocurrency (`cryptocurrency.*`):** Identified by `network` + address/hash (`network` + `address` + `memo` for addresses), so the same string on two chains never merges. Use `evm` or `unknown` until the chain is established (then link with `same address on`). Custodial exchanges belong in `financial.exchange`; `balance`/`fee` are stored as exact decimal strings. Hex/bech32/CashAddr/TON-raw values match case-insensitively while Base58 addresses match verbatim.
- **Endpoint (`endpoint.*`):** Hostnames, usernames, and command lines are stored as node fields — use the desktop app in [local mode](modes.md) if host artifacts must stay off the server.

## Identity & de-duplication

When a plugin or the AI agent creates a node, VINEYARD de-duplicates by **qualified type + identity fields** (`identity_properties` if declared — e.g. `username` + `platform` for `identity.account`, `bank_code` + `account_identifier` for `financial.bank_account` — otherwise `label_property`), merging properties while keeping the existing spelling.

- Normalization folds case-insensitive fields, IDNA/punycode domains, RFC 5952 IPv6, URLs (keeping path case), and hex/bech32 crypto addresses.
- Types keyed on non-unique names (`identity.person`, `identity.organization`) merge if labels match — add a qualifier (e.g. `John Smith (DOB 1990)`) to keep distinct people apart.
- Nodes added manually are never auto-merged; merge existing duplicates via [Merging nodes](canvas.md#merging-nodes) or the AI agent's duplicate tools.

## Versioning

Type Packs use SemVer. Minor/patch updates add optional fields safely; **MAJOR** updates rename or remove types (existing nodes keep their stored type string unconverted).

## See also

- [The Properties panel](properties.md) · [The canvas](canvas.md) · [Developing Type Packs](../develop/typepacks.md)
