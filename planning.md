# planning.md - r/soccer Take Meter

## Community

**Chosen community:** r/soccer (reddit.com/r/soccer)

r/soccer is one of the largest football communities on Reddit, with over 3 million members and high daily post volume driven by a global fanbase across different football cultures. Every major match generates thousands of comments within hours, which means the data is abundant, timestamped, and naturally varied in quality.

This community is a strong fit for the Take Meter for three reasons. First, the discourse is tiered, the community itself distinguishes between "hot takes" and "actual analysis," and high-effort posts get rewarded. Second, football/soccer produces all three discourse modes naturally: match threads are full with immediate reactions, transfer rumors generate bold assertions, and tactical posts attract structured arguments with historical references. Third, the text is almost entirely in English and follows a consistent informal register, which reduces noise from language variation.

---

## Labels

The three labels came from reading approximately 40 comments across two threads. The first was the Argentina 3–0 Algeria match thread after Messi's hattrick, which was heavy on celebration, but with enough tactical discussion around substitution decisions and man-marking to surface the clearest `analysis` examples and the stat-citing edge case. The second was the Cristiano Ronaldo "I'm back" post, a viral reaction thread with a much stronger humor and banter register, which grounded the `reaction` label and exposed the sarcasm problem at the `reaction`/`hot_take` boundary.

The same three patterns showed up in both threads despite the different players, emotional registers, and discussion types, which suggests the taxonomy reflects how different threads in r/soccer generate different types of discussion, not just how one thread happend to had different takes.

### `reaction`

A comment that expresses an immediate emotional or celebratory response to something that just happened, making no falsifiable claim. It could have been written within seconds of watching.

**Example 1:**

> "HE FINALLY HAS A WORLD CUP HAT-TRICK I COULD CRY"

**Example 2:**

> "Messi watched Mbappe and Haaland earlier and was like hold my mate."

---

### `hot_take`

A confident opinion or prediction stated without supporting reasoning. The post asserts something is true but does not argue for it. May cite a statistic, but only as decoration rather than as a functional step in an argument.

**Example 1:**

> "His record is going to be obliterated by Mbappe"

**Example 2:**

> "2 goals against Uzbekistan means he's back"

---

### `analysis`

A comment that reasons through a claim using tactical observation, historical reference, statistical context, or structured logic. The argument would still hold if the emotional tone were stripped. Evidence is specific and load-bearing. The comment actually supports the conclusion rather than just accompanying it.

**Example 1:**

> "Problem with man-marking him is he'll float away and leave a gaping hole in your defense. Easier to coach against when it's your team's whole tactic — much harder to implement for a single game."

**Example 2:**

> "I believe he wasn't subbed out simply because he was on a hattrick and the game was already won by halftime. I do hope in a much closer game he'd get subbed off when he's clearly out of it."

---

## Hard Edge Cases

**The stat-citing hot take** is the most consistently ambiguous case in this community. A post like:

> "Made more tackles/interceptions than Mbappe did all La Liga season"

looks like analysis because it cites a specific, verifiable figure. But it functions as a punchline. The stat exists to land the joke, not to support a structured argument. This is the primary overlap between `hot_take` and `analysis`.

**Decision rule:** Ask whether the evidence is _load-bearing_. If removing the stat would leave nothing: no reasoning, no structure, no argument, then the evidence is decorative and the post is `hot_take`. If the stat is embedded in a larger claim with reasoning that builds on it, it is `analysis`. The test is not "does a stat appear?" but "does the stat do real argumentative work?"

A secondary edge case is the reaction/hot_take boundary for very short opinion posts ("He's no-pressure Messi, this is his best version"). **Decision rule:** If you can argue against it, if there is a falsifiable claim. Then, it is `hot_take`. If there is nothing to argue against, it is `reaction`.

## Data Collection Plan

**Source:** r/soccer comment sections, collected manually by copy-pasting comment text into a spreadsheet.

**CSV format:** Three columns: `text` (verbatim comment), `label` (one of `reaction`, `hot_take`, `analysis`), `notes` (used for any comment that gave genuine pause: what made it hard, which labels it could belong to, and what was decided). Difficult cases go in the `notes` column directly, not a separate document.

**Target distribution across 200 examples:**

| Label      | Target count | % of dataset | Rationale                                                        |
| ---------- | ------------ | ------------ | ---------------------------------------------------------------- |
| `reaction` | 80           | 40%          | Dominant mode in match threads; easy to oversample               |
| `hot_take` | 80           | 40%          | Second most common; appears in both match and discussion threads |
| `analysis` | 40           | 20%          | Rarest; requires deliberate sourcing                             |

**Imbalance ceiling:** If any single label exceeds 70% of the collected examples at any point, stop collecting from that label's primary sources and redirect effort to underrepresented labels. At the target distribution above no label exceeds 40%, so the ceiling is a safeguard against `reaction` ballooning during match thread collection.

**Post types to target per label:**

- `reaction`: Match threads immediately after goals or final whistle
- `hot_take`: GOAT debate threads, transfer speculation posts, "power ranking" discussions
- `analysis`: Post-match tactical threads, stickied "discussion" posts, threads with high comment scores on non-meme content
  **If a label is underrepresented after 200 examples:**

If `analysis` falls below 30 examples, actively seek out post-match tactical threads and "weekly discussion" pinned posts, which generate denser analysis content than match threads. Only use verbatim collected comments. Do not fabricate or paraphrase. If the imbalance is severe (fewer than 20 analysis examples), consider collecting a targeted batch from other subreddit like r/TacticalAnalysis.

---

## Evaluation Metrics

**Two models are evaluated and compared:**

- **Fine-tuned DistilBERT** trained on the labeled dataset via the notebook's Section 3 pipeline.
- **Zero-shot Groq baseline:** `llama-3.3-70b-versatile` prompted with the label definitions, no fine-tuning. This is the notebook's Section 5 pipeline and serves as the comparison point. If fine-tuning doesn't beat the zero-shot baseline, that's a meaningful finding worth explaining.
  **Primary metrics:**

- **Per-class F1 score** for each label separately, read from `classification_report()` in Section 4 of the notebook. Accuracy alone is insufficient because the class distribution is uneven — a model that labels everything `reaction` would achieve ~40% accuracy while being completely useless. F1 balances precision and recall per class and exposes whether the model is learning all three distinctions or just the dominant one.
- **Macro-averaged F1** as the headline number. This weights all three classes equally regardless of size, which is appropriate because all three labels matter. A classifier that performs well on `reaction` and `hot_take` but fails on `analysis` is not solving the problem.

**Secondary metrics:**

- **Confusion matrix** to diagnose where errors cluster. The expected failure mode is `hot_take` predicted as `analysis` (or vice versa). The confusion matrix from Section 4 will show whether the decision boundary is holding.
- **Baseline delta:** The accuracy difference between fine-tuned DistilBERT and the Groq zero-shot baseline, reported by the notebook's Section 6 comparison. A negative delta (fine-tuning underperforms the baseline) is a red flag and requires explanation in the evaluation report. With a roughly 40/40/20 split, a naive majority-class baseline achieves ~40% accuracy. A model scoring 60% accuracy might still be failing completely on `analysis`. Per-class F1 makes that failure visible.

---

## Definition of Success

All thresholds below are evaluated on the held-out test set (20% of the 200 labeled examples, stratified by label). The split is fixed before training — not adjusted after seeing results.

**Pass criteria - all three must be met simultaneously:**

| Criterion                | Threshold | How to measure                              | Why this threshold                                                                               |
| ------------------------ | --------- | ------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Macro F1                 | ≥ 0.70    | `sklearn.metrics.f1_score(average='macro')` | Weighted equally across classes; 0.70 is meaningfully above the majority-class baseline          |
| Per-class F1, all labels | ≥ 0.60    | `classification_report()` per-row F1        | Prevents a model from passing macro F1 by excelling on two labels and ignoring the third         |
| `analysis` recall        | ≥ 0.60    | `recall_score()` for the `analysis` class   | Surfacing analysis posts is the primary use case; a model that misses 40%+ of them is not useful |

**Fail criteria — any one of these disqualifies deployment:**

- Macro F1 < 0.65 on the test set
- `analysis` F1 < 0.55 — the rarest and highest-value class
- Confusion matrix shows `hot_take` and `analysis` being confused at a rate > 30% of their combined errors — this would indicate the model learned only a binary reaction/non-reaction distinction rather than the three-way split
  **Deployed use cases at passing threshold:**

1. Automatically downweight `reaction` comments in a quality-sorted view of match threads
2. Flag `analysis` comments for surfacing or recommendation in post-match discussion
3. Track discourse quality over time — ratio of `analysis` to `reaction` per thread type
   **Ceiling expectation:** Macro F1 above 0.85 would be surprising given the inherent subjectivity at the `hot_take`/`analysis` boundary. A score that high warrants checking for label leakage between train and test sets before claiming success.

---

## AI Tool Plan

### 1. Label stress-testing (before annotation begins)

**When:** Before collecting a single labeled example.

**Purpose:** The generated comments here are probes, not data. The goal is to find out whether the label definitions break down at the boundaries before spending time annotating 200 real examples with flawed definitions. Once the stress-test is done, the generated comments are discarded. They never enter the CSV.

**What to do:** Give Claude the three label definitions and both decision rules, then prompt it to generate 10 boundary comments. 5 at the `hot_take`/`analysis` boundary, 5 at the `reaction`/`hot_take` boundary. The prompt should specify the community (r/soccer), the register (casual Reddit comment), and explicitly ask for comments that are hard to classify, not clear examples.

**What to look for:** Try to classify each generated comment using the definitions. If any comment takes genuine effort to place, that's a signal the decision rule for that boundary needs tightening. If three or more feel ambiguous, revise the definitions before collecting any real data.

**Sample prompt to use:**

> "Here are my label definitions and decision rules for a 3-way classifier on r/soccer comments. Generate 5 comments that sit at the boundary between `hot_take` and `analysis` — posts that cite some evidence but where it's genuinely unclear whether the evidence is load-bearing. Keep the register informal and realistic for Reddit. Do not make them obviously one label or the other."

---

### 2. Annotation assistance and Groq prompt

**Decision:** Yes — Claude will be used to pre-label batches of 20 comments at a time, which I will then review and correct myself. Pre-labeling is used to increase annotation speed, not to replace judgment.

**Tool:** Claude (claude.ai, this project's working AI tool).

**Prompt structure for pre-labeling:**

> "Here are my label definitions: [paste definitions + decision rules]. Label each of the following r/soccer comments as `reaction`, `hot_take`, or `analysis`. For any comment you're uncertain about, flag it with [UNCERTAIN] and explain why. Output format: comment number, label, one-sentence reason."

**Tracking pre-labeled examples:** Every comment pre-labeled by Claude will be marked with a `pre_labeled: true` flag in the annotation CSV before I review it. After review, I will record whether I agreed or overrode the pre-label. The final submitted dataset will include this column so the AI assistance is fully disclosed.

**Override rate as a quality check:** If I am overriding Claude's labels more than 25% of the time on a given batch, that is a signal either that the prompt needs tightening or that the label definitions are still ambiguous. I will stop and revise before continuing.

**Groq classification prompt (notebook Section 5):** The notebook requires a `SYSTEM_PROMPT` for the zero-shot Groq baseline. This prompt is a direct output of the taxonomy work in this document. It will use the three label definitions and one example post per label from the Labels section above. The prompt must instruct the model to output only the label string (`reaction`, `hot_take`, or `analysis`) with no explanation, since the notebook's parser matches the raw output against the label map. This prompt will be written before running Section 5 and treated as part of the evaluation setup, not as a separate task.

---

### 3. Failure analysis

**When:** After evaluating the trained model on the test set, before writing up results.

**What to do:** Export all misclassified examples from the test set — the comment text, the true label, and the predicted label. Give this list to Claude with the prompt:

> "Here are comments my classifier got wrong, with the true label and the predicted label. Identify any patterns — are there surface features (length, punctuation, specific vocabulary) that seem to correlate with a particular error type? Are most errors concentrated at one boundary (e.g., `hot_take` predicted as `analysis`)? What do the misclassified `analysis` examples have in common?"

**What to look for:**

- Whether errors cluster at the `hot_take`/`analysis` boundary (expected) or appear more randomly (unexpected suggests a data quality issue)
- Whether short `analysis` comments are being mislabeled as `hot_take` due to length rather than content
- Whether any systematic vocabulary (e.g., words like "stats", "season", "tactically") is causing the model to over-predict `analysis`
  **How to verify patterns myself:** For any pattern Claude identifies, manually re-read at least 5 examples that fit the pattern and confirm whether the pattern holds. Do not report a pattern in the writeup that I haven't independently verified on the actual text. Claude's failure analysis is a starting hypothesis, not a finding.
