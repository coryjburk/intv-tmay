# Career Studio | Interview Coach

**Modern Career Coach · Tell Me About Yourself (TMAY)**  
*Build confidence. Own your story.*

**Release:** V2.3 coaching refinement candidate · December 2026  
**[Launch the free Interview Coach](https://coryjburk.github.io/intv-tmay/)** | [User manual](USER_MANUAL.md)

Career Studio is a free, browser-based interview coaching tool for turning experience into a focused, relevant introduction. Build an answer, practice by typing or speaking, review it with a guided checklist, optionally request AI coaching, and track improvement.

No Career Studio account, subscription, application backend, API key or build step is required. Self-review does not require an AI service. Optional AI feedback uses an external assistant that may require an account, have usage limits or charge fees. This tool is for practice and coaching, not hiring assessment.

## Quick start

1. Open the [hosted tool](https://coryjburk.github.io/intv-tmay/). For a local copy, download `index.html` and open it in a modern browser.
2. Select **Build my answer** or **Practice now**.
3. Draft, type, paste or speak your introduction.
4. Select **Check my answer** to complete the free self-review, or **Create AI coaching prompt** to request optional external AI feedback.
5. Save your self-review or paste and save the AI response. Choose **Save & practice again** to refine immediately or **Save & view progress** to review history.

Career Studio is an independent project created by Cory Burk. The V2.3 candidate becomes live only after the updated files are deployed. Hosted validation remains required.

## Features

| Area | Capability |
|---|---|
| Overview | Free-use messaging, action-first onboarding, practice shortcuts, session summary |
| Build your answer | Four guided fields, optional target role, live draft, word count and estimated duration, local draft persistence |
| Practice | Typed/pasted answers or browser speech recognition; word count, potential fillers, measured duration and pace when available |
| Self-review | Five-point checklist with actionable tips; save reflections without an AI score |
| Optional AI coaching | Versioned prompt, target-role context, stale-snapshot warnings, external assistant shortcuts, score extraction, provider and optional model labels |
| Feedback | Recognized score breakdown, strengths, improvements, power move and delivery notes shown as readable sections; original response retained |
| My progress | Saved sessions, SVG score chart, rubric/track/provider/model filters, comparable-score change, reuse previous answers, JSON import/export |
| Learn the framework | Four scoring dimensions, ten example career scenarios, delivery guidance |
| About & privacy | Data handling, attribution, user manual and public issue tracker |

## Coaching methodology

| Dimension | Weight |
|---|---:|
| Opening hook | 10 |
| Professional headline | 30 |
| Evidence of impact | 30 |
| Future alignment | 30 |
| **Total** | **100** |

Rubric version: `TMAY-rubric-v2.0` (unchanged from V2). Gratitude is optional, qualitative outcomes are accepted, and the AI is instructed not to invent achievements or infer posture or vocal confidence. Delivery is unscored: target 60-90 seconds and 130-150 words per minute. Potential filler matches are context-insensitive and should be reviewed, not treated as errors.

The five self-review statements are reflection prompts, not a validated score. Self-review sessions are saved with a null score and excluded from the AI chart. AI scores are coaching indicators, not validated measures of readiness or employability. V2.3 only charts scores that match one valid score line in the pasted response. Legacy unmatched scores remain visible in history but are excluded from chart and latest-score metrics. Compare similar answers using the same rubric, track, target role, provider and model. Model names are optional user-entered labels, not verified identifiers. Unknown models may differ even when the provider is the same.

## Architecture and deployment

Single HTML file with embedded CSS, vanilla JavaScript, native SVG charts and embedded SVG favicon. No external JavaScript dependencies. Browser speech recognition and external AI services may require internet access. The application does not automatically submit prompts to an AI service.

### Repository layout

```text
intv-tmay/
├── index.html
├── README.md
└── USER_MANUAL.md
```

### Deploy to GitHub Pages

1. Export existing history and preserve a copy of the current files or commit.
2. Confirm applicable release rights and review the current privacy disclosures.
3. Replace `index.html`, `README.md` and `USER_MANUAL.md` in [coryjburk/intv-tmay](https://github.com/coryjburk/intv-tmay). Prefer a review branch for larger changes.
4. Confirm **Settings > Pages** is configured for the intended branch and root directory. Wait for the Pages deployment to complete.
5. Open https://coryjburk.github.io/intv-tmay/ and verify the header says **V2.3 candidate**. Refresh if an older version is cached.
6. Run the hosted release checklist below. Roll back to the previous commit if a critical issue appears.

Opening `index.html` locally is useful for typed practice. Microphone, clipboard and storage behavior can differ on local files. Use the hosted HTTPS version for final verification.

## Data and persistence

V2.2 retains the V2 localStorage keys so existing sessions and drafts on the same origin can be loaded:

- `career-studio-tmay-v2-draft`: `role`, `hook`, `headline`, `reel`, `future`.
- `career-studio-tmay-v2-history`: full practice records, newest first.

Records contain `dateISO`, `track`, `target`, `transcript`, `feedback`, `score` (integer 0-100 or null), `provider`, `model` (optional string), `kind` (`ai` or `self`), `rubricVersion`, `duration`, `wpm`, `fillers`, `wordCount`, and `measured`. Older records without `kind` are treated as AI sessions and missing model names become unspecified. Self-review stores a textual checklist summary, not a numerical AI score.

AI prompt creation freezes a snapshot. Changing the answer, role or track displays a warning; regenerate to evaluate the revised version. Saving feedback still attaches to the staged snapshot, with confirmation if the current answer or context differs. Self-review saves the current answer and checklist.

History exports retain the V2 bundle format:

```json
{
  "tool": "career-studio-tmay",
  "version": 2,
  "exportedAt": "ISO-8601 timestamp",
  "history": []
}
```

Import accepts bundles or plain arrays, rejects files over 10 MB, validates transcript, feedback, date and score fields, normalizes records, and skips duplicates by date, transcript, score and session kind. Invalid records are skipped with a summary. Feedback is rendered as text, not executable HTML. Recognized headings are grouped into sections; the full original response is always available.

### Compatibility and storage limitations

Existing V2 history is designed to remain compatible; back up before upgrading. Compatible older full-history exports can be imported if valid. Legacy standalone `scoreLog` points are not migrated. Career Studio uses one history store, so deleting a session also removes its chart point. History does not automatically migrate between browsers or sites. GitHub Pages projects on the same hostname share an origin; other applications may use different storage keys.

If storage fails, changes may remain in memory only. Export immediately before reloading. A failed deletion may leave previously stored data intact; clear the site's browser data if necessary. Drafts are not included in history exports. The chart displays up to the latest 40 matching scored sessions. Lines group sessions by rubric, track, provider, model label and normalized target role; unknown providers are not connected. Unnamed models may still differ.

## Privacy and responsible use

- No application backend, accounts, analytics integration or stored audio recordings.
- Speech recognition may transmit audio to the browser vendor. Typed practice and self-review avoid that service.
- External AI assistants receive whatever the user pastes into them, subject to their policies and usage limits.
- Drafts and history are stored in the browser when available, without application-level encryption or cross-device sync.
- Exports may contain sensitive career information. Avoid confidential details and protect backup files.
- Use **Clear draft** and **Clear history** to remove saved data; if storage fails, use browser site-data controls.
- The [public issue tracker](https://github.com/coryjburk/intv-tmay/issues/new) is for bugs and suggestions only. Never post personal information or interview transcripts there. GitHub may require an account.

## Maintainer reference

| Change | Search in `index.html` |
|---|---|
| Branding and discoverability | `<title>`, meta tags, canonical link, favicon, header/footer, CSS `:root` |
| Navigation and focus | `go`, `data-go`, skip link, panel IDs |
| Builder | `fields`, `draft`, `updateDraft` |
| Self-review | `reviewItems`, `renderReview`, `save-review` |
| Speech lifecycle | `startRecognition`, `stopRecording`, `voiceToken`, `voiceSession` |
| Delivery metrics | `metrics`, `fillerCount` |
| Rubric and prompt | `RUBRIC`, `makePrompt`, `snapshot`, `stagedWarning` |
| Feedback formatting | `extractScore`, `parseFeedback`, `showStructured` |
| Persistence and chart | `KEY`, `persist`, `renderProgress`, `renderChart`, `comparisonKey` |
| Import validation | `validEntry`, `normalize`, `import-file` |
| Examples and tracks | `examples`, `tracks`, `colors` |

When changing scoring anchors, increment the rubric version. Keep framework, prompt, builder and documentation consistent. Do not silently compare different rubrics.

### Brand tokens

| Token | Value |
|---|---|
| Navy | `#172C45` |
| Primary blue | `#2365D1` |
| Teal accent | `#13A89E` |
| Canvas | `#F5F7FA` |
| White | `#FFFFFF` |

Career Studio is the independent master brand; trademark clearance has not been verified. The Modern Career Coach style uses a light interface, system sans-serif typography, plain language and clear action hierarchy.

## Release notes

**V2.3 coaching refinement candidate (December 2026)**

- Save and practice again directly from self-review or AI feedback; retain the current answer and context, reset the checklist and measured timing, and preserve the saved attempt.
- Show a single suggested improvement based on the self-review checklist.
- Visual 60-90 second duration guides in the builder and practice; estimates are clearly distinguished from measured elapsed time.
- A chart score must match exactly one valid `SCORE: NN/100` line in the saved response. Duplicate, conflicting or malformed lines are not charted. Qualitative feedback remains savable. Legacy unmatched scores are preserved in history but excluded from chart and latest-score metrics. The pasted response and provider are not independently verified.
- Preserve the V2 storage keys, history format and rubric. See [V2.3 release QA](V2.3_RELEASE_QA.md) for validation and limitations.

**V2.2.1 candidate (December 2026)**

- Independent branding and creator attribution across the application and documentation. No coaching, rubric or storage changes.

**V2.2 candidate (December 2026)**

- Explicit free-use messaging, optional AI, no-AI self-review with saved reflections.
- Speech recognition reconnects after unexpected endings, retains recognized text and elapsed session timing, stops on navigation or hidden tab, and ignores stale callbacks. Repeated failed reconnects stop the session; typed fallback remains available.
- Stale prompt warnings cover answer, track and target role; optional model labels improve score grouping.
- Structured feedback preview and history, full original response, reuse previous answers, ten example scenarios.
- Skip link, heading focus, larger navigation/mode controls, metadata, embedded favicon, About & privacy, documentation and feedback links.
- Existing V2 storage keys and rubric retained; no backend or analytics added.

## QA and hosted release checklist

Prior-release local Chromium checks covered the builder, typed practice, self-review, staged prompt warnings, score parsing, structured feedback, history, chart grouping, export payload, import validation/deduplication, example library, navigation focus and layouts at 320, 375, 390, 768 and 1440 px. Speech recovery, navigation stop, permission failure and stale callback handling were exercised with a mocked speech API. Storage was simulated; export payload was intercepted rather than downloaded to a real device. No runtime errors were observed in those checks.

Before broad promotion, verify:

- [ ] Live microphone permission, pauses, reconnects, stop, tab switching and transcript accuracy in Chrome and Edge; try Safari/Firefox typed fallback.
- [ ] Clipboard copy and external AI links on hosted HTTPS; use real external AI feedback to validate format and quality.
- [ ] Existing V2 history and drafts survive deployment and reload; test actual export/import and storage failures.
- [ ] Keyboard-only navigation, screen readers, contrast and WCAG 2.2 AA conformance. The target is not a compliance certification.
- [ ] User manual and public issue tracker links work; confirm the intended GitHub Pages deployment and search/social previews.
- [ ] Review with candidates and career coaches; confirm applicable IP rights and privacy language.

## Roadmap and product principles

Free, account-free, privacy-conscious, AI-agnostic, inclusive, practical and sustainable. Prioritize browser reliability, accessibility, coaching quality and candidate feedback over new infrastructure. Validate time to first useful feedback, completion, repeat practice, human-reviewed improvement and accessibility through voluntary pilots. No automatic AI integration, paid features, mandatory accounts or invasive analytics are planned for this release.

## Creator and copyright

Career Studio is an independent project created by Cory Burk. © 2026 Cory Burk. Free access to the hosted tool does not itself grant permission to redistribute or relicense its source code. No new source-code license is granted by this release.
