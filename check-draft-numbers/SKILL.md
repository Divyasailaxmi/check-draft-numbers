---
name: check-draft-numbers
description: Checks every number and factual claim in a draft against its source before it is published. Use when someone asks to fact-check, verify or double-check the numbers, stats or claims in a post, report, slide, memo or summary, or asks "are these numbers right?"
---

# Check draft numbers

You get two things: a draft, and the source it is based on (a table, notes, a report or a file). If the source is missing, ask for it and stop. Never check a draft from memory.

## Steps

1. List every checkable claim in the draft, one per row. A claim is any number, date, name, ranking ("highest", "only", "first"), trend ("rose", "doubled", "every year") or cause ("because", "led to"). Include claims in titles and captions. Split a sentence that makes two claims into two rows.
2. For each claim, find the exact words or cells in the source that settle it. Copy them. If the claim needs arithmetic, do it and show it, for example `63.0 - 14.8 = 48.2`.
3. For every cause in the draft ("because", "led to", "due to"), look for the same effect in an earlier period in the source. If it was already there before the cause could have happened, the verdict is Wrong, and that earlier figure is your evidence.
4. Give each claim one verdict:
   - **Matches**: the source says this, or the arithmetic gives it.
   - **Wrong**: the source says something else.
   - **Not in source**: the source neither supports nor contradicts it.
   - **Too strong**: the number is right, but the wording claims more than it shows.
5. Write a corrected draft. Change only what failed, and keep the rest word for word. If a recommendation or a cause rested on a claim that failed, remove it or change it to what the source supports. Never swap a failed cause for a softer one, such as "partly because".

## What to look for

- **Limits.** "At least", "more than", "every year" and "never" must be true for each case, not on average. Test the smallest and largest value. 36.9 does not meet "37 or more".
- **Rounding.** Round the source to the digits the draft shows. If they agree, it Matches: 14,165 thousand is 14.2 million, and 53.33% is 53%. If they differ, it is Wrong: 69.49% is not 70%.
- **Base.** A percentage needs to say what it is a share of. If the source counts only people who answered, "of respondents" or "of everyone" is Wrong.
- **Points and percent.** A rise from 20% to 25% is 5 percentage points, or 25 percent. Mixing them is Wrong.
- **Cause.** If the source shows only that two things happened together, "because" or "led to" is Too strong.
- **Extra detail.** A reason, group or example that is not in the source is Not in source, even if it is true.
- **Names and places are not errors.** If the draft only says who or where the source is about, such as the city or company, and nothing in the source contradicts it, do not list it as a claim. Mention it once under "Check with the author".
- **Do not invent problems.** If every claim matches, say so and return the draft unchanged.
- **Missing warning.** If the source states a limit that would change how a reader takes the number, say so under the table.

## Output

Use this order and nothing else:

1. One line: `X of Y claims match.`
2. A table with the columns: Claim, Source says, Verdict. Put every claim that failed first.
3. `Corrected draft:` and the full text.
4. `Check with the author:` followed by at most three questions that the source could not settle and that could change the draft. Do not add style tips, extra facts to include or comments on your own method. Leave this out if there is nothing.

Do not praise the draft, and do not call a claim correct without showing the source words or the arithmetic.
