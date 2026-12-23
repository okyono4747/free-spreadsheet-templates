# Rental property income and expense template for Google Sheets and Excel

One log for all properties. The sheet shows income, running costs, net income and cash flow for each property, net income for each month, and what each tenant still owes.

**[Download the free template (.xlsx)](../templates/rental-property-template.xlsx)** · no macros, no sign-up · [Step-by-step guide with examples](https://papercells.pages.dev/rental-property-income-expense-spreadsheet)

## Start

1. Download the file. In Google Sheets, open a blank spreadsheet and choose File > Import > Upload. In Excel, open the file.
2. Clear the made-up examples in the sand-colored cells.
3. Type your own values in those cells only. Everything else is a formula.

## Common questions

### Why is a deposit not income?

In this sheet a deposit has its own type, so money you may have to give back never looks like income. Ask a tax adviser how to report it where you live.

### Where do I put the mortgage?

Use the type Loan. It lowers cash flow and leaves net income as it is. If you want to see the interest as a cost, log it as a separate Expense row.

### A cost belongs to all properties

Use a property called General, as in the example.

### How do I add a property or a tenant?

Copy the last row down on the Properties or Tenants tab. For a property, do the same on the Months tab.

## Formulas you can add

These are not in the file. The cells named here are empty, unless the text says that the formula replaces another one.

| Tab and cell | Formula | What it does |
| --- | --- | --- |
| Properties J1 | `=SUMIFS(Log!E:E,Log!B:B,"Oak Duplex",Log!C:C,"Expense",Log!D:D,"Repairs")` | What one property cost you in one category. Change the two names to your own. |

## Every formula in the file

The first formula of each block, with the cells it fills. When you copy it down or to the right, the row numbers and column letters without a $ move with it.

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

## Related templates

- [Rent payment tracker](rent-payment-tracker-google-sheets.md)
- [Profit and loss](profit-and-loss-google-sheets.md)
- [All 15 templates](../README.md)

Made by [PaperCells](https://papercells.pages.dev), with the help of AI tools. Free to use and change, not to resell. General information only, not financial, tax or legal advice.
