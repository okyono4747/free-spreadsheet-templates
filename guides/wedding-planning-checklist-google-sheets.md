# Wedding planning checklist template for Google Sheets and Excel, with dates

Type the wedding date and the day you start. Each of the 46 tasks gets a date to finish by. With less than a year to go, the early tasks move closer together, and the last eight weeks keep their dates.

**[Download the free template (.xlsx)](../templates/wedding-checklist-template.xlsx)** · no macros, no sign-up · [Step-by-step guide with examples](https://papercells.pages.dev/wedding-planning-checklist)

## Start

1. Download the file. In Google Sheets, open a blank spreadsheet and choose File > Import > Upload. In Excel, open the file.
2. Clear the made-up examples in the sand-colored cells.
3. Type your own values in those cells only. Everything else is a formula.

## Common questions

### We have only six months

Type the real start date in B2. Tasks that normally come more than 8 weeks before the wedding are squeezed evenly into the time you have.

### How do I add a task?

Type it below the last one, up to row 85, with the number of weeks before the wedding. Use a negative number for something after the wedding, for example -2.

### Everything says Late

The dates have passed. Check that B1 has the right year. If you started before you had the sheet, type x in Done for what is finished.

### Can I sort the list?

Yes, by any column. Select rows 6 to 85 first, all columns, so that each task keeps its weeks and its x.

## Formulas you can add

These are not in the file. The cells named here are empty, unless the text says that the formula replaces another one.

| Tab and cell | Formula | What it does |
| --- | --- | --- |
| Checklist I1 | `=B1-TODAY()` | Days left until the wedding. Format the cell as a number. |
| Checklist I2 | `=COUNTIF(E6:E85,"Late")` | How many tasks are late. |

## Every formula in the file

The first formula of each block, with the cells it fills. When you copy it down or to the right, the row numbers and column letters without a $ move with it.

**Checklist** tab

| Cells | Heading | Formula |
| --- | --- | --- |
| B3 | Tasks done | `=COUNTIFS(A6:A85,"<>",D6:D85,"<>")&" of "&COUNTA(A6:A85)` |
| C6:C85 | Finish by | `=IF(OR($B$1="",$B$2="",A6="",B6=""),"",$B$1-IF(B6*7<=56,MIN(B6*7,$B$1-$B$2),IF($B$1-$B$2>=364,B6*7,IF($B$1-$B$2<=56,$B$1-$B$2,MIN($B$1-$B$2,ROUND(56+(B6*7-56)*($B$1-$B$2-56)/308,0))))))` |
| E6:E85 | Status | `=IF(C6="","",IF(D6<>"","Done",IF(C6<TODAY(),"Late",IF(C6<=TODAY()+14,"Soon",""))))` |

## Related templates

- [Wedding budget](wedding-budget-google-sheets.md)
- [Monthly budget](monthly-budget-google-sheets.md)
- [All 15 templates](../README.md)

Made by [PaperCells](https://papercells.pages.dev), with the help of AI tools. Free to use and change, not to resell. General information only, not financial, tax or legal advice.
