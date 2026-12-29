# MBTI Tutor

I see my MBTI result as one data point from an assessment rooted in [Carl Jung’s theory of psychological types](https://www.myersbriggs.org/unique-features-of-myers-briggs/three-unique-instruments/home.htm). I believe each of us is part of what we call *big data*.

I can follow a worked example and still get stuck when the question changes. I built **MBTI Tutor** for Codex to help bridge that gap. A shared MBTI profile guides the first explanation. Your questions, attempts, and feedback shape what comes next.

## Try it

Copy [`skills/mbti-tutor`](skills/mbti-tutor/) into `$HOME/.agents/skills/` for [Codex](https://developers.openai.com/codex/skills/), then try this prompt.

> $mbti-tutor I know the formula for conditional probability, but I keep picking the wrong denominator. Show me one example, then let me try a variation.

The tutor uses the same set of emails to compare “spam **given a link**” with “a link **given spam**.” Then it changes one condition and leaves the next decision to you.

## Profiles and progress

- **Available today** — INFP, INFP-T, and INFP-A share [one teaching profile](skills/mbti-tutor/personal-profiles/INFP.md). It’s the default. For other types, the tutor follows your goals and work so far.
- **Study modes** — Explore a concept, solve a problem, build a project, memorize material, review, or organize notes. Ask for a quick pass, exam practice, or a deeper explanation.
- **Resume later** — Ask to save your progress. With file access, the tutor keeps a short local note in `learning-history/`, separate from the shared profile.
