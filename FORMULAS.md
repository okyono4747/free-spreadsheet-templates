# Formulas

The first formula of each block, with the cells it fills. Copied down or to the right, the row numbers and column letters without a $ move with it.

## Habit tracker

Mark each day with an x. Your current streak, best streak and days done each week are counted for you. [Guide](https://papercells.pages.dev/habit-tracker-google-sheets)

**Habit** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| A3:A366 | Date | `=A2+1` |
| C2 | Streak | `=IF(B2="x",1,0)` |
| C3:C366 | Streak | `=IF(B3="x",C2+1,0)` |
| E1 | Current streak | `=IFERROR(N(INDEX(C:C,MATCH(TODAY(),A:A,0)-IF(INDEX(B:B,MATCH(TODAY(),A:A,0))="x",0,1))),0)` |
| E2 | Best streak | `=MAX(C:C)` |
| E3 | Days done this week | `=COUNTIFS(A:A,">="&TODAY()-WEEKDAY(TODAY(),2)+1,A:A,"<="&TODAY(),B:B,"x")` |
| G3:G54 | Week from | `=G2+7` |
| H2:H54 | Days done | `=COUNTIFS(A:A,">="&G2,A:A,"<"&G2+7,B:B,"x")` |
| I2 | Week streak | `=IF(H2>=4,1,0)` |
| I3:I54 | Week streak | `=IF(H3>=4,I2+1,0)` |

## Meal plan and grocery list

Choose meals for the week and get one grocery list with the amounts added up. [Guide](https://papercells.pages.dev/automatic-grocery-list-google-sheets)

**Plan** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| B11 |  | `=SUMPRODUCT(($B$2:$D$8<>"")*(COUNTIF($F$2:$F$41,$B$2:$D$8)=0))` |
| G2:G41 | Times planned | `=IF(F2="","",COUNTIF($B$2:$D$8,F2))` |
| H2:H41 | Item rows | `=IF(F2="","",COUNTIF(Meals!$A$2:$A$301,F2))` |

**Meals** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| D2:D301 | Unit | `=IF(AND(A2="",B2="",C2=""),"",IF(OR(A2="",B2="",COUNT(C2)=0),"Fix: type meal, item and amount",IFERROR(INDEX(List!$B$2:$B$121,MATCH(B2,List!$A$2:$A$121,0))&"","Fix: add this item to List")))` |
| E2:E301 | Times planned | `=IF(A2="","",COUNTIF(Plan!$B$2:$D$8,A2))` |
| F2:F301 | Needed | `=IF(COUNT(C2,E2)=2,C2*E2,"")` |

**List** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| D2:D121 | Needed | `=IF(A2="","",SUMIFS(Meals!$F$2:$F$301,Meals!$B$2:$B$301,A2))` |
| F2:F121 | To buy | `=IF(A2="","",IF(COUNTIF($A$2:$A$121,A2)>1,"Fix: listed twice",ROUND(MAX(0,D2-N(E2)),2)))` |
| I1 | Rows to fix (should be 0) | `=COUNTIF(Meals!$D$2:$D$301,"Fix*")+COUNTIF($F$2:$F$121,"Fix*")` |

## Monthly budget

Log your spending and see what is left in each category, with a view of the year. [Guide](https://papercells.pages.dev/monthly-budget-google-sheets)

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

## Biweekly paycheck budget

See which paycheck covers which bill, and which months have three paychecks. [Guide](https://papercells.pages.dev/3-paycheck-months-2027)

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

## Debt payoff: snowball and avalanche

Compare two ways to pay off up to four debts, month by month. [Guide](https://papercells.pages.dev/debt-snowball-vs-avalanche)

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

**Avalanche** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| B3 | Debt | `=IFERROR(IF(INDEX(Debts!$A$5:$A$8,MATCH(1,Debts!$F$5:$F$8,0))="","Debt "&MATCH(1,Debts!$F$5:$F$8,0),INDEX(Debts!$A$5:$A$8,MATCH(1,Debts!$F$5:$F$8,0))),"")` |
| B4 | Start | `=IFERROR(INDEX(Debts!$B$5:$B$8,MATCH(1,Debts!$F$5:$F$8,0)),"")` |
| B5:E5 | Gone in month | `=IF(B4="","",IF(B486>0,"",COUNTIF(B7:B486,">0")+1))` |
| B7:B486 | First | `=ROUND(MAX(0,M7-MAX(0,$Q7)),2)` |
| C3 |  | `=IFERROR(IF(INDEX(Debts!$A$5:$A$8,MATCH(2,Debts!$F$5:$F$8,0))="","Debt "&MATCH(2,Debts!$F$5:$F$8,0),INDEX(Debts!$A$5:$A$8,MATCH(2,Debts!$F$5:$F$8,0))),"")` |
| C4 |  | `=IFERROR(INDEX(Debts!$B$5:$B$8,MATCH(2,Debts!$F$5:$F$8,0)),"")` |
| C7:E486 | Second | `=ROUND(MAX(0,N7-MAX(0,$Q7-SUM($M7:M7))),2)` |
| D3 |  | `=IFERROR(IF(INDEX(Debts!$A$5:$A$8,MATCH(3,Debts!$F$5:$F$8,0))="","Debt "&MATCH(3,Debts!$F$5:$F$8,0),INDEX(Debts!$A$5:$A$8,MATCH(3,Debts!$F$5:$F$8,0))),"")` |
| D4 |  | `=IFERROR(INDEX(Debts!$B$5:$B$8,MATCH(3,Debts!$F$5:$F$8,0)),"")` |
| E3 |  | `=IFERROR(IF(INDEX(Debts!$A$5:$A$8,MATCH(4,Debts!$F$5:$F$8,0))="","Debt "&MATCH(4,Debts!$F$5:$F$8,0),INDEX(Debts!$A$5:$A$8,MATCH(4,Debts!$F$5:$F$8,0))),"")` |
| E4 |  | `=IFERROR(INDEX(Debts!$B$5:$B$8,MATCH(4,Debts!$F$5:$F$8,0)),"")` |
| F7:F486 | Total left | `=ROUND(SUM(B7:E7),2)` |
| G7:G486 | Interest | `=SUM(I7:L7)` |
| I4 |  | `=IFERROR(N(INDEX(Debts!$C$5:$C$8,MATCH(1,Debts!$F$5:$F$8,0))),0)` |
| I7:L7 | Interest 1 | `=ROUND(N(B4)*I$4/12,2)` |
| I8:L486 | Interest 1 | `=ROUND(N(B7)*I$4/12,2)` |
| J4 |  | `=IFERROR(N(INDEX(Debts!$C$5:$C$8,MATCH(2,Debts!$F$5:$F$8,0))),0)` |
| K4 |  | `=IFERROR(N(INDEX(Debts!$C$5:$C$8,MATCH(3,Debts!$F$5:$F$8,0))),0)` |
| L4 |  | `=IFERROR(N(INDEX(Debts!$C$5:$C$8,MATCH(4,Debts!$F$5:$F$8,0))),0)` |
| M4 |  | `=IFERROR(N(INDEX(Debts!$D$5:$D$8,MATCH(1,Debts!$F$5:$F$8,0))),0)` |
| M7:P7 | After min. 1 | `=ROUND(MAX(0,N(B4)+I7-M$4),2)` |
| M8:P486 | After min. 1 | `=ROUND(MAX(0,N(B7)+I8-M$4),2)` |
| N4 |  | `=IFERROR(N(INDEX(Debts!$D$5:$D$8,MATCH(2,Debts!$F$5:$F$8,0))),0)` |
| O4 |  | `=IFERROR(N(INDEX(Debts!$D$5:$D$8,MATCH(3,Debts!$F$5:$F$8,0))),0)` |
| P4 |  | `=IFERROR(N(INDEX(Debts!$D$5:$D$8,MATCH(4,Debts!$F$5:$F$8,0))),0)` |
| Q7 | Extra pot | `=ROUND(Debts!$B$2-(SUM(B4:E4)+SUM(I7:L7)-SUM(M7:P7)),2)` |
| Q8:Q486 | Extra pot | `=ROUND(Debts!$B$2-(SUM(B7:E7)+SUM(I8:L8)-SUM(M8:P8)),2)` |

## Wedding budget

Split a total over nine categories and track what each supplier is still owed. [Guide](https://papercells.pages.dev/wedding-budget-split)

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

## Home renovation budget

Jobs, quotes, extras and contractor payments, with what is overdue or due soon. [Guide](https://papercells.pages.dev/home-renovation-budget-google-sheets)

**Jobs** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| B3 | Today | `=TODAY()` |
| E1 | Kept in reserve | `=ROUND(N(B1)*N(B2)/IF(N(B2)<1,1,100),2)` |
| E2 | Expected cost of all jobs | `=SUM(E7:E46)` |
| E3 | Left after the reserve | `=B1-E1-E2` |
| E7:E46 | Expected cost | `=IF(A7="","",IF(COUNT(C7)=1,C7,N(B7))+N(D7))` |
| F7:F46 | Over plan | `=IF(A7="","",E7-N(B7))` |
| G7:G46 | Paid | `=IF(A7="","",SUMIFS(Payments!$C$2:$C$201,Payments!$A$2:$A$201,A7,Payments!$F$2:$F$201,"Paid"))` |
| H1 | Overdue | `=SUMIFS(Payments!$C$2:$C$201,Payments!$F$2:$F$201,"Overdue")` |
| H2 | Due in the next 14 days | `=SUMIFS(Payments!$C$2:$C$201,Payments!$F$2:$F$201,"Due soon")` |
| H3 | Payment rows to fix | `=COUNTIF(Payments!$F$2:$F$201,"Fix*")` |
| H7:H46 | Left to pay | `=IF(A7="","",E7-G7)` |
| I7:I46 | No payment planned | `=IF(A7="","",E7-SUMIFS(Payments!$C$2:$C$201,Payments!$A$2:$A$201,A7))` |

**Payments** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| F2:F201 | Status | `=IF(AND(A2="",C2=""),"",IF(OR(A2="",COUNT(C2)=0),"Fix: type job and amount",IF(COUNTIF(Jobs!$A$7:$A$46,A2)<>1,"Fix: job name",IF(COUNT(E2)=1,"Paid",IF(COUNT(D2)=0,"No date",IF(D2<Jobs!$B$3,"Overdue",IF(D2<=Jobs!$B$3+14,"Due soon","Upcoming")))))))` |

## Invoice tracker

See which invoices are paid, part paid or overdue, and what each customer owes. [Guide](https://papercells.pages.dev/invoice-tracker-google-sheets)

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

## Profit and loss

Turn a simple log into a monthly profit and loss statement. [Guide](https://papercells.pages.dev/how-to-read-a-profit-and-loss-statement)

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

## Bakery pricing calculator

Cost and price of one item from ingredients, time, packaging and overhead. [Guide](https://papercells.pages.dev/how-to-price-baked-goods)

**Product** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| E1 | Check | `=IF(COUNTIF(F12:F41,"Fix*")>0,"Fix the ingredient list",IF(COUNT(B2:B7)<6,"Fill in B2 to B7",IF(OR(B2<=0,MIN(B3:B7)<0,B7>=100),"Fix: check B2 to B7",IF(OR(AND(B6>0,B6<1),AND(B7>0,B7<1)),"Type 40 for 40%, without the % sign",IF(COUNT(E12:E41)=0,"Add an ingredient","OK")))))` |
| E2 | Ingredients | `=IF(E1="OK",SUM(E12:E41)/B2,"")` |
| E3 | Labor | `=IF(E1="OK",B3/60*B4/B2,"")` |
| E4 | Packaging | `=IF(E1="OK",B5,"")` |
| E5 | Overhead | `=IF(E1="OK",SUM(E2:E4)*B6/100,"")` |
| E6 | Cost of one item | `=IF(E1="OK",SUM(E2:E5),"")` |
| E7 | Suggested price | `=IF(E1="OK",ROUNDUP(ROUND(E6/(1-B7/100),6),2),"")` |
| E8 | Profit at your price now | `=IF(AND(E1="OK",N(B8)>0),B8-E6,"")` |
| E9 | Margin at your price now | `=IF(E8="","",E8/B8)` |
| E12:E41 | Cost in the batch | `=IF(COUNT(B12:D12)=3,IF(C12>0,B12/C12*D12,""),"")` |
| F12:F41 | Check | `=IF(AND(A12="",COUNTA(B12:D12)=0),"",IF(E12="","Fix: type price, pack size and amount",""))` |

## Rent payment tracker

Who has paid, who is late and what each tenant still owes, month by month. [Guide](https://papercells.pages.dev/rent-payment-tracker-google-sheets)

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

## Rental property income and expenses

Income, expenses and cash flow for each property and each month. [Guide](https://papercells.pages.dev/rental-property-income-expense-spreadsheet)

**Properties** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| B2:B4 | Income | `=SUMIFS(Log!$E:$E,Log!$B:$B,$A2,Log!$C:$C,"Income")` |
| C2:C4 | Running costs | `=SUMIFS(Log!$E:$E,Log!$B:$B,$A2,Log!$C:$C,"Expense")` |
| D2:D4 | Net income | `=B2-C2` |
| E2:E4 | Loans and projects | `=SUMIFS(Log!$E:$E,Log!$B:$B,$A2,Log!$C:$C,"Loan")` |
| F2:F4 | Cash flow | `=D2-E2` |
| H2 | Missing from the table (should be 0) | `=SUMIFS(Log!E:E,Log!C:C,"<>Deposit")-SUM(B2:C20)-SUM(E2:E20)` |

**Months** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| A2:A4 | Net income | `=Properties!A2` |
| B2:M4 |  | `=SUMIFS(Log!$E:$E,Log!$B:$B,$A2,Log!$C:$C,"Income",Log!$A:$A,">="&B$1,Log!$A:$A,"<"&EDATE(B$1,1))-SUMIFS(Log!$E:$E,Log!$B:$B,$A2,Log!$C:$C,"Expense",Log!$A:$A,">="&B$1,Log!$A:$A,"<"&EDATE(B$1,1))` |
| C1:M1 |  | `=EDATE(B1,1)` |

**Tenants** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| D2:D4 | Rent due so far | `=B2*MAX(0,(YEAR(TODAY())-YEAR(C2))*12+MONTH(TODAY())-MONTH(C2)+1)` |
| E2:E4 | Rent received | `=SUMIFS(Log!$E:$E,Log!$F:$F,$A2,Log!$D:$D,"Rent")` |
| F2:F4 | Still owed | `=D2-E2` |
