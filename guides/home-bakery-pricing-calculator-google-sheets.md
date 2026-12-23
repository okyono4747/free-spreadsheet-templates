# Home bakery pricing calculator for Google Sheets and Excel

Type the ingredients of one batch, your time, the packaging and your overhead. The sheet shows what one item costs you and a price for the margin you want.

**[Download the free template (.xlsx)](../templates/bakery-pricing-template.xlsx)** · no macros, no sign-up · [Step-by-step guide with examples](https://papercells.pages.dev/how-to-price-baked-goods)

## Start

1. Download the file. In Google Sheets, open a blank spreadsheet and choose File > Import > Upload. In Excel, open the file.
2. Clear the made-up examples in the sand-colored cells.
3. Type your own values in those cells only. Everything else is a formula.

## Common questions

### The results are empty

Look at the Check cell. The numbers appear when it says OK. Most often a price, a pack size or an amount is missing.

### How do I type a percentage?

As a plain number: 40, not 40%.

### Is margin the same as markup?

No. Margin is the part of the price you keep. If an item costs 6.00 and sells for 10.00, the margin is 40%, while the markup on the cost is about 67%.

### How do I price a second product?

Copy the whole Product tab and rename it. Each copy works on its own.

## Formulas you can add

These are not in the file. The cells named here are empty, unless the text says that the formula replaces another one.

| Tab and cell | Formula | What it does |
| --- | --- | --- |
| Product H1 | `=IF(E1="OK",ROUNDUP(ROUND(E6/(1-25/100),6),2),"")` | A second price for shops that buy from you, here with a 25% margin. Change the 25 to your own number. |

## Every formula in the file

The first formula of each block, with the cells it fills. When you copy it down or to the right, the row numbers and column letters without a $ move with it.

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

## Related templates

- [Food cost calculator](food-cost-calculator-google-sheets.md)
- [Profit and loss](profit-and-loss-google-sheets.md)
- [All 15 templates](../README.md)

Made by [PaperCells](https://papercells.pages.dev), with the help of AI tools. Free to use and change, not to resell. General information only, not financial, tax or legal advice.
