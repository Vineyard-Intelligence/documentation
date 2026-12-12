# From a phishing domain to its infrastructure

A smishing message impersonating *Kestrune Post* points to `hxxps://kestrune-redelivery[.]example/redeliver` (seen `2026-11-03`). Goal: identify what else the same operator runs while separating it from shared hosting. *(All names and addresses are [synthetic](index.md#about-the-examples).)*

## Packs to install {#before-you-start}

Install from **Project → Add from Marketplace…** (required Type Packs install automatically):

| Pack | Adds | Needs |
|---|---|---|
| **Infrastructure pivoting** *(Skill Pack)* | Investigation playbook for the AI agent | Nothing |
| **Domain Recon** | DNS records, RDAP registration, crt.sh subdomains | No key |
| **IP Recon** | RDAP IP, Shodan InternetDB, IP Geolocation | No key |
| **IP to ASN (Team Cymru - DoH Based)** | Announcing ASN | No key |
| **CDN / WAF Detection (cdncheck)** | CDN/WAF front check | No key |
| **Shared-Attribute Clustering** | Links nodes sharing registrar, NS, ASN, cert, or favicon | No key (graph-only) |
| **AlienVault OTX** | Passive DNS history | Free OTX API key |
| **Web Recon**, **Ad Tags** *(optional)* | Favicon/header/DOM hashes and tracking IDs | Desktop app (touches target) |

Steps 1–6 query public resolvers and passive intelligence only — none contact the phishing site. Step 7 (**Web Recon** / **Ad Tags**) fetches the page directly from your computer.

## Steps {#steps}

### 1. Seed the domain {#seed}

In **Types**, click **Domain**, enter `kestrune-redelivery.example` (refanged) in `domain_name`, and press Enter. Add a **URL** node for `https://kestrune-redelivery.example/redeliver` if you plan to run step 7. *(For bulk IOCs from a report, use [Paste indicators](../canvas.md#paste-indicators).)*

### 2. Resolve the domain {#resolve}

Select the domain, press **R**, and run **DNS Lookup (A / AAAA / NS / MX)**, **RDAP Domain**, and **Certificate Transparency Subdomains**. Review and apply each run in **Tasks** ([Reviewing changes](../running-plugins.md#reviewing-a-runs-changes)).

Look for:
- **RDAP Domain:** a `created_date` just days before the lure (`2026-10-30`) signals single-campaign infrastructure.
- **A / AAAA / NS / MX:** IP addresses (`203.0.113.47`, `2001:db8:4f2::47`) linked `resolves to` and nameservers (`ns1/ns2.dovrapark-dns.test`) linked `has record`.
- **crt.sh:** issued certificate subdomains (`track.*`, `pay.*`, up to 150) linked `subdomain`.

### 3. Profile the IP addresses {#whose-address}

Select both IPs and run **IP → ASN**, **RDAP IP**, **Shodan InternetDB**, and **Detect CDN/WAF (IP)**:

- If **Detect CDN/WAF (IP)** flags a CDN/WAF front (e.g. Cloudflare), stop pivoting on the IP — use the **Find the origin behind a CDN** starter instead.
- Otherwise inspect the **Autonomous System** (`AS64500`), **Netblock** (`203.0.113.0/24`), and Shodan open ports, CVEs, reverse names, and `shodan_tags`.

### 4. Find neighboring domains {#neighbours}

Run **OTX Passive DNS** on `203.0.113.47` (enter your OTX key in the plugin's **Settings** block).

- Look for domains matching the lure pattern in the same date window (`kestrune-parcel-fee.test`, `kestrune-customs.example`). Dozens of unrelated domains indicate shared hosting.
- Untick OTX's **Update** row on the seed domain if you want to keep DNS Lookup's `resolves to` label.

### 5. Cluster shared attributes {#compare}

Run **RDAP Domain** on the candidate domains, then select them with the seed and run **Shared-Attribute Clustering** (under **Whole-graph / input via form**).

- Read every shared attribute in the link label — a small DNS host's nameservers shared by newly registered look-alike domains is far stronger than a mainstream registrar.
- Clustering links carry the `unassessed` grade (dotted line) because they state a shared attribute rather than a direct observation ([Evidence grades](../properties.md#evidence-grades)).

### 6. Weigh evidence with the AI agent {#ask-the-agent}

Open **Run ▸ Skill packs → Infrastructure pivoting** and pick **Related, or just shared hosting?**. Fill `kestrune-redelivery.example` and `kestrune-parcel-fee.test`, review the drafted prompt, and send.

Look for an explicit assessment of how common each shared attribute is, staged edges labelled with observed facts (never "same operator"), and any hops skipped for lack of plugins.

### 7. Fingerprint the page *(desktop app, optional)* {#fingerprint}

Select the URL node and run **Favicon Hash**, **HTTP Header Hash (HHHash)**, **DOM Structure Hash**, and **Ad Tag Extract** (this contacts the target server).

- Shared **Tracking IDs** are a strong lead (though cloned phishing kits can retain the victim brand's analytics ID).
- Clear selection (**Esc**) and re-run **Shared-Attribute Clustering** to link visually similar favicons (`similar favicon`, ≤10/64 bits difference on perceptual hashes).

## Wrapping up & pitfalls {#pitfalls}

Use the **Summarise the footprint** starter for a hop-by-hop report, save the layout with **View ▸ Saved views**, or export IOCs with **Edit ▸ Copy labels, defanged**. If WHOIS or page content yields a handle or email, continue with [Pivoting on an account or handle](account-pivot.md).

- **CDN fronts and shared hosting are not attribution:** High-overlap registrars, nameservers, and ASNs connect unrelated tenants.
- **Passive DNS and CT logs are historical:** Check `first_seen`/`last_seen` dates; crt.sh lists issued certs, not necessarily live hosts.
- **Keep the agent off victim brands:** Add the impersonated brand's domain (e.g. `kestrunepost.example`) to **Setup → Session scope → Hosts nothing may collect from**.
