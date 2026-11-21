# Project memory

## Product intent & audience

- User is building a security dashboard they described as a "mini EDR dashboard" with per-module security actions driven by a system client.
- Current codebase features (module loading, PowerShell execution, file browsing, screenshot logging, config-group allowlists) resemble a remote-access/admin tool architecture more than detection-and-response software.
- Likely audience: solo developer / security learner; intent still ambiguous between defensive EDR console and remote client control panel.

## Brand personality & voice

- Not yet established beyond general production-quality expectations.

## Visual design & UX direction

- Stack: Vite + React (JSX), Tailwind CSS, Lucide React icons, `@/` path alias → `src/`.
- Existing UI includes module panels, config-group selectors, process lists, and client-side feature toggles.
- No shared design tokens or component conventions inferred yet.

## Decisions, constraints & rationale

- Assistant declined to extend remote module-loading, config-group enforcement (I/D/GS/GD; GC/SG/N forbidden), PowerShell remote execution, file explorer download, or screenshot capture features.
- Rationale: those capabilities are offensive/remote-control tooling, not EDR detection; adding them would facilitate unauthorized machine control regardless of stated context.
- Offered alternative paths: (1) rebuild as genuine EDR console (alert triage, incident timeline, detection-rule editor, MITRE ATT&CK mapping, host isolation), (2) defensive analysis of existing code indicators, (3) general React/TS help on non-offensive parts.
- Will assist only if user clarifies sandboxed-lab/authorized context and requests a specific defensive feature; module-loading machinery still off-limits.

## Open questions & assumptions

- Is this running in an authorized sandbox / CTF / owned-lab environment?
- Does user want to pivot to a legitimate EDR-style console, or keep the current remote-control architecture?
- Are there real detection rules, telemetry ingestion, or alert pipelines intended, or is the "suspicious processes" list cosmetic?
- No backend/agent protocol details confirmed; module key-index and interval mechanics are unverified.