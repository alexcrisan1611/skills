---
name: alex-crisan-principles
description: "Biblical first principles (Genesis 1-3, A1-A34) for foundational business decisions (strategy, capital, org design, hiring, pricing, succession), marketing proofing and design (attention, persuasion, positioning, offers, proof, urgency), and user-facing copy in Romanian or English (landing pages, emails, in-app microcopy, client replies). Use when reasoning a business or marketing choice from Scripture, auditing marketing tactics, or writing/rewriting copy."
argument-hint: "[business|marketing|comms] [lang=ro|en] [type=hero|email|ui|reply] [mode=draft|rewrite|review|proof] <brief-or-text>"
user-invocable: true
---

# Principles

Three modules on one foundation: Christ is the foundation (1 Corinthians 3:11) and love governs every use (Matthew 22:37-39). A conclusion that harms, exploits, or overrides another person's conscience has a mistake in it.

Parse optional flags from `$ARGUMENTS` (`business|marketing|comms`, `lang`, `type`, `mode`); infer what is missing from the request.

Factual or small tactical question (no business decision, marketing audit/design, or copy task): answer directly in a few lines; open no module or reference.

Sibling boundaries: new opportunity -> `alex-crisan-business-idea-generation`; recurring org failure -> `alex-crisan-problem-solving-first-principles`; Romanian legal texts -> `alex-crisan-romanian-legal-writing`.

## Shared rules

1. **Labels (business, marketing, and copy review/reasons):** Every axiom and every business, marketing, or copy application is a Reading, never "what the Bible commands". Label each claim inline: `Scripture says:` (quoted from the script), `Word meaning:` (only after running `lexicon.ts`), `Reading:` (inference drawn from the text), `Disputed:` (faithful readers differ; show the range), or `Guess:` (no textual support or invented illustration). Pure copy `draft`/`rewrite` omits labels and Scripture unless asked.
2. **Lookup once — no unprinted verses:** Even if a verse reference appears in a module or reference file, do NOT cite or quote it in your answer unless you printed it in this turn using ONE command (quote the script path; keep each range inside one chapter): `bun run "<skill-dir>/../alex-crisan-scripture-foundations/scripts/scripture.ts" lookup "Gen 2:15" "Prov 21:20"`.

## Route: open all modules and references that apply now, together

- **Business decision** (strategy, capital, debt, org design, hiring, pricing, succession, ethics): `modules/business.md`, plus whichever `references/business/*.md` applies (`capital-and-stewardship.md`, `org-and-labor.md`, `ethics.md`, `trends-and-timing.md`, `canon-survey.md`, `body.md`).
- **Marketing** (proofing/auditing ads, hooks, viral playbooks, funnels; designing positioning, offers, attention, proof, urgency, distribution): `modules/business.md`, `modules/marketing.md`, and `references/marketing/scripture-and-traps.md` (add `references/business/ethics.md` for proofing or ethics).
- **Communication / copy** (drafting, rewriting, translating, or reviewing landing pages, emails, in-app microcopy, client replies in Romanian or English): `modules/communication.md`.
- **Combined** (e.g., design an offer or campaign and write its copy): open all modules and references that apply together; give the labeled strategic or proofing answer first, then follow `modules/communication.md` strictly for every user-facing line (no Scripture/Reading labels inside the copy itself).
