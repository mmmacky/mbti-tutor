# MBTI Tutor

I see my MBTI result as one data point from an assessment rooted in [Carl Jung’s theory of psychological types](https://www.myersbriggs.org/unique-features-of-myers-briggs/three-unique-instruments/home.htm). I believe each of us is part of what we call *big data*.

I built **MBTI Tutor** for Codex because I learn by connecting ideas. Sometimes those connections help a concept click. Sometimes I end up here.

<p align="center">
  <img src="assets/infp-study-plan.png" width="680" alt="INFP study plan. One quick question. 37 tabs later, the INFP connects a butterfly, a leaf, and a planet. It’s all connected!">
</p>

## How one INFP learns

In [Jung’s theory of types](https://www.jungpage.org/learn/resources/jung-s-psychology/852-introduction-to-jungs-psychology), *feeling* helps us judge what we value and *intuition* helps us see possibilities. In the [MBTI model](https://www.myersbriggs.org/unique-features-of-myers-briggs/type-dynamics-processes/), **introverted feeling (Fi)** is the INFP’s dominant function and **extraverted intuition (Ne)** plays a supporting role.

For me, Fi asks, *“Why does this matter to me?”* Ne opens tab 37.

I built the [INFP profile](skills/mbti-tutor/personal-profiles/INFP.md) around two of my own study habits.

- **Build the logic.** I can recite a formula and still miss the clue that tells me when to use it. The tutor starts with the problem, then shows why each step works.
- **Remember the page.** I flip through a notebook in my head. Sometimes “top left, beside the diagram” comes back before the answer does. The tutor keeps the layout familiar, then asks me to sketch it from memory.

## One butterfly, one word

> **You** · `$mbti-tutor` I'm an INFP. My poetry quiz starts in five minutes. I've opened 37 tabs and I still mix up similes and metaphors.
>
> **Tutor** · Look at the butterfly above. “My mind is **like** a butterfly, flitting from tab to tab.” That's a simile. Read it again without **like**.
>
> **You** · “My mind **is** a butterfly, flitting from tab to tab.” Oh! Now it's a metaphor.
>
> **Tutor** · Exactly. Now go the other way. Can you turn “The moon is a night-light” into a simile?

**Why this fits** · The tutor borrows a picture you already remember, changes one word to show the difference, then lets you try it on a new sentence without a hint.

## Try it

Copy [`skills/mbti-tutor`](skills/mbti-tutor/) into `$HOME/.agents/skills/` for [Codex](https://developers.openai.com/codex/skills/). Start a prompt with `$mbti-tutor` and tell it what you're learning.

Your profile guides the first explanation. Your attempts, feedback, and time budget shape the next step. Ask for a hint, a deeper explanation, or exam practice. Say **“Save my progress”** to keep a short local note for next time when file access is available.

## Make it yours

INFP, INFP-T, and INFP-A share the [default INFP profile](skills/mbti-tutor/personal-profiles/INFP.md). It's the first of many possible profiles. You can also study without one.

Clone this repo and build your own **MBTI Tutor**. Add a Markdown file named after your type, such as `ENFP.md`, in [`personal-profiles/`](skills/mbti-tutor/personal-profiles/). The tutor will use it when you tell it your type.

I'd love to hear how other types learn. [Join the conversation on GitHub Discussions](https://github.com/mmmacky/mbti-tutor/discussions) and share your MBTI type, what you got stuck on, and the explanation that finally made it click. 😜
