# check-draft-numbers

An AI skill that checks every number and claim in a draft against its source before you publish it.

Give it a draft and the source behind it. It returns a table showing what the source really says about each claim, a verdict for each one, and a corrected draft.

## How to use it

- **Claude Code:** copy the `check-draft-numbers` folder into `.claude/skills/` in your project, then ask "Can you double-check the numbers in this before I post it?"
- **Any other AI chat:** paste the text of [`SKILL.md`](check-draft-numbers/SKILL.md), then your draft and its source.

## Example

This is a real run. The draft is wording from a budget memo that had to be corrected before it was published.

**Input**

> DRAFT: Los Angeles Fire's contracts ran $37 million or more over budget, three years in a row. In 2026 the gap was $48.2 million, because of the January 2025 wildfires.

Source: Fire Department contract account, millions of dollars

| Fiscal year | Adopted budget | Actual spending |
|---|---|---|
| 2024 | 13.39 | 53.09 |
| 2025 | 17.40 | 54.30 |
| 2026 | 14.77 | 62.96 |

Note: fiscal year 2024 ended June 30, 2024. City reports list wildfire cost-sharing agreements as one of several items in the 2026 overspending.

**Output** (table and corrected draft, copied from the run)

2 of 4 claims match.

| Claim | Source says | Verdict |
|---|---|---|
| "ran $37 million or more over budget" | 2025: 54.30 - 17.40 = 36.90, which is below 37. | Wrong |
| "because of the January 2025 wildfires" | 2024: 53.09 - 13.39 = 39.70 overspend, before the wildfires. Fiscal 2024 "ended June 30, 2024." The note says wildfire cost-sharing is "one of several items in the 2026 overspending." | Wrong |
| "over budget, three years in a row" | 2024: 39.70 over. 2025: 36.90 over. 2026: 62.96 - 14.77 = 48.19 over. | Matches |
| "In 2026 the gap was $48.2 million" | 62.96 - 14.77 = 48.19, which rounds to 48.2. | Matches |

> Corrected draft: Los Angeles Fire's contracts ran over budget, three years in a row. In 2026 the gap was $48.2 million.

The run also listed three questions for the author, left out here.

## What testing changed

The skill was run 12 times in three rounds, on five drafts. Each run was a separate request with no earlier chat. One draft was fully correct, to see whether the skill would invent problems.

| What went wrong | What changed |
|---|---|
| It called a correct number wrong, because 14,165 thousand was written as 14.2 million | The rounding rule now compares at the digits the draft shows |
| It proved an airline was not the most likely to cancel, but kept the advice to avoid it | Advice that rests on a failed claim is now removed or changed |
| It missed that the overspending began before the event blamed for it | Checking earlier periods is now its own step |

In the last round, it caught the planted and known mistakes in three drafts and passed the correct draft in both runs.

## Known limits

- The opening count can be wrong. In one of the last six runs it said "6 of 8 claims match" when its own table showed 3 of 8. Trust the table.
- Five drafts is a small test, and the drafts used for fixing were also used for the final round.
- It checks a draft against the source you give it. It cannot tell you whether the source is right.

Made with Claude.
