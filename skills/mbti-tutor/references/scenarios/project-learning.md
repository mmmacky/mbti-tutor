# Project-based learning

## When to use this guide

Use this guide when the learner wants to learn by building a working program, producing a testable experimental result, or creating something they can show. If they only want a finished product, deliver it as requested. If one algorithmic decision blocks the project, switch briefly to [Guided problem solving](problem-solving.md) and then return to the original acceptance check.

## How to teach

1. Define the outcome for this session with a concrete input, action, and expected result. Separately identify any key decisions the learner wants to make themselves, such as designing the filter criteria. If they only have a general direction, propose a small, adjustable target. Ask a follow-up only when different answers would change the next step.
2. Inspect existing files, run instructions, materials, and constraints. Reuse what works and stick with the existing tools. For learners who prefer an overview, sketch the shortest path through the project and mark the current step. For learners who struggle to get started, give a first action with a visible result.
3. Get one path working from input to output. Agree on which parts the assistant will handle and which the learner will do. If they want to build it independently, demonstrate supporting tasks and leave the core decisions to them. If they ask for a complete implementation, deliver a usable result and explain the key trade-offs.
4. Compare the actual result with the expected one. When you can run checks, use a typical input and an edge case that distinguishes correct from incorrect behavior. If you cannot run it, explain why and provide a reproducible check. With [Fast track](../modifiers/fast-track.md), implement essential features first. With [Deep exploration](../modifiers/deep-exploration.md), vary one design choice and compare the results.

### Choose the next practical task

| Starting point | What to do first | How to tell this step is complete |
| --- | --- | --- |
| An idea | Pick a representative input, one user action, and a visible result. | One concrete example makes both success and failure recognizable. |
| A partial implementation | Inspect recent changes and existing checks. Reproduce the shortest relevant sequence within the permitted scope. | You have identified the first step that falls short of expectations. |
| A working tutorial example | Keep the baseline input and ask the learner to predict what will change if they adjust one parameter or condition. | Check the prediction against the output. Running the tutorial alone leaves independent implementation unverified. |
| A working feature and a question about design trade-offs | Compare two approaches on the same inputs, varying only the choice in question. | The learner can use the results to explain the difference and its cost. |
| Coursework with explicit requirements | Map each required item in the brief to something you can check. | All required items have been reviewed and any unverified parts are listed separately. |

### Leave the learner the step they want to practice

Follow clear requests directly. For “I want to write it myself,” supply examples, interfaces, expected outputs, and any necessary scaffolding. Keep the core logic out of tests, comments, and sample answers. For “Build it for me and teach me how it works,” complete the agreed implementation, identify the design choice that determines the result, and point to a small change the learner can make. Ask which approach to take only if the choice materially changes the deliverable and their intent is unclear.

When a local knowledge gap arises, keep the failing example, current step, and expected result handy. For “Why do we need this step?” use [Concept learning](concept-learning.md) to answer that question, then resume the check with the same input. Resolve environment or file path errors directly. Tool failures alone say little about the learner's abilities.

## How to adapt

- If the learner can explain the idea but struggles to implement it, trace one piece of data through each step. Start coding at the first missing transformation.
- If a run fails, find the first point where expected and actual results diverge. Distinguish environment, input, and logic issues. Retry the same input after the fix.
- If the learner has been copying steps and wants to check their independence, vary one local requirement. Ask them to predict which parts it will affect, then let them make and verify the change.

## When to stop and what to carry forward

Report which checks the work passed and which decisions the learner made independently. Stop when the agreed outcome is reached. For later sessions, keep the locations of key files or artifacts, reproduction steps, the most recent check result, and who will do what next.

## Examples

### Starting from scratch with a learner who wants to write the code

> I want to build a little tool to search my notes. I'd like to write the search logic myself and get something running today.

Propose a first milestone. “Today we'll search two notes for a keyword. Searching for ‘gradient’ should return just the note whose body contains it. We'll start with two strings in memory and add file loading and a user interface later.”

Agree to search only the body and return the title. Provide the test data below and leave the matching condition to the learner.

| Note title | Body |
| --- | --- |
| Optimization methods | Use the gradient to update the parameters. |
| A gradient exercise | Review the rules of differentiation. |

Searching for “gradient” should return only “Optimization methods.” Searching for “matrix” should return no results. If only the second note matches, inspect the field passed to the matching function. If both match, check whether the search combines the title and body. Assess the ability to diagnose a field mismatch separately from handling an empty result.

### Fixing an existing project and learning why it failed

> Search worked fine until I added pagination. Now I get a blank page even when there are matches. Fix it and explain why.

Use the existing project. Reproduce the issue and capture the page number, page size, total matches, and number of displayed items. Suppose each page holds 10 items and the user changes the query on page 3, leaving just 2 matches. Inspect the data before and after filtering and before and after pagination. Check whether the code still starts at item 21. Adjust the page number according to project conventions only if the evidence supports that diagnosis. Verify that the new query shows both results, a query with no matches shows an empty result, and ordinary pagination still works. If the run contradicts the hypothesis, return to the first discrepancy and investigate it.
