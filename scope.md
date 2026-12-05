# Scope Registry

Master index of programs. Detailed scope lives in `targets\<slug>\TARGET.md` and must be
copied **verbatim** from the program page (including out-of-scope clauses).

| Program | Platform | Target folder | Scope verified | Status |
|---------|----------|---------------|----------------|--------|
| Glia Bounty Program | Direct (email) | `targets\glia-com` | 2026-11-30 | **Blocked** — supplied URL (`www.glia.com`) is excluded (Webflow-hosted) |

> `www.glia.com` is explicitly out of scope for Glia's program. Burp scope includes
> `glia.com` + subdomains, but Burp scope is not authorization. See
> `targets\glia-com\TARGET.md` for the verbatim program rules.

## Baseline rules of engagement

Check these for every program and note deviations in the target's `TARGET.md`:

- [ ] Written authorization / program policy available and saved (link + date).
- [ ] Exact in-scope asset list copied verbatim (domains, wildcards, apps, APIs, mobile).
- [ ] Out-of-scope list copied verbatim (e.g. third-party SaaS, marketing sites, staff accounts).
- [ ] Rate limits and prohibited techniques noted (Do not: DoS, brute force without permission, spam, social engineering).
- [ ] Required researcher header or identifier (if the program asks for one).
- [ ] Test accounts / tenant isolation rules understood.
- [ ] Reporting channel and duplicate policy known.
- [ ] Data-handling rules understood (no exfiltration beyond PoC minimum, delete after triage if asked).

## Authorization reminder

If an asset is not explicitly listed as in scope, treat it as **out of scope**.
Wildcard scope does not automatically include third-party-hosted services or acquired
companies unless the program says so.
