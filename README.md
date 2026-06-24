# TakeMeter - r/soccer Discourse Classifier

## Project Overview

This project fine-tunes a text classifier to categorize r/soccer comments into three discourse types: `reaction`, `hot_take`, and `analysis`. The goal is to capture how football fans actually talk, distinguishing pure emotional responses from bold unsupported opinions from structured arguments.

---

## Demo Video

[Watch on YouTube](https://youtu.be/2bDH0UKjMhY)

---

## Community

**r/soccer** was chosen because it produces all three discourse modes naturally and in high volume. Match threads flood with immediate reactions, transfer rumors generate bold assertions, and tactical posts attract structured arguments with historical references. The community also actively distinguishes between "hot takes" and "actual analysis," making the taxonomy meaningful to real users rather than imposed from outside. I use comments under posts rather than the posts themselves because most posts are news, match clips, or match results. Comments have the spontaneous reactions and informal arguments we want to capture. The volume of public posts made collecting 200 diverse labeled examples.

---

## Labels

### `reaction`

An immediate emotional or celebratory response to something that just happened. Makes no falsifiable claim. It could have been written within seconds of watching. There is nothing to argue against.

**Examples:**

- "HE FINALLY HAS A WORLD CUP HAT-TRICK I COULD CRY"
- "Messi watched Mbappe and Haaland earlier and was like hold my mate."

---

### `hot_take`

A confident opinion or prediction stated without supporting reasoning. Asserts something is true but does not argue for it. May cite a statistic, but only as decoration rather than as a functional step in an argument.

**Examples:**

- "His record is going to be obliterated by Mbappe"
- "2 goals against Uzbekistan means he's back"

---

### `analysis`

A comment that reasons through a claim using tactical observation, historical reference, statistical context, or structured logic. The argument would still hold if the emotional tone were stripped. Evidence is specific and load-bearing. The comment actually supports the conclusion rather than just accompanying it.

**Examples:**

- "Problem with man-marking him is he'll float away and leave a gaping hole in your defense. Easier to coach against when it's your team's whole tactic — much harder to implement for a single game."
- "I believe he wasn't subbed out simply because he was on a hattrick and the game was already won by halftime. I do hope in a much closer game he'd get subbed off when he's clearly out of it."

---

## Dataset

- **Source:** r/soccer public comment sections, collected manually via copy-paste from old.reddit.com
- **Size:** 200 labeled examples
- **Training platform:** Google Colab (T4 GPU)
- **Split:** 70% train / 15% validation / 15% test (handled automatically by the notebook)
- **Label distribution:**

| Label      | Count | %   |
| ---------- | ----- | --- |
| `reaction` | 84    | 42% |
| `hot_take` | 76    | 38% |
| `analysis` | 40    | 20% |

Comments were collected across 20+ threads spanning match reactions, transfer debates, governance discussions, player rating arguments, and goal clips. The taxonomy was derived from reading ~60 comments across two seed threads before any labeling began.

### Difficult-to-Label Examples

**Example 1 — Sarcastic comment:**

> "2 goals against Uzbekistan means he's back"

This comment is sarcastic. The author is mocking people who over-interpret a performance against weak opposition. The surface form is a bold claim, which matches `hot_take`, but the intent is ironic. Decision: **hot_take**. Sarcasm does not change the label. The classifier reads text, not intent, and the surface form is an unsupported assertion regardless of tone. Trying to label by intent would create annotation inconsistency.

**Example 2 — Stat-citing comment:**

> "Made more tackles/interceptions than Mbappe did all La Liga season"

This cites a specific verifiable statistic, which looks like `analysis`. But the stat is the punchline. It exists to land a joke about Mbappe's defensive work rate, not to support a structured argument. Decision: **hot_take**. The decision rule: if removing the stat would leave nothing, the evidence is decorative. Here, the stat IS the entire comment.

**Example 3 — Structured-sounding but assertive:**

> "Jordi Alba literally made an entire career out of two things: if Messi has ball, make a run / if you have ball, pass to Messi. And he was a top 5 left back for a decade doing that."

This uses a structured observation about a player's role and cites career longevity as implicit evidence. It looks analytical. Decision: **hot_take**. The primary function of the comment is to be funny. The "evidence" exists to land the joke, not to support a claim. The load-bearing test: would the argument hold if stripped of the punchline framing? No. There is no genuine argument being made.

---

## Fine-Tuning Approach

- **Base model:** `distilbert-base-uncased`
- **Training platform:** Google Colab (T4 GPU)

| Parameter          | Value |
| ------------------ | ----- |
| Epochs             | 3     |
| Learning rate      | 2e-5  |
| Batch size (train) | 16    |
| Batch size (eval)  | 32    |
| Weight decay       | 0.01  |
| Warmup steps       | 50    |

**Key training observation:** The training curve showed a late jump, validation accuracy was flat at 43–47% for the first two epochs and jumped to 70% in epoch 3. With only 140 training examples this is expected: the new classification head needs several full passes before gradients stabilize. The decision not to run more epochs was made because validation loss was consistently decreasing (1.067 → 1.054 → 1.034), indicating genuine learning rather than plateau, and additional epochs risk overfitting on a dataset this small.

---

## Baseline

The baseline uses **zero-shot classification via Groq** (`llama-3.3-70b-versatile`) with the following system prompt:

```
You are classifying comments from r/soccer, a large football community on Reddit.
Assign each comment to exactly one of the following categories.

reaction: An immediate emotional or celebratory response to something that just happened.
Makes no falsifiable claim — it could have been written within seconds of watching.
Example: "HE FINALLY HAS A WORLD CUP HAT-TRICK I COULD CRY"

hot_take: A confident opinion or prediction stated without supporting reasoning. Asserts
something is true but does not argue for it. May cite a statistic, but only as decoration.
Example: "His record is going to be obliterated by Mbappe"

analysis: A comment that reasons through a claim using tactical observation, historical
reference, or structured logic. Evidence is load-bearing — it supports the conclusion.
Example: "Problem with man-marking him is he'll float away and leave a gaping hole in
your defense. Easier when it's your team's tactic — much harder for a single game."

Respond with ONLY the label name. Do not explain. Valid labels: reaction, hot_take, analysis
```

Results were collected by running the baseline cell in Section 5 of the notebook against the same 30-example test set used to evaluate the fine-tuned model. All 30 responses parsed cleanly (0 unparseable).

---

## Results

### Baseline (Zero-shot Groq — `llama-3.3-70b-versatile`)

|               | Precision | Recall   | F1       | Support |
| ------------- | --------- | -------- | -------- | ------- |
| analysis      | 0.56      | 0.83     | 0.67     | 6       |
| hot_take      | 0.73      | 0.67     | 0.70     | 12      |
| reaction      | 1.00      | 0.83     | 0.91     | 12      |
| **macro avg** | **0.76**  | **0.78** | **0.76** | 30      |

**Baseline accuracy: 0.767**

### Fine-tuned DistilBERT

|               | Precision | Recall   | F1       | Support |
| ------------- | --------- | -------- | -------- | ------- |
| analysis      | 0.00      | 0.00     | 0.00     | 6       |
| hot_take      | 0.61      | 0.92     | 0.73     | 12      |
| reaction      | 0.83      | 0.83     | 0.83     | 12      |
| **macro avg** | **0.48**  | **0.58** | **0.52** | 30      |

**Fine-tuned accuracy: 0.700 — regression of 0.067 vs baseline**

---

## Baseline Reflection

**Where the baseline struggled:**

The weakest point was `analysis` precision at 0.56. The model overcalled it, meaning it labeled things as analysis that weren't. The likely cause is that the model was picking up on surface signals like longer text or the presence of a stat, rather than asking whether the evidence is actually load-bearing. That's exactly the hard case we anticipated.

`hot_take` at 0.70 F1 was the second weakness. Some hot takes were probably being pushed into analysis when they sounded confident and cited something, even if the citation was decorative.

`reaction` was essentially solved by the baseline. 1.00 precision means the boundary between reaction and the other two is clear enough that even a zero-shot model handles it.

**Hypothesis going into fine-tuning:**

Fine-tuning should improve `analysis` precision specifically because the model would have seen 40 labeled examples of what "load-bearing evidence" actually looks like in r/soccer text, rather than relying on generic reasoning about what analysis means. The `hot_take`/`analysis` boundary is where the labeled data should do the most work.

If fine-tuning didn't improve analysis precision, it would likely mean the decision boundary is too subtle to learn from 40 examples.

---

## Confusion Matrix (Test Set — Fine-tuned DistilBERT)

![Confusion Matrix](docs/confusion_matrix.png)

---

## Error Analysis

The fine-tuned model failed to predict `analysis` a single time across the test set. Every analysis example was mislabeled as either `hot_take` (5 of 6) or `reaction` (1 of 6). The zero-shot baseline significantly outperformed fine-tuning on macro F1 (0.76 vs 0.52).

**Which labels are being confused?**

The confusion matrix shows one completely directional pattern: `analysis` → `hot_take` accounts for 5 of the 9 total errors. The model predicted `analysis` zero times. This is not random confusion. The model collapsed `analysis` and `hot_take` into a single bucket and learned only a binary reaction/non-reaction distinction.

**Why is that boundary hard?**

In r/soccer, analysis and hot takes often look nearly identical on the surface. Both are assertive. Both sometimes cite evidence. Both use informal language. The distinction relies on whether evidence is load-bearing or decorative. This requires understanding the argumentative role of a sentence, not just its vocabulary. DistilBERT's token-level representations capture what words appear, not how they function in an argument. Three examples illustrate this:

**Error 1 - Analysis predicted as hot_take (confidence: 0.37):**

> "Blatter proposed 4 quarters in 1994. Infantino is just the latest evolution of the same kind of monster. The next one will be even worse. FIFA should be broken up."

The historical reference to 1994 is the argument. It establishes a pattern of FIFA leadership behavior. But the accusatory framing ("the same kind of monster") reads like a hot take stylistically. The model weighted tone over structure.

**Error 2 - Analysis predicted as hot_take (confidence: 0.37):**

> "Because it wasn't in the box and there was a defending player in the area, it wasn't reviewable because it wasn't a denial of an obvious goal scoring opportunity. I understand the rule but similarly to corners, it should be reviewable and reversible."

A precise explanation of VAR eligibility criteria with a specific rule reference. The model couldn't distinguish "citing a rule as load-bearing evidence" from "asserting an opinion confidently." Both patterns appear frequently in hot takes.

**Error 3 - Analysis predicted as hot_take (confidence: 0.39):**

> "It's totally reasonable to ask for a comment about how all these stars including him are still performing and scoring at the World Cup. It's like asking Federer about Nadal or Hamilton about Verstappen. Not asking f-- Harry about Voldemort."

Two cross-sport analogies used as load-bearing evidence, mislabeled as hot_take. The informal register and profanity likely triggered hot_take classification regardless of the underlying argumentative structure.

**Is this a labeling problem or a data problem?**

The labeling is consistent. All three errors above were labeled correctly according to the decision rules in `planning.md`. This is a data distribution problem: 40 analysis examples is too few for DistilBERT to learn a boundary that relies on argumentative structure rather than surface vocabulary.

**What would need to change to fix it?**

More analysis examples (minimum 100, ideally 150+) weighted toward short comments that look superficially like hot takes; more diverse examples explicitly demonstrating the contrast between load-bearing and decorative evidence; or a different modeling approach such as few-shot prompting with chain-of-thought reasoning.

---

## Sample Classifications

Five comments run through the fine-tuned model:

| Text (truncated)                                                                 | True Label | Predicted | Confidence |
| -------------------------------------------------------------------------------- | ---------- | --------- | ---------- |
| "GOAT. Comes and scores hattrick gets subbed. Absolute peak."                    | reaction   | reaction  | 0.37       |
| "His record is going to be obliterated by Mbappe"                                | hot_take   | reaction  | 0.37       |
| "Blatter proposed 4 quarters in 1994. Infantino is just the latest evolution..." | analysis   | hot_take  | 0.36       |
| "How is that an England free kick"                                               | reaction   | reaction  | 0.37       |
| "It's not DOGSO imo because he was covered so yellow and clear foul for Ghana."  | analysis   | reaction  | 0.37       |

**Correct prediction: "GOAT. Comes and scores hattrick gets subbed. Absolute peak."** predicted as `reaction` (0.37). This is reasonable: the comment is pure affirmation with no claim being made. It could have been written within seconds of the final whistle. The model correctly identified the absence of any argument. The low confidence (0.37) reflects the model's general uncertainty across all predictions, not ambiguity about this specific example.

**Note on confidence scores:** All five predictions came back at 0.36–0.37, which is just above the uniform baseline of 0.33 for a 3-class problem. This indicates the model is making weakly confident predictions throughout. This is consistent with the test set results showing it defaulted heavily to `reaction` and `hot_take` without learning the full three-way distinction.

---

## Reflection: What the Model Captured vs. What Was Intended

The label definitions in `planning.md` describe a distinction based on **argumentative structure** .Specifically, whether evidence in a comment is load-bearing (analysis) or decorative (hot_take). That's a semantic distinction about how language functions, not what words appear.

The fine-tuned model learned something different and simpler: a **tonal and length-based heuristic**. Short, exclamatory, all-caps text → reaction. Everything else → hot_take. The model never learned to ask "does this evidence support the conclusion?" because that question requires understanding the logical relationship between sentences, not just the vocabulary of individual tokens.

This gap shows up clearly in the sample classifications above. "It's not DOGSO imo because he was covered so yellow and clear foul for Ghana" is a structured application of a specific rule, but the model called it `reaction` because it couldn't find the hot_take signal and defaulted. The deciding factor is on whether the evidence is doing argumentative work, left no consistent trace in the token distributions DistilBERT learned from 40 examples.

What the model overfit to: **length and tone as proxies for label**. What the model missed: **argumentative function** — the logical relationship between claims and evidence that separates analysis from hot takes at the boundary.

---

## Conclusion

The fine-tuned model did not meet the success criteria defined in `planning.md` (macro F1 ≥ 0.70, analysis F1 ≥ 0.60). The zero-shot baseline outperformed fine-tuning on every metric that matters (0.76 vs 0.52 macro F1). The classification task is harder than surface text features can resolve and would require either a substantially larger labeled dataset or a different modeling approach such as few-shot prompting with chain-of-thought reasoning.

---

## Spec Reflection

**One way the spec helped:**

The spec's requirement to write decision rules for hard edge cases before annotating forced a discipline that shaped the entire dataset. Specifically, the instruction to "find one post you're not sure about and write the decision rule you'll use" before committing to labels led directly to the load-bearing vs. decorative evidence rule. Without that forcing function, it would have been easy to start labeling and discover the `hot_take`/`analysis` boundary was ambiguous.

**One way the implementation diverged:**

The spec recommends collecting at least 200 examples but doesn't prescribe a minimum per label. The planning file set a target of 80/80/40 (reaction/hot_take/analysis), reasoning that analysis is rarer in the wild and forcing 67 examples would require cherry-picking atypical posts. In practice the final distribution came in at 84/76/40 — close to target but with analysis at only 20% of the dataset. That decision looked reasonable during collection but turned out to be the most consequential choice in the project: 40 analysis examples was not enough for DistilBERT to learn the hot_take/analysis boundary, and the regression against the baseline is directly traceable to it. If repeating the project, the target would be at least 100 analysis examples even if it required seeking out more tactical and governance threads specifically.

---

## AI Usage

Claude (claude.ai) was used at every stage of this project.

**Instance 1: Label stress-testing before annotation:**

Before collecting any examples, Claude was given the three label definitions and decision rules and asked to generate 10 boundary comments — 5 at the `hot_take`/`analysis` boundary, 5 at the `reaction`/`hot_take` boundary. Claude produced comments like "Made more tackles/interceptions than Mbappe did all La Liga season" as a boundary case. Attempting to classify these revealed that the original decision rule ("does a stat appear?") was insufficient, and the rule was revised to ask specifically whether evidence was load-bearing or decorative. The generated comments were discarded, none entered the dataset.

**Instance 2: Batch pre-labeling and selection:**

For each thread pasted into the conversation, Claude read all comments, selected the ones worth including, assigned a label using the definitions from `planning.md`, and wrote a rationale in the notes column. One explicit override: a comment about Jordi Alba's career was flagged as potential `analysis` by Claude but relabeled `hot_take` after identifying that it as a joke setup rather than a genuine structural argument.

**Instance 3: Failure analysis:**

After running Section 4, the 9 wrong predictions were pasted into the conversation and Claude was asked to identify patterns. Claude identified the directional `analysis` → `hot_take` collapse, the uniformly low confidence scores, and suggested that short `analysis` comments might be more likely to be mislabeled. The human verified each pattern by re-reading the examples. The short-comment pattern was discarded: five of the six mislabeled analysis examples are not short, so the pattern didn't hold consistently enough to report.
