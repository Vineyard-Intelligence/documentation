# Pivoting on an account or handle

From the [phishing recipe](phishing-domain.md), you found a Telegram handle (`@vardelmoth_ops`) and an email address (`vardelmoth@quillpost.test`). Goal: discover other accounts used by the same operator while ruling out unrelated namesakes. *(All names are [synthetic](index.md#about-the-examples).)*

## Packs to install {#before-you-start}

Work in the **desktop app** (required for WhatsMyName and the Skill Pack) and install from **Project → Add from Marketplace…**:

| Pack | Adds | Needs |
|---|---|---|
| **Account & identity pivoting** *(Skill Pack)* | Corroboration playbook for the AI agent | Co-installs WhatsMyName |
| **WhatsMyName** | Checks ~700 sites for a handle (requests from your PC) | Desktop app |
| **GitHub** | Repos, commit identities, GPG keys, activity hours | GitHub token |
| **PGP Key Lookup** | Public keys and user IDs across key directories | Desktop app |
| **Disposable Email** | Throwaway-mail domain check | No key |
| **Telegram** | Profile lookup without joining | Signed-in Vineyard account |
| **X (Twitter)** | Public profile and recent posts | Desktop app |

## Steps {#steps}

### 1. Seed the handle & email {#seed}

Add a **Handle** node (`handle: vardelmoth_ops`, plus `first_seen_context`) and an **Email Address** node (`email: vardelmoth@quillpost.test`) from **Types**.

### 2. Judge uniqueness before sweeping {#judge-the-crowd}

Common words or first names (`shadow`) match thousands of unrelated users; unusual handles (`vardelmoth_ops`) are worth sweeping.

### 3. Sweep the handle {#sweep}

Run **WhatsMyName Account Search** on the Handle (or Email Address to sweep its local part). Review and apply:
- Creates **Account** nodes linked `same handle` (`recorded` grade — proves an account of that name exists, **not** that it is the same person).

### 4. Inspect the email address {#email}

Run **Disposable Email Check** and **PGP Key Lookup** on `vardelmoth@quillpost.test`:
- Check `is_disposable` (throwaway addresses rarely pivot further).
- Inspect PGP key `user_id_sources` — directories that do not verify email ownership can carry unverified addresses; pivot on any additional verified email addresses in the key's user IDs.

### 5. Profile each candidate {#profiles}

- **GitHub:** Run **GitHub GPG Keys** (verified emails), **Account Repositories**, **Commit Identities** (repo URLs), and **Activity Timeline** (`activity_hours_utc`).
- **X (Twitter):** Run **X Profile** and **X Posts**.
- **Telegram:** Run **Telegram Resolve** on the Handle to get the account it `currently resolves to`.

Look for independent ties: a bio/website linking another account, matching PGP fingerprints, or verified emails — not display names or avatars alone.

### 6. Corroborate pairs with the AI agent {#decide}

Open **Run ▸ Skill packs → Account & identity pivoting**:
- Use **Are these the same person?**, **Rule out a false match**, or **Sort candidates by how well they hold up** to evaluate pairs (the playbook checks attribute rarity, independence, and the single check that would settle open pairs, challenging claims before staging links).
- Or use **Deep-dive one handle** / **Start from an email address** to let the agent run steps 2–6 turn by turn with review.

### 7. Record your conclusion {#record}

When evidence ties two accounts, draw an edge yourself (**⌘-click** / **Ctrl-click**) labelled with the **evidence** (`same PGP key fingerprint`, `bio links this account`), which gets the `asserted` grade ([Evidence grades](../properties.md#evidence-grades)). Keep distinct platform accounts as separate nodes — reserve **Merge nodes…** for duplicates of the exact same entity.

## Wrapping up & pitfalls {#pitfalls}

Use **Summarise what the project establishes** (or **What would settle the open questions?**) to summarize corroborated findings and remaining checks. If a personal domain or mail server surfaces, switch to [Phishing domain to infrastructure](phishing-domain.md).

- **Shared or near-variant handles do not prove identity:** Always inspect the profile (squatters and renamed accounts are common).
- **Telegram usernames change hands:** `currently resolves to` reflects only the current holder; an empty phone lookup does not prove no account exists.
- **Commit emails are self-declared:** Prefer GitHub-verified emails (e.g. GPG keys) over raw commit author headers.
- **Privacy & PII:** Server-hosted projects store collected personal data on the server and share it with collaborators; use the desktop app in [local mode](../modes.md) when PII must stay strictly on your machine (note that the Telegram pack requires a signed-in account).
