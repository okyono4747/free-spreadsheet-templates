# Meal planner template with an automatic grocery list, for Google Sheets and Excel

Choose meals for the week from a dropdown. The sheet adds up every ingredient, takes off what you have at home and shows what to buy.

**[Download the free template (.xlsx)](../templates/grocery-list-template.xlsx)** · no macros, no sign-up · [Step-by-step guide with examples](https://papercells.pages.dev/automatic-grocery-list-google-sheets)

![Grocery list built from a weekly meal plan, with made-up meals](../images/grocery-list.png)

## Start

1. Download the file. In Google Sheets, open a blank spreadsheet and choose File > Import > Upload. In Excel, open the file.
2. Clear the made-up examples in the sand-colored cells.
3. Type your own values in those cells only. Everything else is a formula.

## Common questions

### A meal is missing from the dropdown

Type its name in column F of the Plan tab first. Then add its ingredients on the Meals tab, one row per item.

### The Meals tab says Fix: add this item to List

The item name has no exact match on the List tab. Check the spelling, for example Tomato and Tomatoes, or add the item to the List tab once.

### The Plan tab counts meals that are not in the list

That number is for words such as Leftovers or Eating out. They stay in your plan and add nothing to the grocery list.

### I want to see only what I need to buy

Turn on a filter on the List tab and hide the zeros and blanks in the To buy column.

## Formulas you can add

These are not in the file. The cells named here are empty, unless the text says that the formula replaces another one.

| Tab and cell | Formula | What it does |
| --- | --- | --- |
| Meals F2 | `=IF(COUNT(C2,E2)=2,C2*E2*Plan!$K$1,"")` | Cook for more people. Type a factor in Plan K1, for example 2 for double. This replaces the formula in Meals F2. Copy it down. |

## Every formula in the file

The first formula of each block, with the cells it fills. When you copy it down or to the right, the row numbers and column letters without a $ move with it.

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

## Related templates

- [Monthly budget](monthly-budget-google-sheets.md)
- [Habit tracker](habit-tracker-google-sheets.md)
- [All 12 templates](../README.md)

Made by [PaperCells](https://papercells.pages.dev), with the help of AI tools. Free to use and change, not to resell. General information only, not financial, tax or legal advice.
