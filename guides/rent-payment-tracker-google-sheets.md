# Rent payment tracker template for Google Sheets and Excel

For landlords with up to 20 tenants. Log each payment once. Every tenant gets a row with Paid, Part, Late or Due for each month, and the amount still owed.

**[Download the free template (.xlsx)](../templates/rent-payment-tracker-template.xlsx)** · no macros, no sign-up · [Step-by-step guide with examples](https://papercells.pages.dev/rent-payment-tracker-google-sheets)

![Rent status by tenant and month, with made-up tenants](../images/rent-payment-tracker.png)

## Start

1. Download the file. In Google Sheets, open a blank spreadsheet and choose File > Import > Upload. In Excel, open the file.
2. Clear the made-up examples in the sand-colored cells.
3. Type your own values in those cells only. Everything else is a formula.

## Common questions

### A tenant paid only part of the rent

Log what came in. The money covers the oldest unpaid month first, and the month that is partly covered shows Part.

### A tenant moved in in the middle of a month

Type the first full month in First month and the amount for the part month in Owed before.

### A tenant moved out

Type the last month in Last month. Later months show a dash and no more rent is added.

### Unmatched payments is not 0

A name on the Payments tab is spelled differently from the Rent tab, or the same tenant has two rows.

### Should I log the security deposit?

No. Every amount on the Payments tab counts as rent. Keep deposits and late fees somewhere else.

## Formulas you can add

These are not in the file. The cells named here are empty, unless the text says that the formula replaces another one.

| Tab and cell | Formula | What it does |
| --- | --- | --- |
| Rent K2 | `=SUMIF(I5:I24,">0")` | Everything that is still owed, without the tenants who paid ahead. |

## Every formula in the file

The first formula of each block, with the cells it fills. When you copy it down or to the right, the row numbers and column letters without a $ move with it.

**Rent** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| B2 | Due days up to | `=TODAY()-B1-1` |
| B3 | Unmatched payments | `=SUM(Payments!C:C)-SUM(H5:H44)` |
| F7 |  | `=ROUND(B7*14/31,2)` |
| G5:G24 | Rent due so far | `=IF(OR($A5="",$D5=""),"",$F5+$B5*MAX(0,MIN(IF($E5="",9999,12*(YEAR($E5)-YEAR($D5))+MONTH($E5)-MONTH($D5)+1),12*(YEAR($B$2)-YEAR($D5))+MONTH($B$2)-MONTH($D5)+IF(DAY($B$2)>=MIN(MAX(1,$C5),DAY(EOMONTH($B$2,0))),1,0))))` |
| H5:H24 | Received | `=IF($A5="","",SUMIFS(Payments!$C:$C,Payments!$B:$B,$A5))` |
| I5:I24 | Still owed | `=IF(G5="","",ROUND(G5-H5,2))` |
| J5:U24 | Type January 1 of your year in J4 | `=IF(W5="","",IF(W5="-","-",IF(W5<=0,"Paid",IF(W5<$B5,"Part",IF(MIN(J$4+MAX(1,$C5)-1,EOMONTH(J$4,0))<=$B$2,"Late",IF(MIN(J$4+MAX(1,$C5)-1,EOMONTH(J$4,0))<=TODAY(),"Due",""))))))` |
| K4:U4 |  | `=EDATE(J4,1)` |
| W4:AH4 | Unpaid rent up to each month (nothing to type here) | `=J4` |
| W5:AH24 | Unpaid rent up to each month (nothing to type here) | `=IF(OR($A5="",$D5=""),"",IF(OR(EOMONTH(J$4,0)<$D5,AND($E5<>"",J$4>$E5)),"-",ROUND($F5+$B5*(12*(YEAR(J$4)-YEAR($D5))+MONTH(J$4)-MONTH($D5)+1)-$H5,2)))` |

## Related templates

- [Rental property income and expenses](rental-property-income-expense-google-sheets.md)
- [Invoice tracker](invoice-tracker-google-sheets.md)
- [All 12 templates](../README.md)

Made by [PaperCells](https://papercells.pages.dev), with the help of AI tools. Free to use and change, not to resell. General information only, not financial, tax or legal advice.
