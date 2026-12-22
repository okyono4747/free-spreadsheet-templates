# Biweekly paycheck budget template for Google Sheets and Excel

For people who are paid every two weeks. Type one payday, your pay and your bills. The sheet lists the paydays of the year, puts each bill on a paycheck and marks the months with three paychecks.

**[Download the free template (.xlsx)](../templates/biweekly-paycheck-template.xlsx)** · no macros, no sign-up · [Step-by-step guide with examples](https://papercells.pages.dev/3-paycheck-months-2027)

![Paydays, bills and what is left of each paycheck, with made-up numbers](../images/paychecks.png)

## Start

1. Download the file. In Google Sheets, open a blank spreadsheet and choose File > Import > Upload. In Excel, open the file.
2. Clear the made-up examples in the sand-colored cells.
3. Type your own values in those cells only. Everything else is a formula.

## Common questions

### Which paycheck pays which bill?

The last paycheck on or before the due day. To pay earlier, type a number of days in Paychecks B4.

### My payday moved because of a holiday

Type the date you are really paid in the Moved to column, next to the regular date. Your payroll calendar has the final dates.

### One paycheck is a different amount

Type over the amount in the Pay column for that row only.

### A bill comes once a year

Type its month, 1 to 12, in the Only in month column. The other months show a dash.

### I am paid twice a month or weekly

This template does not fit. It counts in steps of 14 days.

## Formulas you can add

These are not in the file. The cells named here are empty, unless the text says that the formula replaces another one.

| Tab and cell | Formula | What it does |
| --- | --- | --- |
| Paychecks N8 | `=COUNTIF(G8:G34,"<0")` | How many paychecks do not cover their bills. If it is not 0, look for the negative numbers in column G. |

## Every formula in the file

The first formula of each block, with the cells it fills. When you copy it down or to the right, the row numbers and column letters without a $ move with it.

**Paychecks** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| A8 | Regular payday | `=G1` |
| A9:A34 | Regular payday | `=IF(A8="","",IF(YEAR(A8+14)=$B$2,A8+14,""))` |
| C8:C34 | Payday | `=IF(A8="","",IF(B8="",A8,B8))` |
| D8:D34 | In its month | `=IF(C8="","",COUNTIFS(C$8:C8,">"&EOMONTH(C8,-1))&" of "&COUNTIFS(C$8:C$34,">"&EOMONTH(C8,-1),C$8:C$34,"<="&EOMONTH(C8,0)))` |
| E8:E34 | Pay | `=IF(C8="","",$B$3)` |
| F8:F34 | Bills | `=IF(C8="","",SUMPRODUCT((Bills!$E$5:$Q$44=C8)*Bills!$B$5:$B$44))` |
| G1 |  | `=IF(OR(B1="",B2=""),"",DATE(B2,1,1)+MOD(B1-DATE(B2,1,1),14))` |
| G2 |  | `=SUM(J8:J19)` |
| G3 |  | `=IF(G1="","",MAX(A8:A34)+14)` |
| G4 |  | `=SUMPRODUCT((Bills!$E$5:$Q$44="Last year")*Bills!$B$5:$B$44)` |
| G5 |  | `=SUMPRODUCT((Bills!$E$5:$Q$44<>"")*(Bills!$E$5:$Q$44<>"-")*(Bills!$E$5:$Q$44<>"Next year")*Bills!$B$5:$B$44)-G4-SUM(F8:F34)` |
| G8:G34 | Left | `=IF(C8="","",E8-F8)` |
| I8 | Month | `=IF(B2="","",DATE(B2,1,1))` |
| I9:I19 | Month | `=IF(I8="","",EDATE(I8,1))` |
| J8:J19 | Paychecks | `=IF($G$1="","",COUNTIFS(C$8:C$34,">="&I8,C$8:C$34,"<="&EOMONTH(I8,0)))` |
| K8:K19 | Mark | `=IF(J8=3,"3 paychecks","")` |
| L8:L19 | Left | `=IF(J8="","",SUMIFS(G$8:G$34,C$8:C$34,">="&I8,C$8:C$34,"<="&EOMONTH(I8,0)))` |

**Bills** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| C1 |  | `=SUMPRODUCT((B5:B44<>"")*(C5:C44=""))+SUMPRODUCT((B5:B44="")*(C5:C44<>""))` |
| E4 | Only in month (1-12) | `=Paychecks!I8` |
| E5:Q44 | Last year / Next year = a paycheck outside this year pays it.   - = no bill that month. | `=IF(OR($B5="",$C5="",Paychecks!$G$1=""),"",IF(AND($D5<>"",$D5<>MONTH(E$4)),"-",IF(MIN(E$4+$C5-1,EOMONTH(E$4,0))-Paychecks!$B$4<Paychecks!$C$8,"Last year",IF(MIN(E$4+$C5-1,EOMONTH(E$4,0))-Paychecks!$B$4>=Paychecks!$G$3,"Next year",LOOKUP(MIN(E$4+$C5-1,EOMONTH(E$4,0))-Paychecks!$B$4,Paychecks!$C$8:$C$34)))))` |
| F4:Q4 |  | `=IF(E4="","",EDATE(E4,1))` |

## Related templates

- [Monthly budget](monthly-budget-google-sheets.md)
- [Debt payoff: snowball and avalanche](debt-snowball-avalanche-spreadsheet.md)
- [All 12 templates](../README.md)

Made by [PaperCells](https://papercells.pages.dev), with the help of AI tools. Free to use and change, not to resell. General information only, not financial, tax or legal advice.
