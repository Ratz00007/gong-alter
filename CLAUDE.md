# Universal Coding Agent Contract — GONG-ALTER

This repository is synchronized with Ratin's Second Brain in Obsidian:
- **Project Hub**: `10-Projects/gong-alter/gong-alter Hub.md`
- **Knowledge Graph**: `10-Projects/gong-alter/Graph Architecture.md`
- **Visual Canvas**: `10-Projects/gong-alter/gong-alter Architecture.canvas`
- **Memory CLI**: `agent-mem context gong-alter` · `agent-mem recap`

## 1. Cross-Agent Continuity Directive
ALL agents (Freebuff, Antigravity, OpenCode, Claude Code, Hermes, Cursor, Codex, Devin) working in this project MUST maintain context continuity:
1. **On Session Start**: Run `agent-mem context gong-alter` or review the live ledger below.
2. **On Session Conclusion**: Run `agent-mem recap --project gong-alter --agent <your_agent> --title "<title>" --summary "<summary>"` to synchronize subsequent agents.

## Live Cross-Agent Continuity Ledger (Auto-Synced: 2026-12-12 20:19)
> ALL coding agents (Freebuff, Antigravity, OpenCode, Claude Code, Hermes, Cursor, Codex, Devin) MUST review this shared ledger before answering user requests. If the user refers to recent conversations or tasks, this is the canonical history.

- **[2026-12-12] 🤖 `antigravity` on `vakilos-source`**: 2026-12-12 — Live Production Browser E2E Certification & DPDP Erasure Fixes recap
  *Summary*: Executed full real-user browser test plan on https://vakilos-alpha.vercel.app against live Supabase (vakilos). Fixed missing VITE_PUBLIC_APP_URL CSRF 503 block, detached Supabase .rpc binding in verify.functions.ts an...
- **[2026-12-12] 🤖 `antigravity` on `vakilos-source`**: 2026-12-12 — Vercel Production Deployment Live & Verified (vakilos-alpha.vercel.app) recap
  *Summary*: Resolved Vercel TEAM_ACCESS_REQUIRED block by matching local git author email to ratinsharma545@gmail.com (commit cb20e62). Deployed VakilOS to Vercel production (dpl_898tBaLUyz5t2u2TnbAfwU1QbJbU, READY). Verified GET...
- **[2026-12-12] 🤖 `antigravity` on `vakilos-source`**: 2026-12-12 — Live Supabase RLS Verification, Dependency Upgrade (0 HighCritical CVEs) & Vercel Deploy recap
  *Summary*: Verified live Supabase anon isolation, cross-tenant RLS isolation, append-only audit_logs, >1 MiB PDF upload, and DPDP consent_log preservation on user erasure. Upgraded @tanstack/react-start, vite, zod, and vitest to...
- **[2026-12-11] 🤖 `antigravity` on `vakilos-source`**: 2026-12-11 — Provisioned Live Supabase Project (vakilos) & Applied Full Schema recap
  *Summary*: Created Supabase project vakilos (jjcnicxrpfndgeytlxkl) in ap-south-1 under Ratz00007's Org, applied all 33 migrations (31 RLS-enabled tables, 2 private storage buckets, audit hash chain, redacted get_filing_verificat...
- **[2026-12-10] 🤖 `antigravity` on `vakilos-source`**: 2026-12-10 — Path-to-10 Code Completion & Built-Bundle Playwright Certification recap
  *Summary*: Closed remaining code gaps from 2026-12-09 Path-to-10 plan: enforced verified-only review_status and safe escapeOrValue on research.functions.ts, fixed searchProvisions OR fallback in legal-search.server.ts, removed S...
- **[2026-12-09] 🤖 `claude-code` on `vakilos-source`**: 2026-12-09 — Commit and push pending audit docs recap
  *Summary*: Committed and pushed pending audit docs (Hermes code review, expert panel critique, requirements research, design spec and plan updates) and ledger sync to origin/main. No code changed.

- *Unified Memory CLI*: Run `agent-mem context <proj>` or `agent-mem search "<query>"` to load deeper history.
- *Central Vault*: `C:\Users\ratin\Documents\Obsidian Vault`


## 2. Graph Architecture & Core Abstractions
Consult `graphify-out/GRAPH_REPORT.md` or `10-Projects/gong-alter/Graph Architecture.md` for community structure and God Nodes before performing large refactors. Run `graphify update .` after touching code files.
