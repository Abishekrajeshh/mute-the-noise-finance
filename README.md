# Mute the Noise

Paste your budget variances. The small ones go quiet, and the ones that matter come up with a draft comment. A person approves every comment before anything can be exported.

![Screenshot of the app](docs/screenshot.jpg)

**All sample data is synthetic.** The company and its numbers are made up. No employer data is used anywhere.

## Problem

At month-end, a variance report can have hundreds of rows. Most of them don't matter. An analyst still has to read each one, decide if it is worth explaining, and write the comment.

## Why I built it

I'm a Senior Financial Analyst. Month-end drowns analysts in noise, and I wanted to see only the signal.

I also didn't want a tool that makes up reasons. A system can see that overtime went over budget. It can't know why unless someone tells it. So the draft gives the numbers and leaves a gap for the reason, and I can't approve it until the gap is filled.

## Live demo

[Open the app](https://mute-the-noise-finance.netlify.app)

## What it does

- **Mutes small rows.** A row stays if it reaches both a dollar limit and a percent limit. A very large row stays whatever its percent. You set all three numbers.
- **Warns when small rows add up.** In the sample, four Facilities rows are each too small to show, but together they lower margin by $38,900. The app points that out.
- **Drafts a comment for each row that is left.** Drafts come from a fixed template, the row's numbers and your driver note. There is no AI model behind them.
- **Needs a person to approve.** Export stays locked until every comment is approved by a named reviewer. If you edit an approved comment, you have to approve it again.
- **Keeps a record.** The exported CSV has every row, including the muted ones, with the limits you used.

## How to run

Download the folder and open `index.html` in a browser. There is nothing to install.

To use your own rows, upload a CSV or paste from a spreadsheet with these columns:

| Column | What goes in it |
|---|---|
| Department | Team or cost center |
| Line item | Account name |
| Type | `Revenue` or `Expense` |
| Budget | A number |
| Actual | A number |
| Driver note | Optional. The reason for the variance |

`sample-variances.csv` shows the format. Your rows stay in the browser tab. The page only loads its font from Google Fonts. It doesn't send your rows anywhere, and nothing is saved when you close it.

## Limits

- The reviewer name is typed in, not a login. It is a record, not proof of identity.
- The starting limits ($25,000, 5% and $150,000) are examples. Use your own team's policy.

## What I learned

- One limit is not enough. A percent limit alone hides a big revenue miss. A dollar limit alone brings back rows that barely moved.
- Muted doesn't mean safe. Small rows can add up, so the tool has to keep watching what it hides.
- The approval step only means something if it can be undone by an edit. Otherwise the approved text and the exported text could be different.
