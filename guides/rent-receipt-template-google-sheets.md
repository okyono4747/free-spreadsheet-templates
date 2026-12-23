# Rent receipt template for Google Sheets and Excel, fill in and print

Keep one row for each rent payment. Choose a receipt number and the Receipt tab fills itself in, ready to print or save as a PDF. A third tab has three blank receipts on one page to fill in by hand.

**[Download the free template (.xlsx)](../templates/rent-receipt-template.xlsx)** · no macros, no sign-up · [Step-by-step guide with examples](https://papercells.pages.dev/rent-receipt-template)

## Start

1. Download the file. In Google Sheets, open a blank spreadsheet and choose File > Import > Upload. In Excel, open the file.
2. Clear the made-up examples in the sand-colored cells.
3. Type your own values in those cells only. Everything else is a formula.

## Common questions

### The receipt is empty

Choose a number in B3 of the Receipt tab. It has to be the same as a number in column A of the Receipts tab.

### A receipt number turned red

It is used twice. The Receipt tab shows only the first one, so give the second payment its own number.

### The tenant paid only part of the rent

Type the amount you received, not the amount that was due, and write the rest in the Note column, for example: 450.00 still owed for February.

### How do I make a PDF?

In Google Sheets, open the Receipt tab and choose File > Download > PDF, with Current sheet selected. In Excel, print the tab and choose PDF as the printer or format.

### What does a rent receipt have to show?

That depends on where the home is. The guide links to two official examples, New York and Washington State. Check the rules for your own place.

## Formulas you can add

These are not in the file. The cells named here are empty, unless the text says that the formula replaces another one.

| Tab and cell | Formula | What it does |
| --- | --- | --- |
| Receipts M3 | `=SUMIFS(G2:G501,B2:B501,">="&M1,B2:B501,"<="&M2)` | Rent received between two dates. Type the first day in M1 and the last day in M2. |
| Receipts M5 | `=SUMIFS(G2:G501,C2:C501,M4)` | Everything received from one tenant. Type the name in M4. |

## Every formula in the file

The first formula of each block, with the cells it fills. When you copy it down or to the right, the row numbers and column letters without a $ move with it.

**Receipt** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| B4 | Date received | `=IF($B$3="","",IF(INDEX(Receipts!$B$2:$B$501,MATCH($B$3,Receipts!$A$2:$A$501,0))="","",INDEX(Receipts!$B$2:$B$501,MATCH($B$3,Receipts!$A$2:$A$501,0))))` |
| B5 | Received from | `=IF($B$3="","",IF(INDEX(Receipts!$C$2:$C$501,MATCH($B$3,Receipts!$A$2:$A$501,0))="","",INDEX(Receipts!$C$2:$C$501,MATCH($B$3,Receipts!$A$2:$A$501,0))))` |
| B6 | Rental address | `=IF($B$3="","",IF(INDEX(Receipts!$D$2:$D$501,MATCH($B$3,Receipts!$A$2:$A$501,0))="","",INDEX(Receipts!$D$2:$D$501,MATCH($B$3,Receipts!$A$2:$A$501,0))))` |
| B7 | Rent for: first day | `=IF($B$3="","",IF(INDEX(Receipts!$E$2:$E$501,MATCH($B$3,Receipts!$A$2:$A$501,0))="","",INDEX(Receipts!$E$2:$E$501,MATCH($B$3,Receipts!$A$2:$A$501,0))))` |
| B8 | Rent for: last day | `=IF($B$3="","",IF(INDEX(Receipts!$F$2:$F$501,MATCH($B$3,Receipts!$A$2:$A$501,0))="","",INDEX(Receipts!$F$2:$F$501,MATCH($B$3,Receipts!$A$2:$A$501,0))))` |
| B9 | Amount | `=IF($B$3="","",IF(INDEX(Receipts!$G$2:$G$501,MATCH($B$3,Receipts!$A$2:$A$501,0))="","",INDEX(Receipts!$G$2:$G$501,MATCH($B$3,Receipts!$A$2:$A$501,0))))` |
| B10 | Paid by | `=IF($B$3="","",IF(INDEX(Receipts!$H$2:$H$501,MATCH($B$3,Receipts!$A$2:$A$501,0))="","",INDEX(Receipts!$H$2:$H$501,MATCH($B$3,Receipts!$A$2:$A$501,0))))` |
| B11 | Note | `=IF($B$3="","",IF(INDEX(Receipts!$I$2:$I$501,MATCH($B$3,Receipts!$A$2:$A$501,0))="","",INDEX(Receipts!$I$2:$I$501,MATCH($B$3,Receipts!$A$2:$A$501,0))))` |
| B12 | Received by | `=IF($B$3="","",IF(INDEX(Receipts!$J$2:$J$501,MATCH($B$3,Receipts!$A$2:$A$501,0))="","",INDEX(Receipts!$J$2:$J$501,MATCH($B$3,Receipts!$A$2:$A$501,0))))` |

## Related templates

- [Rent payment tracker](rent-payment-tracker-google-sheets.md)
- [Rental property income and expenses](rental-property-income-expense-google-sheets.md)
- [All 15 templates](../README.md)

Made by [PaperCells](https://papercells.pages.dev), with the help of AI tools. Free to use and change, not to resell. General information only, not financial, tax or legal advice.
