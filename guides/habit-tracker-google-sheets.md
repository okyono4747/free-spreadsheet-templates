# Habit tracker template for Google Sheets and Excel, with streaks

One habit, one x per day. The sheet counts your current streak, your best streak and the days done each week. A second count, the week streak, is for habits you do not plan every day.

**[Download the free template (.xlsx)](../templates/habit-tracker-template.xlsx)** · no macros, no sign-up · [Step-by-step guide with examples](https://papercells.pages.dev/habit-tracker-google-sheets)

## Start

1. Download the file. In Google Sheets, open a blank spreadsheet and choose File > Import > Upload. In Excel, open the file.
2. Clear the made-up examples in the sand-colored cells.
3. Type your own values in those cells only. Everything else is a formula.

## Common questions

### My streak shows 0 but I did it yesterday

It only shows 0 when both today and yesterday are empty. If today is still empty, the count uses yesterday, so you do not lose the streak in the morning. Check that column A has today's date and that you typed the letter x.

### I start on a different day

Change the date in A2. Then change G2 to the Monday of that week. All other dates follow.

### I only plan the habit four times a week

Use the current week streak in E4. It counts weeks in a row with at least 4 days done. Until this week reaches 4, it shows last week's streak, so it does not drop to 0 every Monday.

## Formulas you can add

These are not in the file. The cells named here are empty, unless the text says that the formula replaces another one.

| Tab and cell | Formula | What it does |
| --- | --- | --- |
| Habit I2 | `=IF(H2>=$K$1,1,0)` | Your own weekly target. Type the target in K1, for example 5. This replaces the formula in I2. In I3 use `=IF(H3>=$K$1,I2+1,0)`, copied down. In E4, change `>=4` to `>=$K$1`. |
| Habit L2 | `=COUNTIFS(A:A,">="&K2,A:A,"<"&EDATE(K2,1),B:B,"x")` | Days done in one month. Type the first day of that month in K2. |

## Every formula in the file

The first formula of each block, with the cells it fills. When you copy it down or to the right, the row numbers and column letters without a $ move with it.

**Habit** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| A3:A366 | Date | `=A2+1` |
| C2 | Streak | `=IF(B2="x",1,0)` |
| C3:C366 | Streak | `=IF(B3="x",C2+1,0)` |
| E1 | Current streak | `=IFERROR(N(INDEX(C:C,MATCH(TODAY(),A:A,0)-IF(INDEX(B:B,MATCH(TODAY(),A:A,0))="x",0,1))),0)` |
| E2 | Best streak | `=MAX(C:C)` |
| E3 | Days done this week | `=COUNTIFS(A:A,">="&TODAY()-WEEKDAY(TODAY(),2)+1,A:A,"<="&TODAY(),B:B,"x")` |
| E4 | Current week streak | `=IFERROR(N(INDEX(I:I,MATCH(TODAY(),G:G,1)-IF(INDEX(H:H,MATCH(TODAY(),G:G,1))>=4,0,1))),0)` |
| G3:G54 | Week from | `=G2+7` |
| H2:H54 | Days done | `=COUNTIFS(A:A,">="&G2,A:A,"<"&G2+7,B:B,"x")` |
| I2 | Week streak | `=IF(H2>=4,1,0)` |
| I3:I54 | Week streak | `=IF(H3>=4,I2+1,0)` |

## Related templates

- [Meal plan and grocery list](meal-plan-grocery-list-google-sheets.md)
- [Monthly budget](monthly-budget-google-sheets.md)
- [All 12 templates](../README.md)

Made by [PaperCells](https://papercells.pages.dev), with the help of AI tools. Free to use and change, not to resell. General information only, not financial, tax or legal advice.
