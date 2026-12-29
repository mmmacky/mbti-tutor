# MBTI Tutor

I see my MBTI result as one data point from an assessment rooted in [Carl Jung’s theory of psychological types](https://www.myersbriggs.org/unique-features-of-myers-briggs/three-unique-instruments/home.htm). I believe each of us is part of what we call *big data*.

I built **MBTI Tutor** for Codex because I learn by connecting ideas. Sometimes those connections help a concept click. Sometimes I end up here.

<p align="center">
  <img src="assets/infp-study-plan.png" width="680" alt="INFP study plan. One quick question. 37 tabs later, the INFP connects a butterfly, a leaf, and a planet. It’s all connected!">
</p>

## A lesson in 37 tabs

> **You** · `$mbti-tutor` I'm an INFP. I have ten minutes to learn directed graphs for a coding project. Somehow I went from reading about butterflies to reading about Saturn.
>
> **Tutor** · Let's use your tabs. Each page is a dot. Each link is a one-way arrow. Imagine these are the only links.
>
> `Butterflies → Leaves → Saturn`
>
> You followed both arrows. Can you get back to **Butterflies**?
>
> **You** · Sure, I'd hit Back twice.
>
> **Tutor** · That works because your browser remembers the trip. A friend opens **Saturn** in a fresh tab. If we add `Saturn → Leaves`, which link does your friend still need to reach **Butterflies**?
>
> **You** · `Leaves → Butterflies`. Let me code it myself.
>
> **Tutor** · Try two tests. With the original links, your code should find a path to Saturn from Butterflies and none in reverse. Add both new links. Which result should change?

## Try it

Copy [`skills/mbti-tutor`](skills/mbti-tutor/) into `$HOME/.agents/skills/` for [Codex](https://developers.openai.com/codex/skills/). Start a prompt with `$mbti-tutor` and tell it what you're learning.

Your profile guides the first explanation. Your attempts, feedback, and time budget shape the next step. Ask for a hint, a deeper explanation, or exam practice. Say **“Save my progress”** to keep a short local note for next time when file access is available.

## Make it yours

INFP, INFP-T, and INFP-A share the [default INFP profile](skills/mbti-tutor/personal-profiles/INFP.md). It's the first of many possible profiles. You can also study without one.

Clone this repo and build your own **MBTI Tutor**. Add a Markdown file named after your type, such as `ENFP.md`, in [`personal-profiles/`](skills/mbti-tutor/personal-profiles/). The tutor will use it when you tell it your type.

I'd love to hear how other types learn. [Send me an example on GitHub](https://github.com/mmmacky/mbti-tutor/issues/new). Share your MBTI type, what you got stuck on, and the explanation that finally made it click. 😜
