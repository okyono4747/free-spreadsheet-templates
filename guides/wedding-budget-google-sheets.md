# Wedding budget template for Google Sheets and Excel

Type a total and the number of guests. The sheet splits the total over nine categories, shows the cost per guest and keeps track of what each supplier is still owed.

**[Download the free template (.xlsx)](../templates/wedding-budget-template.xlsx)** · no macros, no sign-up · [Step-by-step guide with examples](https://papercells.pages.dev/wedding-budget-split)

## Start

1. Download the file. In Google Sheets, open a blank spreadsheet and choose File > Import > Upload. In Excel, open the file.
2. Clear the made-up examples in the sand-colored cells.
3. Type your own values in those cells only. Everything else is a formula.

## Common questions

### Where do the shares come from?

They are a starting point that we chose, not a rule and not survey data. Change them to fit your plans and keep the total at 100%.

### A supplier is missing from the Budget tab

The Budget tab adds up suppliers by category. Choose a category in column B of the Payments tab, spelled the same way as in the Budget tab.

### What should I use the buffer for?

Extra hours, delivery, alterations and other small costs that were not in a quote. Try to keep it free until the last month.

## Formulas you can add

These are not in the file. The cells named here are empty, unless the text says that the formula replaces another one.

| Tab and cell | Formula | What it does |
| --- | --- | --- |
| Budget H1 | `=SUMIFS(Payments!E2:E101,Payments!F2:F101,">="&TODAY(),Payments!F2:F101,"<="&TODAY()+30)` | What you have to pay in the next 30 days. Balances with a due date in the past are not included. |

## Every formula in the file

The first formula of each block, with the cells it fills. When you copy it down or to the right, the row numbers and column letters without a $ move with it.

**Budget** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| C6:C14 | Budget | `=ROUND($B$1*B6,2)` |
| C15:F15 |  | `=SUM(C6:C14)` |
| C17 |  | `=ROUND(SUM(Payments!C2:C101)-D15,2)` |
| D6:D14 | Agreed prices | `=SUMIFS(Payments!$C$2:$C$101,Payments!$B$2:$B$101,$A6)` |
| E6:E14 | Left | `=C6-D6` |
| F1 |  | `=IF(N(B2)>0,ROUND(B1/B2,2),"")` |
| F2 |  | `=IF(N(B2)>0,ROUND(C6/B2,2),"")` |
| F3 |  | `=SUM(B6:B14)` |
| F6:F14 | Paid so far | `=SUMIFS(Payments!$D$2:$D$101,Payments!$B$2:$B$101,$A6)` |

**Payments** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| E2:E101 | Balance left | `=IF(C2="","",C2-D2)` |

## Related templates

- [Monthly budget](monthly-budget-google-sheets.md)
- [Home renovation budget](home-renovation-budget-google-sheets.md)
- [All 12 templates](../README.md)

Made by [PaperCells](https://papercells.pages.dev), with the help of AI tools. Free to use and change, not to resell. General information only, not financial, tax or legal advice.
