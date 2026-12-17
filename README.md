# Titanic Survivors

A Power BI report on 891 passengers of the RMS Titanic, rebuilt as a single interactive HTML page: who survived, and how survival divided by sex, class, age, family size and port of embarkation.

![Overview page of the Power BI report](titanic-overview.jpg)

*The report page, exported from Power BI.*

## The question

The sinking is famous; the pattern inside it is the interesting part. Did class decide who lived? Did sex? Did age, or the size of the family someone was travelling with? The report puts those four against each other on one page, with the counts beside every rate so a small group cannot look like a big finding.

## Try it

`index.html` is an HTML adaptation of the report. Same figures, same questions, rebuilt so the filters can be tried without Power BI installed. It is not a Power BI Service share and not a screenshot: every rate and counter is recalculated in the browser from the same table, so a filter moves the whole page at once.

Filters: class, sex, age group, port of embarkation and family size band. The address bar takes them too, for example `index.html?sex=Female&cls=1st%20class`.

The page is themed around the ship: a slow drifting background and a 1912 photograph of the Titanic across the top. There is also an instrumental piece behind a play button in the header. It is off by default, it never autoplays, and the page reads and works exactly the same with the sound off.

## What the numbers say

1. **342 of 891 passengers survived, 38.4%.** That is the sample in this dataset, not the whole ship: about 1,317 people sailed as passengers. The fares on their tickets total 28,704.80, and the average fare is 32.22 in 1912 pounds.
2. **Sex is the strongest split.** Women survived at 74.2% (233 of 314), men at 18.9% (109 of 577).
3. **Class comes second.** First class 63.0%, second 47.3%, third 24.2%. Put the two together and the gap is the story: first class women 96.8%, third class men 13.5%.
4. **Children did better than adults.** 58.0% of children survived against 38.9% of adults.
5. **The missing ages are not neutral, and the model's age bands have a hole.** 177 rows carry no recorded age. The Missing band shows 185, because the bands stop at 65 (child 0 to 12, teenager 13 to 19, adult 20 to 50, senior 51 to 65), so 8 passengers aged 66 to 80 are filed as missing even though their age is recorded. The band's 28.6% survival rate is not the rate of the 177 whose age is genuinely unknown, which is 29.4%; the 8 over-65s survived once between them.
6. **Family size is not monotonic.** Solo travellers survived at 30.4%, three relatives at 57.8%, four at 72.4%, and families of seven or more at 16.0%. The report's own bands hide the solo travellers, which is noted on the page.

## Data

891 rows, one per passenger, from the public Titanic training dataset: passenger id, survival, ticket class, name, sex, age, siblings and spouses aboard, parents and children aboard, ticket number, fare, cabin, port of embarkation, plus derived columns for family size and age group.

What this repository publishes is the analysis page and its aggregates. The page carries no passenger names, ticket numbers or cabin numbers.

## Source and licence

The file is the training set from the public Titanic dataset, the same 891 rows that ship as `train.csv` in the Kaggle competition of that name. Two honest notes about it:

- The underlying facts are public historical records of the 1912 sinking, which is why the same 891 rows appear in mirrors, tutorials and teaching sets across the internet.
- Kaggle's competition pages do not state an open licence for the file, and I could not load them to check at the time of writing (the site refused the request). So this repository does not claim a licence for the data. It publishes the analysis, the method and the aggregate figures, and leaves the passenger-level file where it came from.

## The photograph and the sound

- **The photograph** is `titanic.jpg`, a 1912 view of the ship from the port bow: [File:RMS_Titanic_3.jpg](https://commons.wikimedia.org/wiki/File:RMS_Titanic_3.jpg) on Wikimedia Commons. The file page states it is in the public domain, on two grounds: the author died in 1923, and the work was published before 1931, so it is free of known copyright restrictions. It is scaled down for the web and otherwise unchanged.
- **The instrumental** is `hymn.mp3`, written and synthesized for this page: a slow four-chord arpeggio, 54 seconds, generated from oscillators rather than performed or sampled. There is no recording of anyone's music in this repository, so nothing here needs a music licence. It plays only when the button is pressed.

Both files sit in the repository and are loaded from it, so the page still makes no external requests.

## Tools

Power BI Desktop for the model and the report page. The web adaptation is HTML, CSS and vanilla JavaScript, one file with no external requests, so it works offline and loads nothing from a third party.

## Files

- `index.html` the interactive page
- `README.md` this file
- `titanic-overview.jpg` the original Power BI report page, exported from Power BI
- `titanic.jpg` the 1912 photograph, public domain
- `hymn.mp3` the instrumental, synthesized for this page

## What is not in this repository

The Power BI file and the passenger-level table. The report file is not needed to read the analysis, and republishing the row-level file is the part the licence note above declines to claim.

## What I would add next

- A model that separates the effects, rather than reading them one at a time: class and sex together already explain most of the gap.
- The full passenger list instead of the training sample, to check whether the rates hold.
- A proper treatment of the 185 missing ages instead of setting them aside as a group.
