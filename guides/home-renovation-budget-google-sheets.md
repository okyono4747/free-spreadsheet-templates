# Home renovation budget template for Google Sheets and Excel

List the jobs with a plan, a quote and extras. List every payment you have agreed on. The sheet shows what is left after a reserve, what is overdue and what is due in the next 14 days.

**[Download the free template (.xlsx)](../templates/home-renovation-budget-template.xlsx)** · no macros, no sign-up · [Step-by-step guide with examples](https://papercells.pages.dev/home-renovation-budget-google-sheets)

## Start

1. Download the file. In Google Sheets, open a blank spreadsheet and choose File > Import > Upload. In Excel, open the file.
2. Clear the made-up examples in the sand-colored cells.
3. Type your own values in those cells only. Everything else is a formula.

## Common questions

### Should I change Planned when I get a quote?

No. Leave Planned as it was and type the price in Quote. The Over plan column then shows the difference.

### What does No payment planned mean?

It is the part of the expected cost that has no row on the Payments tab yet. Ask the contractor when that part is due.

### A payment says Fix: job name

The job on the Payments tab must be spelled as on the Jobs tab, and each job name may be used only once there.

### How large should the reserve be?

The 10% in the example is not a rule. Type your own percentage in B2.

## Formulas you can add

These are not in the file. The cells named here are empty, unless the text says that the formula replaces another one.

| Tab and cell | Formula | What it does |
| --- | --- | --- |
| Jobs K1 | `=SUMIFS(Payments!C2:C201,Payments!B2:B201,"Plumber*")` | Everything you agreed to pay one contractor. The star finds every row that starts with that word. |

## Every formula in the file

The first formula of each block, with the cells it fills. When you copy it down or to the right, the row numbers and column letters without a $ move with it.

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

## Related templates

- [Monthly budget](monthly-budget-google-sheets.md)
- [Invoice tracker](invoice-tracker-google-sheets.md)
- [All 12 templates](../README.md)

Made by [PaperCells](https://papercells.pages.dev), with the help of AI tools. Free to use and change, not to resell. General information only, not financial, tax or legal advice.
