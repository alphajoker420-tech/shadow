# Bug Bounty Workspace

Personal workspace for **authorized** bug-bounty and pentest work.

> Only test assets you are explicitly authorized to test. Record the program scope in
> `targets\<target>\TARGET.md` **before** any active testing. If scope is unclear, stop and ask.

## Layout

```
bugbountyGilla\
├─ scope.md                  Master index of programs + baseline rules of engagement
├─ notes\
│  └─ methodology.md         Hunting loop, validation gates, working rules
├─ targets\
│  ├─ _template\             Skeleton copied for every new target
│  └─ <target>\              One folder per program / asset set
│     ├─ TARGET.md           Scope, RoE, credentials refs, activity log
│     ├─ recon\              subdomains / hosts / urls / ports / screenshots / raw
│     ├─ findings\           inbox (unvalidated) + validated
│     ├─ evidence\           screenshots, HAR, raw requests (never committed)
│     └─ reports\            drafts + submitted
├─ payloads\                 Reusable payload notes and wordlist pointers
├─ scripts\                  New-Target.ps1, Recon.ps1
├─ loot\                     Harvested secrets / credentials (gitignored)
├─ logs\                     Tool transcripts
└─ archive\                  Dead ends and old snapshots
```

## Quick start

```powershell
cd G:\bugbountyGilla

# 1. Create a target folder
.\scripts\New-Target.ps1 -Name "example.com"

# 2. Fill targets\example-com\TARGET.md with the program scope BEFORE testing

# 3. Passive-first recon
.\scripts\Recon.ps1 -Domain example.com -PassiveOnly

# 4. Full recon (adds port scan + crawl)
.\scripts\Recon.ps1 -Domain example.com

# 5. Optional: run nuclei templates against discovered URLs
.\scripts\Recon.ps1 -Domain example.com -Nuclei
```

Installed tooling is on `PATH` (`C:\Users\DARK-SHADOW\tools\bin`):
`subfinder`, `dnsx`, `httpx`, `naabu`, `katana`, `gau`, `waybackurls`, `nuclei`, `ffuf`, `amass`.

## Conventions

- One folder per target: lowercase slug, e.g. `targets\acme-com`.
- Finding IDs: `F-001`, `F-002`, ... with file name `F-001-short-title.md`.
- Evidence IDs mirror finding IDs: `evidence\screenshots\F-001-01.png`.
- Never paste live credentials, cookies, or other users' PII into notes. Reference the
  password-manager entry instead.
- Status flow: `recon → hunting → validating → reported → triaged → paid/closed`.

## House rules

1. Scope check before every active scan or exploit attempt.
2. Reproduce a finding 3 times from scratch before writing it up.
3. A finding needs proven security impact — no best-practice noise.
4. After 3 identical failed attempts, stop and change approach.
5. Redact session cookies and other users' PII in every screenshot / HAR.

## Optional git

```powershell
git init
```

`.gitignore` already excludes evidence, loot, logs, and common secret formats.
