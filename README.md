<p align="center">
  <img src="docs/img/title.webp" alt="Dear Santa, Again: a snowy post office at night" width="100%">
</p>

<h1 align="center">Dear Santa, Again</h1>

<p align="center">
  <b>A five-minute game about trusting a machine that reads children's letters to Santa.</b><br>
  <a href="https://mahavishnu-g.github.io/dear-Santa-again/"><b>Play it</b></a> ·
  <a href="https://mahavishnu-g.github.io/dear-Santa-again/v1/">Study version (v1)</a> ·
  <a href="DESIGN.md">Design notes</a>
</p>

<p align="center"><sub>work in progress · built with Claude</sub></p>

---

Five million letters, one machine that's "98% accurate". That's still **100,000 wrong presents**, and most of them go to kids writing in less common languages, who are **16× more likely** to be misread.

You pick an elf (or the inventor), work the letter desk for three nights while your cocoa goes cold, and find out on Christmas morning what the machine got wrong.

<img src="docs/img/desk.webp" alt="The desk: a child's letter beside the machine's reading, a cooling mug of cocoa" width="100%">

| | wants | their move |
|---|---|---|
| **Pip**, Post Elf | the door clear | Rush: send three through unseen |
| **Lettice**, List Elf | every present right | Audit: check one reading |
| **Marigold**, welfare elf | worried kids reach a person | Sit with: stop the clock |
| **Dr Bright**, inventor | Santa's signature, and the letters | Spin: make an unsure reading look sure |

Each has a secret. Play as someone else to find it.

<img src="docs/img/morning.webp" alt="Christmas morning: a thread from a child's present back to her letter" width="100%">

## how it got here

```mermaid
flowchart LR
    a[hackathon brief] --> b[v1: study sim<br/>16 levers, 93 sources]
    b --> c[good for learning<br/>bad as a game]
    c --> d[read up on game design]
    d --> e[v2: one desk, one letter at a time]
```

**v1** is a full simulation of the post room, where every consequence links to the real law. It's how I worked through my Ethics and Regulation of AI and People-Centred AI modules. As a game for anyone else, though, it was a form you filled in once. The full story, research and reading list are in [the design notes](DESIGN.md).

**v2** keeps one idea and makes you feel it. Three things did most of the work:
- **Put the argument in the rules.** Ticking is one tap, checking costs cocoa, so you rubber-stamp under pressure. ([Bogost](https://bogost.com/books/persuasive-games/))
- **The machine doesn't know it's wrong.** Its bad readings look exactly like its good ones. ([the Drunk in *Blood on the Clocktower*](https://wiki.bloodontheclocktower.com/Drunk))
- **Laws creep.** One in-world rule a day, with the real law on the back. ([*Frostpunk*](https://www.pcgamer.com/frostpunk-developers-on-hope-misery-and-the-ultimately-terrifying-book-of-laws/))

<details>
<summary><b>the real laws behind the rules</b></summary>

| in the game | in real life |
|---|---|
| Letters stay at the Pole | [UK GDPR Chapter V](https://www.legislation.gov.uk/eur/2016/679/chapter/V) |
| Worried letters reach an elf by tomorrow | [Working Together to Safeguard Children 2026](https://www.gov.uk/government/publications/working-together-to-safeguard-children--2) |
| An elf can always overrule the machine | [UK GDPR Arts 22A–22D](https://www.legislation.gov.uk/eur/2016/679/article/22A), [EU AI Act Art 14](https://artificialintelligenceact.eu/article/14/) |

The numbers come from the hackathon's facts card. They're assumptions, not real data.
</details>

<details>
<summary><b>to do</b></summary>

- [ ] native-speaker check on the non-English letters
- [ ] test on Safari and real phones
- [ ] playtest with people who aren't me
</details>

---

<sub>Built with Claude: I set the brief and made the calls, and Claude's agents did most of the research (that I read and verified, ex. GDPR legislation), art and code. All letters and kids are made up. One file, no build. Open <code>index.html</code>.</sub>
