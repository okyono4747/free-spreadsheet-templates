# Invoice tracker template for Google Sheets and Excel, with part payments

One tab for invoices, one for payments. The sheet adds up part payments and shows what is paid, what is overdue and for how many days, and what each customer owes.

**[Download the free template (.xlsx)](../templates/invoice-tracker-template.xlsx)** · no macros, no sign-up · [Step-by-step guide with examples](https://papercells.pages.dev/invoice-tracker-google-sheets)

![Invoice list with status and days overdue, with made-up invoices](../images/invoices.png)

## Start

1. Download the file. In Google Sheets, open a blank spreadsheet and choose File > Import > Upload. In Excel, open the file.
2. Clear the made-up examples in the sand-colored cells.
3. Type your own values in those cells only. Everything else is a formula.

## Common questions

### A customer paid only part of an invoice

Add a row on the Payments tab with the date, the invoice number and the amount. The status changes to Part paid, or stays Overdue when the due date has passed.

### A payment bounced, or I gave a refund

Add a row with a negative amount. Do not delete the first row, so you can still see what happened.

### What does Not counted yet mean?

The payment has a date in the future. It is added on that day.

### A row says Fix

The text after Fix tells you what is missing or wrong. Summary B2 counts these rows. Trust the totals when it is 0.

## Formulas you can add

These are not in the file. The cells named here are empty, unless the text says that the formula replaces another one.

| Tab and cell | Formula | What it does |
| --- | --- | --- |
| Summary H1 | `=SUMIFS(Invoices!G:G,Invoices!D:D,">="&B1,Invoices!D:D,"<="&B1+30,Invoices!G:G,">0")` | Money that is due in the next 30 days. Overdue invoices are not included. |

## Every formula in the file

The first formula of each block, with the cells it fills. When you copy it down or to the right, the row numbers and column letters without a $ move with it.

**Invoices** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| F2:F201 | Received | `=IF(OR($B2="",NOT(ISNUMBER($E2))),"",SUMIFS(Payments!$C:$C,Payments!$B:$B,$B2,Payments!$A:$A,"<"&Summary!$B$1+1))` |
| G2:G201 | Still owed | `=IF(ISNUMBER($E2),ROUND($E2-N($F2),2),"")` |
| H2:H201 | Status | `=IF(COUNTA($A2:$E2)=0,"",IF($B2="","Fix: add number",IF(COUNTIF($B:$B,$B2)>1,"Fix: number used twice",IF(NOT(ISNUMBER($E2)),"Fix: amount",IF($G2<0,"Overpaid",IF($G2=0,"Paid",IF(NOT(ISNUMBER($D2)),"Fix: add due date",IF($I2>0,"Overdue",IF($F2>0,"Part paid","Due")))))))))` |
| I2:I201 | Days overdue | `=IF(OR(NOT(ISNUMBER($D2)),N($G2)<=0),"",MAX(0,Summary!$B$1-INT($D2)))` |

**Payments** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| D2:D501 | Check | `=IF(COUNTA($A2:$C2)=0,"",IF(NOT(ISNUMBER($A2)),"Fix: date",IF(NOT(ISNUMBER($C2)),"Fix: amount",IF(OR($B2="",COUNTIF(Invoices!$B:$B,$B2)=0),"Fix: no such invoice",IF(COUNTIF(Invoices!$B:$B,$B2)>1,"Fix: number used twice",IF($A2>=Summary!$B$1+1,"Not counted yet",""))))))` |

**Summary** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| B1 | As of (today) | `=TODAY()` |
| B2 | Rows to fix, should be 0 | `=COUNTIF(Invoices!H:H,"Fix*")+COUNTIF(Payments!D:D,"Fix*")` |
| B5 | Not due yet | `=SUMIFS(Invoices!G:G,Invoices!I:I,"<1")` |
| B6 | 1–30 days late | `=SUMIFS(Invoices!G:G,Invoices!I:I,">=1",Invoices!I:I,"<=30")` |
| B7 | 31–60 days late | `=SUMIFS(Invoices!G:G,Invoices!I:I,">=31",Invoices!I:I,"<=60")` |
| B8 | 61–90 days late | `=SUMIFS(Invoices!G:G,Invoices!I:I,">=61",Invoices!I:I,"<=90")` |
| B9 | Over 90 days late | `=SUMIFS(Invoices!G:G,Invoices!I:I,">90")` |
| B10 | No due date | `=ROUND(B11-SUM(B5:B9),2)` |
| B11 | Total still owed | `=SUMIFS(Invoices!G:G,Invoices!G:G,">0")` |
| E2 | Owed by names missing below, should be 0 | `=ROUND(B11-SUM(E5:E44),2)` |
| E5:E44 | Still owed | `=IF($D5="","",SUMIFS(Invoices!$G:$G,Invoices!$A:$A,$D5,Invoices!$G:$G,">0"))` |
| F5:F44 | Overdue | `=IF($D5="","",SUMIFS(Invoices!$G:$G,Invoices!$A:$A,$D5,Invoices!$I:$I,">0"))` |

## Related templates

- [Profit and loss](profit-and-loss-google-sheets.md)
- [Bakery pricing calculator](home-bakery-pricing-calculator-google-sheets.md)
- [All 12 templates](../README.md)

Made by [PaperCells](https://papercells.pages.dev), with the help of AI tools. Free to use and change, not to resell. General information only, not financial, tax or legal advice.
