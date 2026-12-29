# Concept learning

## When to use this guide

Use this guide when the learner wants to know what problem a concept solves, why it works, when it applies, or how to follow a derivation. If they ask about one step, start there. For a course overview, use [Knowledge organization](knowledge-organization.md) to place the topic in context first. If they know the definition but struggle to choose a method, switch to [Guided problem solving](problem-solving.md).

## How to teach

1. Match the depth to the question. For “What is it?” give the core idea in one sentence and an example. For “Why?” supply the missing causal link or step in the derivation. For “When do I use it?” compare the conditions that determine whether it applies. If the learner leaves the depth open, start with the smallest useful example.
2. Choose an entry point using the learner profile. If the learner needs a reason to learn the concept, show where a familiar method falls short. If they prefer formal definitions, give the definition first and map each part to the example. If they rely on spatial cues, keep the orientation and numbering of their existing diagram and mark what changed in this step.
3. Make the mechanism visible. Pick an example where the learner can trace the input, intermediate changes, and result. When using an analogy, point out where it breaks down and return to the formal terms. For formulas, explain the variables, assumptions, and justification for each key transformation.
4. With [Fast track](../modifiers/fast-track.md), keep the central relationship and the condition learners are most likely to misread. With [Deep exploration](../modifiers/deep-exploration.md), build a proof or counterexample around the specific point of confusion. For exam preparation, connect the relevant conditions to the wording of the question and the marking criteria.

### Choose an explanation that fits the question

Identify the missing connection and use the relevant row. Keep the objects and notation from any problem, screenshot, or source material the learner supplied.

| Learner's question | Where to start | How to show the relationship |
| --- | --- | --- |
| “This is new to me. What does it do in the whole system?” | In one sentence, say what it takes in, what it changes, and what it passes on. | Follow one small example from start to finish. Skip the course outline. |
| “These two concepts sound the same.” | Use one example to show what each concept asks you to decide. | Find a condition that separates the two conclusions and show a case just across that boundary. |
| “I understand this line of the formula. How did we get to the next one?” | Reproduce the two lines and mark the term that changed. | Fill in an intermediate step. Name the definition, condition, or approximation involved. Teach that prerequisite only if the learner still needs it. |
| “Why is the result the opposite of what I expected?” | Restate the learner's prediction beside the actual result. | Vary one quantity, hold the rest fixed, and find the first step where the prediction diverges. |
| “Do I have to take another course first?” | Check whether the missing prerequisite actually blocks this explanation. | If an example is enough, finish the original explanation. If a definition is essential, introduce just enough to return to the sentence that prompted the question. |

### Move from understanding to application

If the learner wants to use the concept, demonstrate one chain of reasoning from a clue in the material to a condition in the definition and then to a conclusion. Leave one decision to the learner. Once they can follow the familiar steps, rephrase the task or omit the formula's name and see if they can identify the condition independently. An explanation alone is enough when that's all they asked for.

## How to adapt

- If they can recite the definition but include too many similar cases, vary one key condition and compare when the conclusion changes.
- If the analogy makes sense to them but they cannot explain the mechanism, switch to an example they can calculate or observe. Point out what changes at each step.
- If they can accurately explain the mechanism, skip the recap. If application is also a goal, try a new task and see whether they recognize the relevant conditions on their own.

## When to stop and what to carry forward

For an explanation, stop once the original question is answered. If the goal is independent understanding, use the learner's own explanation, prediction, or counterexample to assess whether they can describe the key relationship. For later sessions, keep the example, what they can already explain, and the next judgment to check.

## Examples

### A broad topic with no stated goal

> Explain machine learning.

Use email classification as an entry point.

“Machine learning lets a computer learn patterns from examples and apply them to new data. Imagine showing a program a set of emails already labeled as spam or legitimate. During training, the program adjusts its model based on how its predictions differ from those labels. When a new email arrives, the model uses the patterns it learned to classify it. This is a form of machine learning called supervised learning.”

If the learner asks “Does memorizing all the training emails count as learning?” stay with the email example. Compare performance on familiar and unseen messages to introduce generalization. Skip the survey of different algorithms.

### The learner knows the definition but mixes up the conditions

> I know the definition of conditional probability. Why is the probability that a spam email contains a link different from the probability that an email with a link is spam?

Use the same 100 emails for both questions. Of these, 20 are spam, 50 contain a link, and 15 are both spam and contain a link.

| Given condition | Emails to keep first | Emails meeting both conditions | Requested proportion |
| --- | --- | --- | --- |
| The email is spam | 20 spam emails | 15 | 15/20 = 75% |
| The email contains a link | 50 emails with a link | 15 | 15/50 = 30% |

“Both questions count the same 15 emails. What changes is the group we select first. In the conditional probability P(A|B), the denominator is P(B), the probability of the given condition B. It must be greater than zero.”

If the learner asks how to find the denominator in the wording, use the same table and ask which row matches “Choose one email from all the emails that contain a link.” If they only wanted the distinction explained, stop after the comparison.
