# Monthly budget template for Google Sheets and Excel

Write down each expense once, with a category. The Budget tab shows what you spent and what is left, and the Year tab shows all twelve months.

**[Download the free template (.xlsx)](../templates/monthly-budget-template.xlsx)** · no macros, no sign-up · [Step-by-step guide with examples](https://papercells.pages.dev/monthly-budget-google-sheets)

![Monthly budget template in Google Sheets, with made-up numbers](../images/monthly-budget.png)

## Start

1. Download the file. In Google Sheets, open a blank spreadsheet and choose File > Import > Upload. In Excel, open the file.
2. Clear the made-up examples in the sand-colored cells.
3. Type your own values in those cells only. Everything else is a formula.

## Common questions

### Missing from the table is not 0

Some rows in the Log have a category that is not in the Budget table, often because of a typing difference. Correct the word in the Log, or add the category to the table.

### How do I start the next month?

Change the date in Budget B1 to the first day of that month. Keep the same Log for the whole year.

### How do I add a category?

Copy the last row of the Budget table down and type the new name. Do the same on the Year tab.

### How do I enter money I got back?

Use a minus sign in the Log. A return of 8.90 is -8.90 in the same category.

## Formulas you can add

These are not in the file. The cells named here are empty, unless the text says that the formula replaces another one.

| Tab and cell | Formula | What it does |
| --- | --- | --- |
| Budget F5 | `=IF(B5=0,"",C5/B5)` | Share of each budget that is used. Copy it down and format it as a percentage. |

## Every formula in the file

The first formula of each block, with the cells it fills. When you copy it down or to the right, the row numbers and column letters without a $ move with it.

**Budget** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| C5:C15 | Spent | `=SUMIFS(Log!$D:$D,Log!$C:$C,$A5,Log!$A:$A,">="&$B$1,Log!$A:$A,"<"&EDATE($B$1,1))` |
| D1 | Missing from the table (should be 0) | `=SUMIFS(Log!D:D,Log!A:A,">="&B1,Log!A:A,"<"&EDATE(B1,1))-SUM(C5:C40)` |
| D2 | Income minus everything spent | `=B2-SUM(C5:C40)` |
| D5:D15 | Left | `=B5-C5` |
| E5:E15 | Left per day | `=IF(AND(TODAY()>=$B$1,TODAY()<EDATE($B$1,1)),D5/(EDATE($B$1,1)-TODAY()),"")` |

**Year** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| A2:A12 | Spent | `=Budget!A5` |
| B2:M12 |  | `=SUMIFS(Log!$D:$D,Log!$C:$C,$A2,Log!$A:$A,">="&B$1,Log!$A:$A,"<"&EDATE(B$1,1))` |
| C1:M1 |  | `=EDATE(B1,1)` |

## Related templates

- [Biweekly paycheck budget](biweekly-paycheck-budget-google-sheets.md)
- [Debt payoff: snowball and avalanche](debt-snowball-avalanche-spreadsheet.md)
- [Meal plan and grocery list](meal-plan-grocery-list-google-sheets.md)
- [All 12 templates](../README.md)

Made by [PaperCells](https://papercells.pages.dev), with the help of AI tools. Free to use and change, not to resell. General information only, not financial, tax or legal advice.
