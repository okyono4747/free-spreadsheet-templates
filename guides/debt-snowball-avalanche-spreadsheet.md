# Debt snowball and avalanche spreadsheet for Google Sheets and Excel

Type up to four debts and the extra amount you can pay each month. The sheet works out both payoff orders month by month and shows the months, the interest and the first debt that is gone.

**[Download the free template (.xlsx)](../templates/debt-payoff-template.xlsx)** · no macros, no sign-up · [Step-by-step guide with examples](https://papercells.pages.dev/debt-snowball-vs-avalanche)

## Start

1. Download the file. In Google Sheets, open a blank spreadsheet and choose File > Import > Upload. In Excel, open the file.
2. Clear the made-up examples in the sand-colored cells.
3. Type your own values in those cells only. Everything else is a formula.

## Common questions

### What is the difference between the two orders?

Snowball sends all extra money to the smallest balance first. Avalanche sends it to the highest rate first. When a debt is gone, its payment goes to the next one.

### It says not paid off within 40 years

The payments are too small for the interest. Try a larger amount in B1 to see where the plan starts to work.

### How do I type the rate?

As a yearly rate, for example 22%. The sheet divides it by 12 for each month.

### Why is my lender's number a little different?

The sheet assumes a fixed rate, a fixed minimum payment, no fees and no new spending. Lenders may also count days instead of months.

## Formulas you can add

These are not in the file. The cells named here are empty, unless the text says that the formula replaces another one.

| Tab and cell | Formula | What it does |
| --- | --- | --- |
| Debts H11 | `=IF(COUNT(D11,D12)=2,D11-D12,"")` | Months between the two orders. A positive number means avalanche finishes sooner. |

## Every formula in the file

The first formula of each block, with the cells it fills. When you copy it down or to the right, the row numbers and column letters without a $ move with it.

**Debts** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| A14 |  | `=IF(COUNT(E5:E8)=0,"Type in at least one debt.",IF(COUNT(D11:D12)<2,"Not paid off within 40 years at this payment. Try a larger extra payment.",IF(ABS(E11-E12)<0.005,"Both orders cost the same here.",IF(E11>E12,"Avalanche saves ","Snowball saves ")&TEXT(ABS(E11-E12),"#,##0.00")&" in interest.")))` |
| B2 | Total you pay each month | `=SUMIFS(D5:D8,B5:B8,">0")+N(B1)` |
| B11 | Snowball | `=IF(COUNT(Snowball!B5:E5)=0,"",INDEX(Snowball!B3:E3,MATCH(MIN(Snowball!B5:E5),Snowball!B5:E5,0)))` |
| B12 | Avalanche | `=IF(COUNT(Avalanche!B5:E5)=0,"",INDEX(Avalanche!B3:E3,MATCH(MIN(Avalanche!B5:E5),Avalanche!B5:E5,0)))` |
| C11 | In month | `=IF(COUNT(Snowball!B5:E5)=0,"",MIN(Snowball!B5:E5))` |
| C12 |  | `=IF(COUNT(Avalanche!B5:E5)=0,"",MIN(Avalanche!B5:E5))` |
| D11 | All debt gone in month | `=IF(AND(COUNT(Snowball!B4:E4)>0,Snowball!F486<0.005),MAX(Snowball!B5:E5),"")` |
| D12 |  | `=IF(AND(COUNT(Avalanche!B4:E4)>0,Avalanche!F486<0.005),MAX(Avalanche!B5:E5),"")` |
| E5:E8 | Snowball order | `=IF(N(B5)>0,SUMPRODUCT(($B$5:$B$8>0)*(($B$5:$B$8<B5)+($B$5:$B$8=B5)*(($C$5:$C$8>C5)+($C$5:$C$8=C5)*(ROW($B$5:$B$8)<=ROW(B5))))),"")` |
| E11 | Interest paid | `=IF(AND(COUNT(Snowball!B4:E4)>0,Snowball!F486<0.005),SUM(Snowball!G7:G486),"")` |
| E12 |  | `=IF(AND(COUNT(Avalanche!B4:E4)>0,Avalanche!F486<0.005),SUM(Avalanche!G7:G486),"")` |
| F5:F8 | Avalanche order | `=IF(N(B5)>0,SUMPRODUCT(($B$5:$B$8>0)*(($C$5:$C$8>C5)+($C$5:$C$8=C5)*(($B$5:$B$8<B5)+($B$5:$B$8=B5)*(ROW($B$5:$B$8)<=ROW(B5))))),"")` |

**Snowball** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| B3 | Debt | `=IFERROR(IF(INDEX(Debts!$A$5:$A$8,MATCH(1,Debts!$E$5:$E$8,0))="","Debt "&MATCH(1,Debts!$E$5:$E$8,0),INDEX(Debts!$A$5:$A$8,MATCH(1,Debts!$E$5:$E$8,0))),"")` |
| B4 | Start | `=IFERROR(INDEX(Debts!$B$5:$B$8,MATCH(1,Debts!$E$5:$E$8,0)),"")` |
| B5:E5 | Gone in month | `=IF(B4="","",IF(B486>0,"",COUNTIF(B7:B486,">0")+1))` |
| B7:B486 | First | `=ROUND(MAX(0,M7-MAX(0,$Q7)),2)` |
| C3 |  | `=IFERROR(IF(INDEX(Debts!$A$5:$A$8,MATCH(2,Debts!$E$5:$E$8,0))="","Debt "&MATCH(2,Debts!$E$5:$E$8,0),INDEX(Debts!$A$5:$A$8,MATCH(2,Debts!$E$5:$E$8,0))),"")` |
| C4 |  | `=IFERROR(INDEX(Debts!$B$5:$B$8,MATCH(2,Debts!$E$5:$E$8,0)),"")` |
| C7:E486 | Second | `=ROUND(MAX(0,N7-MAX(0,$Q7-SUM($M7:M7))),2)` |
| D3 |  | `=IFERROR(IF(INDEX(Debts!$A$5:$A$8,MATCH(3,Debts!$E$5:$E$8,0))="","Debt "&MATCH(3,Debts!$E$5:$E$8,0),INDEX(Debts!$A$5:$A$8,MATCH(3,Debts!$E$5:$E$8,0))),"")` |
| D4 |  | `=IFERROR(INDEX(Debts!$B$5:$B$8,MATCH(3,Debts!$E$5:$E$8,0)),"")` |
| E3 |  | `=IFERROR(IF(INDEX(Debts!$A$5:$A$8,MATCH(4,Debts!$E$5:$E$8,0))="","Debt "&MATCH(4,Debts!$E$5:$E$8,0),INDEX(Debts!$A$5:$A$8,MATCH(4,Debts!$E$5:$E$8,0))),"")` |
| E4 |  | `=IFERROR(INDEX(Debts!$B$5:$B$8,MATCH(4,Debts!$E$5:$E$8,0)),"")` |
| F7:F486 | Total left | `=ROUND(SUM(B7:E7),2)` |
| G7:G486 | Interest | `=SUM(I7:L7)` |
| I4 |  | `=IFERROR(N(INDEX(Debts!$C$5:$C$8,MATCH(1,Debts!$E$5:$E$8,0))),0)` |
| I7:L7 | Interest 1 | `=ROUND(N(B4)*I$4/12,2)` |
| I8:L486 | Interest 1 | `=ROUND(N(B7)*I$4/12,2)` |
| J4 |  | `=IFERROR(N(INDEX(Debts!$C$5:$C$8,MATCH(2,Debts!$E$5:$E$8,0))),0)` |
| K4 |  | `=IFERROR(N(INDEX(Debts!$C$5:$C$8,MATCH(3,Debts!$E$5:$E$8,0))),0)` |
| L4 |  | `=IFERROR(N(INDEX(Debts!$C$5:$C$8,MATCH(4,Debts!$E$5:$E$8,0))),0)` |
| M4 |  | `=IFERROR(N(INDEX(Debts!$D$5:$D$8,MATCH(1,Debts!$E$5:$E$8,0))),0)` |
| M7:P7 | After min. 1 | `=ROUND(MAX(0,N(B4)+I7-M$4),2)` |
| M8:P486 | After min. 1 | `=ROUND(MAX(0,N(B7)+I8-M$4),2)` |
| N4 |  | `=IFERROR(N(INDEX(Debts!$D$5:$D$8,MATCH(2,Debts!$E$5:$E$8,0))),0)` |
| O4 |  | `=IFERROR(N(INDEX(Debts!$D$5:$D$8,MATCH(3,Debts!$E$5:$E$8,0))),0)` |
| P4 |  | `=IFERROR(N(INDEX(Debts!$D$5:$D$8,MATCH(4,Debts!$E$5:$E$8,0))),0)` |
| Q7 | Extra pot | `=ROUND(Debts!$B$2-(SUM(B4:E4)+SUM(I7:L7)-SUM(M7:P7)),2)` |
| Q8:Q486 | Extra pot | `=ROUND(Debts!$B$2-(SUM(B7:E7)+SUM(I8:L8)-SUM(M8:P8)),2)` |

**Avalanche** tab: the same formulas as the Snowball tab, but they read the order from Debts column F instead of column E.

## Related templates

- [Monthly budget](monthly-budget-google-sheets.md)
- [Biweekly paycheck budget](biweekly-paycheck-budget-google-sheets.md)
- [All 12 templates](../README.md)

Made by [PaperCells](https://papercells.pages.dev), with the help of AI tools. Free to use and change, not to resell. General information only, not financial, tax or legal advice.
