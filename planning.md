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

**Source:** r/soccer comment sections, collected manually by copy-pasting comment text into a spreadsheet. All posts are public; no authenticated or private content.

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

**Primary metrics:**

- **Per-class F1 score** for each label separately. Accuracy alone is insufficient because the class distribution is uneven. A model that labels everything `reaction` would achieve ~40% accuracy while being completely useless. F1 balances precision and recall per class and exposes whether the model is actually learning all three distinctions or just the dominant one.
- **Macro-averaged F1** as the headline number. This weights all three classes equally regardless of size, which is appropriate here because all three labels matter. A classifier that performs well on `reaction` and `hot_take` but fails on `analysis` is not solving the problem.
  **Secondary metrics:**

- **Confusion matrix** to diagnose where errors cluster. The expected failure mode is `hot_take` being predicted as `analysis` (or vice versa). The confusion matrix will show whether the decision boundary is holding.
- **Inter-annotator agreement (Cohen's kappa)** on a held-out 30-example sample, if a second annotator is available. Kappa below 0.7 suggests the label definitions need refinement before the model results can be trusted.
  **Why not accuracy alone:** With a roughly 40/40/20 split, a naive majority-class baseline achieves ~40% accuracy. A model scoring 60% accuracy might still be failing completely on `analysis`. Per-class F1 makes that failure visible.
