<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./night.svg">
    <img src="./banner.svg" alt="its3li · علي — A black cat in a red scarf watches the Nile from a Cairo rooftop." width="100%">
  </picture>
</p>

I’m **Ali (علي)**, a full-stack developer from Egypt. I build web apps, AI tools and APIs in TypeScript and Python. A lot of my work is for people who read and write in Arabic.

The `3` in `its3li` stands for **ع**, the first letter of my name.

### Selected work <img src="./folder.svg" alt="" width="22">

**[Quran Word Timings](https://github.com/its3li/quran-word-timings)** · [Listen along](https://its3li.github.io/quran-word-timings/)<br>I timed Muhammad Al-Luhaidan’s recitation so a reader can highlight each word as he says it. The timings cover all 114 surahs and are free to use under CC0.

<details>
<summary>Why does the highlight sometimes go backwards?</summary>

In [Al-Mulk, verse 8](https://github.com/its3li/quran-word-timings/blob/main/data/muhammad-al-luhaidan/timings/067.json), the reciter says words 9 and 10 twice. The model heard them once. I could hear the second pair right where the timestamps had a gap.

I ran the gap through the model on its own and let it jump back in the text. Here’s the sequence the reader follows now.

`8 → 9 → 10 → 9 → 10 → 11`

I checked every repeat in Al-Baqarah by ear. Each mistake I found became a test for the next run.

</details>

**[Aniro](https://github.com/its3li/Aniro)** · [Website](https://aniro.vercel.app) · [Android download](https://github.com/its3li/Aniro/releases/latest)<br>An Arabic-first Android app for prayer times, Quran reading and recitation. I built the reader in React and the home screen widgets in native Android code.

**[Salaf AI](https://github.com/its3li/Salaf-AI)** · [Try it](https://salaf-ai.vercel.app)<br>An Islamic research assistant that can check a scholar’s own site before quoting them. [@955840tough](https://github.com/its3li/Salaf-AI/pull/7) helped fix early streaming and deployment issues.

**[Pith](https://github.com/its3li/pith)** · [Windows download](https://github.com/its3li/pith/releases/latest)<br>Say “Let’s meet on Tuesday, actually, Thursday.” Pith types “Let’s meet on Thursday.” Switch windows while it’s processing and the text goes to your clipboard instead.

<details>
<summary>Earlier projects and open source</summary>

I co-founded **GlideAPI**. I also built and ran **[Subaxis](https://github.com/its3li/Salaf-AI/pull/15)**. They were separate AI API services. Both have since shut down.

I used Pollinations to build [Imagio](https://github.com/its3li/Imagio), an Arabic and English image generator I’ve since archived. The Pollinations team also merged my fixes for [spreadsheet exports](https://github.com/pollinations/pollinations/pull/11641) and [chat links](https://github.com/pollinations/pollinations/pull/11642).

</details>

---

<img align="right" src="./desk.png" width="100" alt="A cat napping on a monitor with an envelope on the screen.">

### Let’s talk

[its.3li.03@gmail.com](mailto:its.3li.03@gmail.com) · [LinkedIn](https://linkedin.com/in/its3li)
