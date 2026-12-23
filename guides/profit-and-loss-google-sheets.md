# Profit and loss template for Google Sheets and Excel, for small businesses

Log each sale and each cost on one line. The sheet turns the log into a monthly profit and loss statement with margins and break-even revenue.

**[Download the free template (.xlsx)](../templates/profit-and-loss-template.xlsx)** · no macros, no sign-up · [Step-by-step guide with examples](https://papercells.pages.dev/how-to-read-a-profit-and-loss-statement)

## Start

1. Download the file. In Google Sheets, open a blank spreadsheet and choose File > Import > Upload. In Excel, open the file.
2. Clear the made-up examples in the sand-colored cells.
3. Type your own values in those cells only. Everything else is a formula.

## Common questions

### Which line do I choose?

Revenue is what customers paid. Cost of goods sold is what it took to make or buy the things you sold. Operating expenses are the costs of running the business, such as rent and software.

### How do I enter a refund?

As Revenue with a minus sign, on the day you paid it back.

### Should I log money I take out for myself?

No. It is not a business expense, and neither is the part of a loan payment that pays back the loan. Loan interest is an expense.

### The check in B11 is not 0

A row in the Log has a date outside the year of the statement, or a line that is spelled differently.

## Formulas you can add

These are not in the file. The cells named here are empty, unless the text says that the formula replaces another one.

| Tab and cell | Formula | What it does |
| --- | --- | --- |
| Profit and loss P6 | `=SUM(K6:M6)` | Net profit for a quarter. This one adds October to December. Use B to D for the first quarter. |
| Profit and loss P7 | `=SUMIFS(Log!D:D,Log!B:B,"Online ads")` | What you spent on one thing this year, when you always use the same words in the What column. |

## Every formula in the file

The first formula of each block, with the cells it fills. When you copy it down or to the right, the row numbers and column letters without a $ move with it.

**Profit and loss** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| B2:M3 |  | `=SUMIFS(Log!$D:$D,Log!$C:$C,$A2,Log!$A:$A,">="&B$1,Log!$A:$A,"<"&EDATE(B$1,1))` |
| B4:N4 | Gross profit | `=B2-B3` |
| B5:M5 | Operating expenses | `=SUMIFS(Log!$D:$D,Log!$C:$C,$A5,Log!$A:$A,">="&B$1,Log!$A:$A,"<"&EDATE(B$1,1))` |
| B6:N6 | Net profit | `=B4-B5` |
| B7:N7 | Gross margin | `=IF(B2>0,B4/B2,"")` |
| B8:N8 | Net margin | `=IF(B2>0,B6/B2,"")` |
| B9:N9 | Break-even revenue | `=IF(B2>0,IF(B4>0.004,ROUND(B5/(B4/B2),2),""),"")` |
| B11 | In the Log but not counted above (should be 0) | `=ROUND(SUM(Log!D:D)-N2-N3-N5,2)` |
| C1:M1 |  | `=EDATE(B1,1)` |
| N2:N3 | Year | `=SUM(B2:M2)` |
| N5 |  | `=SUM(B5:M5)` |

## Related templates

- [Invoice tracker](invoice-tracker-google-sheets.md)
- [Bakery pricing calculator](home-bakery-pricing-calculator-google-sheets.md)
- [All 15 templates](../README.md)

Made by [PaperCells](https://papercells.pages.dev), with the help of AI tools. Free to use and change, not to resell. General information only, not financial, tax or legal advice.
