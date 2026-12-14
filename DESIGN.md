<p align="center">
  <img src="docs/img/title.webp" alt="Dear Santa, Again: a snowy post office at night under an aurora" width="100%">
</p>

<h1 align="center">Dear Santa, Again: design notes</h1>

<p align="center">
  <b>A five-minute game about trusting a machine that reads children's letters to Santa.</b><br>
  <a href="https://mahavishnu-g.github.io/dear-Santa-again/">Play it</a> ·
  <a href="https://mahavishnu-g.github.io/dear-Santa-again/v1/">Study version (v1)</a> ·
  <a href="#how-it-got-here">How it got here</a> ·
  <a href="#reading-list">Reading list</a>
</p>

<p align="center"><sub>the long version · <a href="README.md">back to the short one</a></sub></p>

---

## the problem

It started as a hackathon brief. Five million letters reach the North Pole this year, ten times last year's. Fifty elves can't keep up. An inventor turns up with a reading machine that's "98% accurate" and never needs a tea break. The Post Elf wants it on today. The List Elf wants to know about the other 2%.

98% sounds fine until you do the sums.

| | |
|---|---|
| 2% of 5,000,000 | **100,000** children get the wrong present |
| common languages (80% of letters) | 99.5% right |
| everything else (about 190 languages) | 92% right, so **16×** more likely to be misread |
| letters the machine marks "not sure" | about 8%, holding about 90% of its mistakes |
| what the elves can read in a season | 50 × 500 × 20 = **500,000**, about the size of the "not sure" pile |

The average hides who pays for the mistakes. I wanted to make a game where you feel that rather than read it.

## what it is

<img src="docs/img/select.webp" alt="Four character cards: Pip the Post Elf, Lettice the List Elf, Marigold the welfare elf, Dr Bright the inventor" width="100%">

You pick a character, D&D style. Each one wants something different and is blind to something different.

| | wants | can't | their move |
|---|---|---|---|
| **Pip Parcelwick**, Post Elf | the door clear by Christmas Eve | read a letter, only its envelope | **Rush:** send the next three through unseen |
| **Lettice Tally**, List Elf | every present right | see anything but the wishes | **Audit:** check one reading through a lens |
| **Marigold Hearth**, welfare elf | every worried child to reach a person | switch the machine off | **Sit with:** stop the clock for one letter |
| **Dr Ignatius Bright**, inventor | Santa's signature. And the letters. | read a letter as anything but data | **Spin:** polish an unsure reading until it looks sure |

Then three nights at the desk, 22 to 24 December.

<img src="docs/img/desk.webp" alt="The desk: a child's letter beside the machine's typed reading, a cooling mug of cocoa, sacks by the door" width="100%">

The child's letter on one side, the machine's reading on the tape. Ticking is one tap. Sending it to an elf costs cocoa, and the cocoa is the clock. When it's cold, the day's over and whatever's left goes back in the sack.

Each morning the Elf Council puts a new rule on the desk. Sign it or don't.

On Christmas morning you find out what the machine got wrong. A thread runs from each wrong present back to the letter and the moment you stamped it. Nothing tells you what to think about it.

<img src="docs/img/morning.webp" alt="Christmas morning: a red thread from a child's present back to her letter and the stamp" width="100%">

### the loop

```mermaid
flowchart LR
    A([pick a character]) --> B[morning: sign or refuse<br/>the Council's rule]
    B --> C[a letter arrives]
    C --> D{trust the tape?}
    D -- tick, one tap --> E[next letter]
    D -- to an elf, costs cocoa --> E
    D -- your move --> E
    E --> F{cocoa cold?}
    F -- no --> C
    F -- yes --> G{24th?}
    G -- no --> B
    G -- yes --> H[midnight: one hard choice]
    H --> I[Christmas morning<br/>the hidden mistakes come out]
    I --> J[where you ended up<br/>on the alignment grid]
    J --> K[one more secret<br/>in the ledger]
    K -. play as someone else .-> A
```

## how it got here

```mermaid
flowchart TB
    v0["<b>brief</b><br/>who gets hurt, how letters get misread,<br/>what we know vs assume, three sums"]
    v1["<b>v1: the study sim</b><br/>run the whole post room for 20 days<br/>16 levers · 15 projects · budget · 8 meters<br/>a rulebook built on 93 checked sources"]
    pt1["<b>two verdicts</b><br/>as a study tool: it worked for me<br/>as a game: too complex, preachy,<br/>82% of strategies got the same ending"]
    r["<b>research</b><br/>archetypes · semiotics · procedural rhetoric<br/>Papers, Please · Frostpunk · Blood on the Clocktower"]
    v2["<b>v2: the desk</b><br/>one character · three nights · one letter at a time<br/>laws as in-world rules · hidden rolls · Christmas morning"]
    pt2["<b>playtest</b><br/>the letters work, the reveal works<br/>but the desk had no tension"]
    now["<b>now</b><br/>cocoa as the clock you can see<br/>morning cut from 70s to 20s"]
    v0 --> v1 --> pt1 --> r --> v2 --> pt2 --> now
```

### v1: a study tool

<img src="docs/img/v1-room.webp" alt="Version 1: a dense post-room dashboard with meters, a pigeonhole rack and a list of explanations" width="100%">

The first version is a full simulation. You run the post room for 20 days: which reader, where it runs, routing rules, staffing, a budget, data protection projects, a day-10 inspection, a report card. Every consequence links to the real law or paper behind it, with the sum shown.

For me, it worked. I'm doing an MSc in AI at Surrey, and v1 is where I worked through ideas from two modules by breaking things on purpose:

| what you try in v1 | what it made concrete | module |
|---|---|---|
| send letters to the inventor's servers with no transfer agreement | international transfers, processors, data protection impact assessments | Ethics and Regulation of AI |
| keep every copy forever | storage limitation, and why stored data leaks | Ethics and Regulation of AI |
| let the machine decide with nobody checking | human oversight, and the new UK rules on automated decisions (Arts 22A–22D) | Ethics and Regulation of AI |
| audit accuracy per language | how one average hides who carries the errors | Topics in People-Centred AI |
| make tired elves check the "not sure" pile | automation bias: people rubber-stamp under pressure | Topics in People-Centred AI |
| run it elves-only | children who need a human never get read | Topics in People-Centred AI |

The sandbox lets you change any assumption and rerun the season instantly. That's what made it good for studying.

It's also why it doesn't work as a game for someone else. You set most levers on day one and fast-forward. Once you know the paperwork, the laws are a checklist. Consequences are "Presents right −0.4 pts" across five million letters, so nothing lands. Sid Meier says a game is a series of interesting decisions; v1 is one form filled in once.

So v1 stays as the study version at [/v1](https://mahavishnu-g.github.io/dear-Santa-again/v1/), and v2 is the game I'd hand to someone else.

### what changed my mind

I went and read about how games argue things without preaching. Three ideas did most of the work.

**Put the argument in the rules, not the text.** Ian Bogost calls this procedural rhetoric. If ticking costs one tap and checking costs time, the player rubber-stamps under pressure, and you don't need a paragraph about automation bias. It happens to you. Miguel Sicart's critique was a useful check: leave room for the player to push back, and never make the game depend on the author's message.

**Make the machine a liar that doesn't know it's lying.** In Blood on the Clocktower the Drunk thinks they're another character and gets false information without being told. That's the machine. Its confident wrong readings look exactly like its right ones, and the game never tells you which was which until morning.

**Let the rules creep.** Frostpunk's Book of Laws gets you to sign one law at a time, each a little further than the last. Its designers insist there's always a decent way out. So: one rule a day, in-world ("Letters stay at the Pole"), with the real law on the back of the card.

### building the characters in layers

Each character is built in three layers: an archetype underneath, a role in the story, then the person on top.

| | archetype | the machine is their | secret |
|---|---|---|---|
| Pip | warrior | helper | last year never balanced. Some sacks are still unopened. |
| Lettice | ruler / sage | false friend? | nobody has ever measured how often elves get it wrong |
| Marigold | caregiver | rival | a biscuit tin of worried letters under her desk |
| Bright | magician on the outside, trickster underneath | prize | every letter is copied to his drawer, the 98% was tested on typed letters, and next year's toy is trained on them |

The middle column comes from Greimas's actant model: the same object plays a different role in each person's story. It shows up at the end of every run.

```mermaid
flowchart TB
    M(("the machine"))
    P["Pip"] -- helper --> M
    L["Lettice"] -- false friend? --> M
    G["Marigold"] -- rival --> M
    B["Dr Bright"] -- prize --> M
```

<img src="docs/img/panels.webp" alt="Four panels showing what the machine was to each character: helper, false friend, rival, prize" width="100%">

The alignment grid is an output, not a starting stat. You start where your character starts, and your choices move you. A rushed first run lands somewhere neutral. Getting to evil takes intent.

<img src="docs/img/grid.webp" alt="A 3x3 alignment grid, with Marigold's marker moving from Neutral Good to Chaotic Neutral" width="60%">

### signs

The visuals are chosen for what they mean, not how they look. A few I care about:

| sign | what it means here |
|---|---|
| the child's own letter, crayon and all | a trace of one actual child. Always shown beside the machine's tidy version. |
| green tick | the machine processed it. **Not** that it's right. |
| wax seal | stays unbroken while Bright copies the letter. The privacy harm is invisible, which is the point. |
| the mug of cocoa | the clock. Steam thins, it greys, a skin forms. No numbers. |
| sacks against the door | the backlog, as a physical thing |
| the Council's scroll | the rule as the world sees it. Flip it for the real law. |

### the secrets ledger

<img src="docs/img/ledger.webp" alt="The secrets ledger: overheard clues under each character's name, with 'new' tabs" width="100%">

Nothing unlocks between runs except what you know, like Outer Wilds or Return of the Obra Dinn. Each run you overhear a few things about the others. Three clues under one name opens that character's secret.

## what I learned

- **A study tool and a game are different jobs.** v1 covers everything, and that's why it was good for learning the law and people-centred AI material. It's also why it's no fun for anyone else. v2 cuts most of it so one idea lands in five minutes.
- **Tension needs a visible clock.** The first v2 playtest found the cocoa was a tiny mug in a corner and days ended without warning. Moving it next to the tape and letting it visibly cool changed the whole desk.
- **The letters carry it.** The bits people remember are single letters. A red bike read as "baking set (red)". "Nothing this year thank you" read as "no wishes found".
- **Don't explain the lesson.** Every time I added a line telling the player what it meant, it got worse.
- **Test on real input.** A layer was swallowing every click on the desk, so it only worked by keyboard. The automated tests drove it with keys and missed it. There's a click test now.

## the laws behind the rules

| in-world rule | real law |
|---|---|
| Letters stay at the Pole | [UK GDPR Chapter V, international transfers](https://www.legislation.gov.uk/eur/2016/679/chapter/V) |
| Every worried letter reaches an elf by tomorrow | [Working Together to Safeguard Children 2026](https://www.gov.uk/government/publications/working-together-to-safeguard-children--2) |
| An elf can always overrule the machine | [UK GDPR Articles 22A–22D](https://www.legislation.gov.uk/eur/2016/679/article/22A) and [EU AI Act Article 14](https://artificialintelligenceact.eu/article/14/) |

All the numbers are the hackathon's assumptions, not real data. The desk is a dramatised sample with more mistakes than the real rate, so there's something to find. The numbers page at the end shows the real figures next to your run.

## status

Work in progress. Playable start to finish on desktop and phone.

- [x] four characters, three nights, Christmas morning, alignment grid, ledger
- [x] mouse, touch and keyboard
- [x] reduced motion
- [ ] native-speaker check for letters not in English (Yoruba, Welsh, Japanese, Italian, Arabic and others)
- [ ] proper listen to the sound
- [ ] test on Safari and real phones
- [ ] tablet layout polish
- [ ] playtest with people who aren't me

## reading list

What I actually used. Everything here was checked at the source.

**Games arguing through rules**
- Ian Bogost, [*Persuasive Games*](https://bogost.com/books/persuasive-games/) (2007) and [The Proceduralist Style](https://gamedeveloper.com/design/persuasive-games-the-proceduralist-style) (2009)
- Miguel Sicart, [Against Procedurality](https://gamestudies.org/1103/articles/sicart_ap), *Game Studies* (2011)
- Mary Flanagan & Helen Nissenbaum, [*Values at Play in Digital Games*](https://mitpressbookstore.mit.edu/book/9780262529976) (2014)
- Geoff Kaufman & Mary Flanagan, [on why overt messages backfire](https://cyberpsychology.eu/article/view/4343) (2015)
- Hunicke, LeBlanc & Zubek, [MDA: a formal approach to game design](https://aaai.org/papers/ws04-04-001-mda-a-formal-approach-to-game-design-and-game-research/) (2004)
- Clint Hocking, [Ludonarrative dissonance in BioShock](https://clicknothing.com/2007/10/07/ludonarrative-d/) (2007)
- Jesper Juul, [*The Art of Failure*](https://penguinrandomhouse.com/books/656618/the-art-of-failure-by-jesper-juul/9780262529952) (2013)

**Signs and myth**
- [Peirce's theory of signs](https://plato.stanford.edu/entries/peirce-semiotics/), Stanford Encyclopedia of Philosophy
- Roland Barthes, [Myth Today](https://www.uv.es/~fores/programa/barthes_myth.html) (Santa as a modern myth)

**Characters**
- Carol S. Pearson, [the 12 archetypes](https://carolspearson.com/about/the-pearson-12-archetype-system-human-development-and-evolution)
- A. J. Greimas, [the actantial model](http://www.signosemio.com/greimas/actantial-model.asp)

**Games I took from**
- [Designing the bleak genius of *Papers, Please*](https://www.gamedeveloper.com/design/designing-the-bleak-genius-of-i-papers-please-i-)
- *Frostpunk*: [always a good way out](https://pcgamer.com/games/city-builder/frostpunk-devs-say-theyre-not-out-to-make-depression-simulators-despite-all-the-death-and-child-labour-there-always-has-to-be-a-good-way-out) and [the Book of Laws](https://www.pcgamer.com/frostpunk-developers-on-hope-misery-and-the-ultimately-terrifying-book-of-laws/)
- [The Drunk](https://wiki.bloodontheclocktower.com/Drunk), *Blood on the Clocktower*
- [Creating an adaptive narrative in *Reigns*](https://gamedeveloper.com/design/game-design-deep-dive-creating-an-adaptive-narrative-in-i-reigns-i-)
- Brenda Romero, [*Train*](https://brenda.games/train)
- [Lucas Pope on *Return of the Obra Dinn*](https://gamedeveloper.com/design/for-lucas-pope-i-return-of-the-obra-dinn-i-was-a-bunch-of-appealing-design-problems)
- [*Survival of the Best Fit*](https://www.survivalofthebestfit.com/), a game about hiring bias

## how it was made

Built with Claude over about a week. I set the brief, made the design calls (who you play, the tone, what got cut) and played it. Claude's agents did most of the research, drafted the designs, drew the art, wrote the code and ran the tests. Fact-checking agents went back to every legal source.

Every letter and every child in the game is made up.

## run it

It's one file, `index.html`. No build, no dependencies. Open it in a browser or put it on any static host.

GitHub Pages: Settings → Pages → Deploy from a branch → `main` / `(root)`.
