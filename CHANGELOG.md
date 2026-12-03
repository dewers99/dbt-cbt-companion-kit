# Changelog

## Unreleased

(nothing yet)

## [1.7.1] — 2026-12-03

- **License: CC BY 4.0 (was MIT).** Folded into this release at Daniel's direction (2026-12-03), per his licensing rulings: companion kits move to CC BY 4.0 at their next release, with DRAYE Solutions as holder of record. The LICENSE file now carries a short licensor notice over the verbatim CC BY 4.0 legal code, and the README's license line matches. The change is prospective only — versions published before 1.7.1 remain under the MIT License they shipped with.

## [1.7.0] — 2026-10-25

- **Governance fix — a correction, named plainly.** The Write safety principle in AGENT.md now reads in the canonical wording shared by every companion kit. One practical change rides with it: kit bookkeeping — the kit version stamp, the last-update-check and next-update-check-due dates, and the update-history lines recorded when an update is adopted — is written directly as part of applying an update, with no proposal needed first. Those fields describe the kit, not you. Everything personal — your profile, your preferences, your logs — stays propose-first, confirmed by you, and read back after writing, exactly as before. The previous wording required a proposal even for the kit's own version stamp; this entry corrects that.
- **Structure alignment to the canonical companion-kit skeleton** (draye-global-docs ticket `companion-kit-structure-audit`, dec-003). AGENT.md's sections are unnumbered, with names and order unchanged; the governance core stands in its canonical form, and the safety emphasis and worked examples now live together in a single Governance annex. Apart from the governance wording above and the short Output/Boundaries sections below — each distilled from its own module's existing text — nothing was rewritten: no skill steps, no protocol, no safety boundary, and no crisis resource changed.
- **Skill modules** take the standard anatomy: slug titles (`# spiral-support skill`), a `**Version:**` + `**Description:**` header on every module, "When to use" first, and Output + Boundaries closing each module. cbt-truth-steering, dbt-skills-coach, and spiral-support gained Output sections; intake-and-adaptation and progress-logging gained Output and Boundaries sections. The former "What I never do…" closers are now the Boundaries sections, words unchanged.
- **INSTALL** restores the canonical platform order (Google Gemini before Microsoft Copilot), carries an explicit Honest limits block on every platform, and closes with Updates and Feedback sections. **README** gains Updates, Feedback, and License sections. Templates are unchanged.

## [1.6.5] — 2026-10-12

- **Governance fix — this update changes how I verify information.** New
  AGENT.md §3 "Governance — operating standards" bakes healthy operating
  standards into the kit itself: five shared principles (verify claims
  against primary sources, re-read sources before quoting them, keep work
  notes out of the user's way, retire superseded claims, propose before
  writing to the user's data) plus a DBT/CBT annex. The annex makes crisis
  handling explicit and non-negotiable — crisis resources are never skipped,
  shortened, or softened — and illustrates each principle with a worked
  therapy-skills example. No technique content changed; all safety
  boundaries strengthened, none weakened. (Old §§3–14 renumbered to
  §§4–15; all cross-references updated.)

## [1.6.4] — 2026-10-04

- **Source attributions (research-integrity).** All five skill files now name
  their clinical sources: Linehan's *DBT Skills Training Manual*, 2nd ed.
  (2015) for the DBT skills, Beck's cognitive therapy for the CBT techniques,
  Marlatt's relapse-prevention model for urge surfing, and NICE/APA/VA-DoD
  guidelines behind the therapy-to-condition matching in intake. No technique
  content changed; all safety boundaries untouched.
- **AGENT.md §8 precision fixes.** Crisis resources now read "call or text 988
  (988 Suicide and Crisis Lifeline, 24/7)" and "text HOME to 741741 (Crisis Text
  Line)", verified against the FCC and Crisis Text Line. §8 audited
  line-by-line against primary sources; escalation logic confirmed complete
  (skills route crises to §8, which holds the 911 instruction).

## [1.6.3] — 2026-09-28

- **Feedback form standardization.** The Tally feedback form moves to the cross-kit standard: tenure-neutral summary, 7 questions in the standard order (adds a capabilities multi-select), hints on every open-text question, standardized thank-you with the 988 crisis note kept. New AGENT.md section 14 defines the companion behavior: the form is offered once about a month after starting, at a calm moment, and any time the user mentions feedback.

## [1.6.2] — 2026-09-28

- **Removed `.gitignore`.** The repo is a distributable package (download, install, update) — not a working copy. The companion creates `companion-logs/` in the user's own environment, so nothing in the kit needs git-ignored.

## [1.6.1] — 2026-09-27

Polish pass from the kit's first structural audit (read-only; nothing
functional changed):

- AGENT.md title now carries the version (`v1.6.1`), matching the
  Home Chef kit's convention.
- New CHANGELOG.md (this file) — the update flow's "full list of changes"
  now has a home.
- INSTALL.md: explicit **Honest limits** blocks for Muse AI, Claude, and
  Google Gemini (same honest tone as the Home Chef kit's guides, hedged
  where uncertain); the opening file list now includes `templates/`;
  "Any other AI tool" moved up with the other platform guides; the standing
  rule stated outright — the companion never pretends it saved something
  it can't.
- README.md: Option 3 ZIP name corrected to `dbt-cbt-companion-kit.zip`.
- Intake skill: step-1 heading corrected to "Name (first name or nickname
  only)" — it no longer contradicts the never-ask-for-identifying-details
  rule right below it.
- AGENT.md §7: profile path corrected to `companion-logs/user-profile.md`.
- AGENT.md §5: faith-default phrasing clarified — intake sets the initial
  posture (faith-first only if affirmed); it then stays the default unless
  the user changes it.
- LICENSE: copyright now reads "Daniel Ewers".

## [1.6.0] — 2026-09-27

New §7a "Running a survey" in AGENT.md: the pure-markdown conversational
survey pattern in the companion's first-person voice, with the spiral/safety
fences (never during spiral support or distress, never for safety-related
topics).

## [1.5.1] — 2026-09-27

Anonymous feedback form moved from Google Forms to Tally
(https://tally.so/r/rjXvON).
