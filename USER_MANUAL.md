# Career Studio | Interview Coach

**User manual · Tell Me About Yourself (TMAY) · V2 public preview**  
*Build confidence. Own your story.*

## 1. What this tool helps you do

A strong interview introduction explains who you are, what you bring and why the opportunity makes sense for you. Career Studio helps you build that story, practice it, get structured AI coaching and track your improvement.

Career Studio is free to use and does not require a Career Studio account. You will need access to an external AI assistant to receive AI-generated feedback; that service may require an account or have its own usage limits or fees. You can build and practice your answer without using AI. The tool does not automatically send your answer to an AI service.

## 2. Get started

**[Open the free Interview Coach](https://coryjburk.github.io/intv-tmay/)** in a modern browser. No installation is needed. Chrome or Edge are sensible starting points for microphone practice, although speech support varies. You can always type or paste an answer instead.

For local use, download `index.html` from the [GitHub repository](https://github.com/coryjburk/intv-tmay) and open it in your browser. The hosted version is recommended because local files can behave differently for microphone permissions, clipboard access and storage.

The navigation includes **Overview**, **Build your answer**, **Practice & feedback**, **My progress**, and **Learn the framework**.

Choose **Build my answer** if you want help structuring your introduction. Choose **Practice now** if you already have an answer. You can read the framework and examples at any time.

## 3. Build your answer

Select **Build your answer**. Enter the target role or company if you know it, then fill in the four guided fields.

| Part | What to include | Example starter |
|---|---|---|
| Opening hook | A natural opening that establishes context | “My background is in operations, where I enjoy solving complex problems.” |
| Professional headline | Your professional identity and distinctive value | “I'm known for bringing teams together to improve how work gets done.” |
| Evidence of impact | Two or three relevant accomplishments, with concrete outcomes | “I helped redesign a handoff process that reduced delays.” |
| Why this role? | How your strengths connect to the opportunity | “I'm looking to apply that approach to a larger set of challenges.” |

Use your own truthful experiences. Quantify outcomes when you have reliable numbers; meaningful qualitative results are also valuable. Gratitude is optional.

The **Live preview** updates as you type. It displays your word count and an estimated speaking duration at 140 words per minute. This estimate is not a measured recording. Aim for 60-90 seconds, roughly 130-225 words depending on pace.

Select **Use draft in practice** to move your answer and target role into the practice area. **Copy draft** copies your answer; **Clear draft** resets the builder. Drafts are saved in the browser when storage is available.

## 4. Practice your interview

Open **Practice & feedback** and select an interview track: General, Career Switcher, Fast Tracker / LDP (leadership development program), or Tech PM (product management). Choose the closest match. Add a target role if available so feedback can address relevance.

### Option A: Type or paste

1. Select **Type or paste**.
2. Enter your answer in **Your answer**, or use the draft transferred from the builder.
3. Review word count and potential filler matches. Duration and pace show N/A because you have not recorded a timed answer.

### Option B: Use your microphone

1. Select **Use microphone** and read the privacy notice.
2. Select **Start speaking** and allow microphone access if prompted. Starting a new recording may replace your current answer after confirmation.
3. Deliver your introduction naturally. Select **Stop speaking** when finished.
4. Review the transcript and delivery metrics. If recognition stops unexpectedly, you can start again or switch to typing. If you edit the transcript, measured duration and pace are no longer used.

If microphone access is denied or unsupported, switch to **Type or paste**. Do not include confidential information in spoken practice.

### Understand your practice metrics

| Metric | Meaning | Target or guidance |
|---|---|---|
| Duration | Elapsed time during a measured session | 60-90 seconds |
| Words | Words in the current transcript | Focus on clarity and relevance |
| Pace | Words per minute in a measured session | 130-150 WPM |
| Potential fillers | Text matches such as “um,” “like,” or “you know” | Review context; intentional uses may be flagged |

Speech recognition can mishear words and live counts can change as transcription updates. The metrics are practice signals, not a judgment of your speaking ability. Delivery is not part of the numerical coaching score.

## 5. Get AI coaching

1. Select **Create AI coaching prompt** after entering or recording an answer.
2. Check the staged-answer summary. This is the answer the feedback will be saved against.
3. Select **Copy prompt**. If copying fails, expand **View or manually copy prompt** and copy the text yourself.
4. Open ChatGPT, Claude, Gemini or another AI assistant. Paste the prompt and submit it there. Review the prompt for sensitive details before sharing.
5. Copy the AI's full response and return to Career Studio.
6. In **Save your coaching feedback**, select the AI provider if you know it, paste the response and review the optional score.
7. Select **Save feedback & view progress**.

The expected first line is `SCORE: NN/100`, for example `SCORE: 78/100`. The score field fills automatically when the response contains a recognized score line. If necessary, enter a whole number from 0 to 100 yourself, or leave it blank. Do not invent a score if the AI did not provide one.

The tool stores the answer that was staged when you created the prompt, not later edits. If you revise your answer, target role or interview track, create a new prompt before requesting new feedback. Use **Start over** to clear unsaved practice and feedback after confirmation.

## 6. Understand your feedback

| Dimension | Points | What a strong answer demonstrates |
|---|---:|---|
| Opening hook | 10 | A clear, natural and relevant opening |
| Professional headline | 30 | A distinctive professional identity and value |
| Evidence of impact | 30 | Specific accomplishments with relevant outcomes |
| Future alignment | 30 | A convincing connection to the role or organization |
| **Total** | **100** | |

The AI is asked to return a score breakdown, strengths, two actionable improvements, one advanced coaching suggestion and unscored delivery notes. It should not invent experience or evaluate posture and vocal confidence from text alone.

Read the feedback before focusing on the number. Choose one or two improvements, revise your answer and practice again. AI assistants can be inconsistent, so check advice against your actual experience and the role. Scores are coaching indicators, not validated hiring assessments or predictions of job offers.

## 7. Track your progress

Select **My progress** to review saved sessions, the latest score and changes from a comparable starting score.

- Filter the chart by rubric version, interview track and AI provider. Use the same rubric, track and AI provider/model for meaningful comparisons; the tool records provider category, so keep track of model changes separately.
- Expand a saved session to see the answer, feedback, provider and rubric information. Select **Practice again** above the session list for another attempt.
- Select **Delete session** to remove that session and its chart point. **Clear history** deletes all saved sessions after confirmation.
- Select **Export history** to download a JSON backup. Select **Import history** to merge a compatible backup; duplicate and invalid entries are skipped.

History is saved only in the current browser when storage is available. It is not synchronized to other devices. Export before switching browsers, clearing site data or using a new computer. If the tool reports that storage is unavailable, export before closing the page. History exports do not include your unsaved answer or builder draft.

If you used the original TMAY tool, export your full history there first and import it into this preview. Original standalone chart-only points are not imported. Older rubric scores should not be compared directly with V2 scores.

## 8. Privacy and responsible use

Career Studio has no application backend or account system. It does not store audio recordings. Browser speech recognition may send audio to the browser vendor for transcription. External AI assistants receive whatever prompt you paste into them and apply their own privacy policies.

Avoid sharing confidential employer information, personal identifiers or sensitive interview details. Use anonymized examples where possible. Local browser data and exported JSON files can contain personal career information; protect them, particularly on shared devices.

## 9. Troubleshooting

| Problem | What to do |
|---|---|
| Microphone unavailable or permission denied | Switch to typed practice. For microphone use, check browser site permissions and try a supported browser on HTTPS. |
| Recognition stops or misses words | Review the transcript; start a new recording or edit the text. Edited answers have no measured timing. |
| Copy button does not work | Select and copy the draft or expanded prompt manually. |
| AI feedback has no score | Ask the AI to follow the requested format, or leave the score blank. |
| Feedback cannot be saved | Create a prompt first and paste a nonempty AI response. Check that any score is a whole number from 0 to 100. |
| Chart is empty | Save a scored session and check rubric, track and provider filters. |
| Score changed unexpectedly | Check rubric and provider consistency, and read the feedback. A score is not a definitive assessment. |
| History is missing | Check the browser/device and import a backup. Original TMAY storage is separate from V2. The hosted site and a local HTML copy may also have different storage. |
| Import fails | Use a valid JSON history export no larger than 10 MB; check the import summary. |
| Storage unavailable | Export your sessions immediately; in-memory history may be lost on reload. |

## 10. A practical coaching routine

Before an interview, build an answer for the specific role, practice once to establish a baseline, review the two most useful coaching suggestions, and try again. Aim for a conversational introduction rather than a memorized script. Keep the four parts in mind and leave room for follow-up questions.

For career coaches: use the framework as a discussion aid, review AI feedback with the candidate, and assess progress with human judgment. Do not use scores for screening or selection.

---

**Preview note:** Career Studio is a working brand. This manual describes the free V2 public preview at [coryjburk.github.io/intv-tmay/](https://coryjburk.github.io/intv-tmay/), not the original university-branded deployment. Live microphone behavior and hosted persistent storage remain subject to testing.
