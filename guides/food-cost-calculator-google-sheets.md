# Food cost calculator template for Google Sheets and Excel

Cost of one serving from pack prices, food cost percentage, and the menu price that meets your target. A Menu tab compares up to 40 dishes, and a Month tab works out food cost from your stock counts.

**[Download the free template (.xlsx)](../templates/food-cost-template.xlsx)** · no macros, no sign-up · [Step-by-step guide with examples](https://papercells.pages.dev/food-cost-calculator)

## Start

1. Download the file. In Google Sheets, open a blank spreadsheet and choose File > Import > Upload. In Excel, open the file.
2. Clear the made-up examples in the sand-colored cells.
3. Type your own values in those cells only. Everything else is a formula.

## Common questions

### The results are empty

Read the Check cell, E1 on the Dish tab. It says what is missing. A row with a problem has a Fix note next to it.

### What is Usable %?

What is left after peeling, trimming or boning. If 1,000 g of onions gives 850 g of peeled onion, type 85. Leave the cell empty when you use everything.

### How do I add a second recipe?

Copy the Dish tab. Then, on the Menu tab, type = in the cost cell of a new row, click E2 on the copied tab and press Enter.

### Why is the month higher than the recipes?

The Month tab counts food you bought and used, including waste, large portions, staff meals and old prices. The recipes count only what should have been used.

### Which units can I use?

Any, as long as the pack size and the amount use the same one, for example grams and grams.

## Formulas you can add

These are not in the file. The cells named here are empty, unless the text says that the formula replaces another one.

| Tab and cell | Formula | What it does |
| --- | --- | --- |
| Menu I5 | `=IF(G5="","",H5-G5)` | Money left after food for all plates of that dish. Copy it down to I44 to see which dishes pay the bills. |
| Month H2 | `=IF(G2="","",(G2-0.28)*E2)` | Money above a 28% target. Change 0.28 to your own target. A negative result means that you are below it. |

## Every formula in the file

The first formula of each block, with the cells it fills. When you copy it down or to the right, the row numbers and column letters without a $ move with it.

**Dish** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| E1 | Check | `=IF(COUNTIF(G8:G37,"Fix*")>0,"Fix the ingredient list",IF(COUNT(B2,B4)<2,"Fill in B2 and B4",IF(OR(B2<=0,B4<=0,B4>100),"Fix: check B2 and B4",IF(B4<1,"Type 30 for 30%, without the % sign",IF(COUNT(F8:F37)=0,"Add an ingredient","OK")))))` |
| E2 | Cost of one serving | `=IF(E1="OK",SUM(F8:F37)/B2,"")` |
| E3 | Food cost % at the menu price | `=IF(AND(E1="OK",N(B3)>0),E2/B3,"")` |
| E4 | Left after food, per serving | `=IF(E3="","",B3-E2)` |
| E5 | Price that meets the target | `=IF(E1="OK",ROUNDUP(ROUND(E2/(B4/100),6),2),"")` |
| F8:F37 | Cost | `=IF(AND(COUNT(B8:D8)=3,N(C8)>0,MIN(B8:D8)>=0,IF(E8="",100,N(E8))>=1,IF(E8="",100,N(E8))<=100),B8/C8*D8/(IF(E8="",100,N(E8))/100),"")` |
| G8:G37 | Check | `=IF(AND(A8="",COUNTA(B8:E8)=0),"",IF(F8="","Fix: price, pack size, amount or usable %",""))` |

**Menu** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| B1 | Food cost % of everything sold | `=IF(SUM(H5:H44)>0,SUM(G5:G44)/SUM(H5:H44),"")` |
| B2 | Left after food, everything sold | `=IF(SUM(H5:H44)>0,SUM(H5:H44)-SUM(G5:G44),"")` |
| B5 | Cost of one serving | `=Dish!$E$2` |
| E5:E44 | Food cost % | `=IF(AND(COUNT(B5:C5)=2,N(C5)>0),B5/C5,"")` |
| F5:F44 | Left after food | `=IF(E5="","",C5-B5)` |
| G5:G44 | Cost of all sold | `=IF(OR(E5="",COUNT(D5)=0),"",B5*D5)` |
| H5:H44 | Sales | `=IF(G5="","",C5*D5)` |

**Month** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| B3:B53 | Stock at the start | `=IF(D2="","",D2)` |
| F2:F53 | Food used | `=IF(COUNT(B2:D2)=3,B2+C2-D2,"")` |
| G2:G53 | Food cost % | `=IF(AND(F2<>"",N(E2)>0),F2/E2,"")` |

## Related templates

- [Bakery pricing calculator](home-bakery-pricing-calculator-google-sheets.md)
- [Profit and loss](profit-and-loss-google-sheets.md)
- [All 15 templates](../README.md)

Made by [PaperCells](https://papercells.pages.dev), with the help of AI tools. Free to use and change, not to resell. General information only, not financial, tax or legal advice.
