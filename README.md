# Career Studio | Interview Coach

**Modern Career Coach · Tell Me About Yourself (TMAY)**  
*Build confidence. Own your story.*

**Release status:** V2 public preview · December 2026

**[Launch the free Interview Coach](https://coryjburk.github.io/intv-tmay/)** | [User manual](USER_MANUAL.md)

Career Studio is a browser-based interview coaching tool that helps candidates turn their experience into a focused, relevant introduction. It combines a four-part answer framework, a guided script builder, typed or spoken practice, structured feedback from an external AI assistant, and personal progress tracking.

Career Studio is free to use. No Career Studio account, application backend, API key, or build step is required. AI feedback requires a separate external AI assistant, which may require an account or have usage limits or fees. Typed practice and the answer builder do not require an AI service. This public preview is for individual practice and coaching, not validated hiring assessment.

## Quick start

1. Open the [free live tool](https://coryjburk.github.io/intv-tmay/) in a modern browser. For a local copy, download `index.html` from this repository and open it.
2. Select **Build my answer** or **Practice now**.
3. Draft, type, paste, or speak an answer to “Tell me about yourself.”
4. Create a coaching prompt and submit it to your preferred external AI assistant.
5. Paste the response back, optionally record the score, and review **My progress**.

For detailed candidate instructions, see [USER_MANUAL.md](USER_MANUAL.md).

The [original TMAY deployment](https://coryjburk.github.io/tmay/) is a separate legacy build. This repository hosts the independent V2 public preview.

## Product features

| Area | Capability |
|---|---|
| Overview | Action-first onboarding, practice shortcuts, session summary |
| Build your answer | Four guided fields, optional target role, live draft, word count and estimated duration, local draft persistence |
| Practice & feedback | Typed/pasted answers or browser speech recognition; word count, potential fillers, measured duration and pace when available |
| AI coaching | Versioned prompt, target-role context, external assistant shortcuts, staged answer snapshot, score extraction and optional provider label |
| My progress | Saved transcripts and feedback, SVG score chart, rubric/track/provider filters, comparable-score change, JSON import/export |
| Learn the framework | Four scoring dimensions, four example career scenarios, delivery guidance |

## Coaching methodology

| Dimension | Weight |
|---|---:|
| Opening hook | 10 |
| Professional headline | 30 |
| Evidence of impact | 30 |
| Future alignment | 30 |
| **Total** | **100** |

Rubric version: `TMAY-rubric-v2.0`. Gratitude is optional, qualitative outcomes are accepted, and the AI is instructed not to invent achievements or infer posture or vocal confidence. The prompt no longer anchors first attempts to a predetermined score range. Delivery metrics are unscored: target 60-90 seconds and 130-150 words per minute. Potential filler matches are context-insensitive and should be reviewed, not treated as errors.

AI-generated scores are coaching indicators, not validated measures of hiring readiness. Compare only similar answers using the same rubric, track, and provider/model where possible. The current provider field records a provider category, not a separate model identifier.

## Architecture and deployment

The preview is a single HTML file with embedded CSS and vanilla JavaScript. The chart uses native SVG; no Chart.js CDN or external JavaScript dependency is required. External AI services and browser speech recognition are separate services and may require internet access.

### Local preview

Download and open `index.html` directly for typed practice. Browser storage, clipboard access and microphone permissions can behave differently on local files. Use an HTTPS-hosted preview for realistic browser testing.

### GitHub Pages deployment

- Repository: [coryjburk/intv-tmay](https://github.com/coryjburk/intv-tmay)
- Entry point: `index.html` in the repository root
- Public URL: https://coryjburk.github.io/intv-tmay/

To maintain the site, edit `index.html` and update `README.md` and `USER_MANUAL.md` together. Check **Settings > Pages** for the configured publishing source; after a change, confirm the Pages deployment completes and test the public URL. Use a review branch for larger changes and preserve a known-good version for rollback. The live URL is the preferred way to use the tool; opening `index.html` locally may affect clipboard, storage or microphone behavior.

```text
intv-tmay/
  index.html
  README.md
  USER_MANUAL.md
```

## Data and persistence

The V2 preview uses two localStorage keys:

- `career-studio-tmay-v2-draft`: object containing `role`, `hook`, `headline`, `reel`, `future`.
- `career-studio-tmay-v2-history`: array of full practice records, newest first.

Each saved record contains `dateISO`, `track`, `target`, `transcript`, `feedback`, `score` (integer 0-100 or null), `provider`, `rubricVersion`, `duration`, `wpm`, `fillers`, `wordCount`, and `measured`.

The prompt freezes a snapshot of the answer and metrics at creation time. Editing the answer later does not change that snapshot; generate a new prompt to evaluate the revised answer. Feedback is stored with the staged snapshot.

History exports use the following structure:

```json
{
  "tool": "career-studio-tmay",
  "version": 2,
  "exportedAt": "ISO-8601 timestamp",
  "history": []
}
```

Import accepts a history bundle or a plain array, rejects files above 10 MB, validates required transcript, feedback, date and score fields, normalizes records, and skips duplicates based on date, transcript and score. Invalid records are skipped with a summary. Imported content is rendered as text rather than HTML.

### Legacy compatibility

Original TMAY full-history exports can be imported when records satisfy the V2 validation rules. Legacy rubric versions remain distinct; missing provider labels become `Unspecified`. Legacy standalone `scoreLog` points are not migrated. V2 uses one history store, so deleting a session also removes its chart point; the original separate chart-only clear is not present. The V2 storage keys do not automatically read the original keys. Preserve original exports before migrating.

If browser storage fails, history remains in memory for the current page session; export it before closing or reloading. Drafts are not included in the history export.

## Privacy and security

- The application has no own backend, account system, or analytics integration. It does not save audio recordings.
- Browser speech recognition may transmit audio to the browser vendor for transcription. Typed practice avoids microphone transcription.
- Copying a prompt into ChatGPT, Claude, Gemini or another AI service shares its contents with that service under its own policies. Review and remove sensitive details first.
- Drafts and saved history are stored in the current browser when storage is available. They are not encrypted by the application and are not synchronized across devices. Avoid shared devices for confidential practice.
- JSON exports contain transcripts and feedback; handle them as potentially sensitive files.

## Maintainer reference

| Change | Search in the HTML |
|---|---|
| Brand and colors | `<title>`, header/footer text, CSS `:root` |
| Navigation | `go`, `data-go`, panel IDs |
| Builder | `fields`, `draft`, `updateDraft` |
| Rubric and AI output | `RUBRIC`, `makePrompt` |
| Speech and metrics | `Speech`, `setMode`, `metrics`, `fillerCount` |
| Prompt snapshot and saving | `pending`, `generate`, `save` |
| History and chart | `KEY`, `persist`, `renderProgress`, `renderChart` |
| Import validation | `validEntry`, `normalize`, `import-file` |
| Examples and tracks | `examples`, `tracks`, `colors` |

When changing scoring anchors, increment the rubric version and preserve old records. Keep the framework, builder guidance, prompt and manual consistent. Do not silently compare scores from different rubric versions.

### Brand tokens

| Token | Value |
|---|---|
| Navy | `#172C45` |
| Primary blue | `#2365D1` |
| Teal accent | `#13A89E` |
| Canvas | `#F5F7FA` |
| White | `#FFFFFF` |

Career Studio is a working brand name, not a trademark-cleared identity. The Modern Career Coach direction uses a light interface, system sans-serif typography, plain language and clear action hierarchy.

## Release checklist and known limitations

- [ ] Verify live microphone capture, permission denial, recognition interruptions and stopping on supported browsers; V2 does not implement the original automatic recognition restart after silence.
- [ ] Verify typed practice, editing invalidates measured timing, and the 60-90 second / 130-150 WPM thresholds.
- [ ] Verify clipboard fallback and external AI links on HTTPS and local files.
- [ ] Verify score parsing, optional scores, staged-answer integrity and storage across reloads.
- [ ] Verify import/export, duplicates, invalid entries, legacy imports and storage failures.
- [ ] Verify chart filters, deletion, and comparable-score change. Chart displays up to the latest 40 matching scored sessions.
- [ ] Test desktop/mobile layouts, keyboard navigation, screen readers and contrast.
- [ ] Calibrate AI feedback with human coaches and representative candidates.
- [ ] Confirm IP ownership, branding rights and privacy language for continued public distribution.

Prototype testing and a December 2026 recheck of the repository-matched HTML covered draft generation, typed practice, prompt creation, score extraction, feedback saving, chart calculations and duplicate import using simulated browser storage. A Chromium viewport check found no horizontal page overflow at 320, 375, 390, 768 and 1440 pixels. Live microphone, hosted persistence, full legacy parity and formal accessibility compliance remain unverified. No automatic AI integration, accounts, institutional reporting or cross-device sync is implemented.

## Roadmap

1. Complete hosted browser QA, including microphone recovery, storage, keyboard access and mobile usability.
2. Reduce external AI handoff friction and add a useful no-AI practice path.
3. Pilot with candidates and career coaches; measure time to first feedback, completion, repeat practice and human-reviewed improvement using voluntary, privacy-conscious methods.
4. Refine rubric consistency and accessibility based on evidence.
5. Keep the core tool free and account-free; consider additional free career resources only after validating this experience.

## Attribution and release rights

Based on the original TMAY Interview Playbook developed by Cory Burk for the Full-Time MBA Program, David Eccles School of Business, University of Utah. The original README carries a University of Utah copyright notice. This preview does not establish independent ownership or a new license. Confirm applicable permissions for public redistribution. Free access does not itself grant permission to reuse or redistribute the source or coaching materials.
