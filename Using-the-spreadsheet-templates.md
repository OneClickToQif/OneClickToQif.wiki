## Where do I start?

If you want to quickly test the functionality of **_OneClickToQIF_**, the easiest way is by checking the following example spreadsheet:

* Download "_**accounts.xlsx**_". Open it. In the “control” tab:
    * Click the “Select folder” button. Select the folder where the QIF files will be exported.
    * Click the “Export” button. The data files will be generated. The transactions in every data tabs will be marked as “Y” in the “Exported” columns.

The project has another spreadsheet (and another set of macros) for _split transactions_. If you do not know what “split transactions” mean, you might not need them. Such transactions are carry amounts to different (more than two) accounts, such as payrolls. Gnucash documentation explains this type of transactions:

[http://www.gnucash.org/docs/v2.6/C/gnucash-guide/txns-registers-txntypes.html](http://www.gnucash.org/docs/v2.6/C/gnucash-guide/txns-registers-txntypes.html)

If you need split transactions, follow these steps:

* Download “_**payrolls.xlsx**_”. 
    * Click the “Select folder” button. Select the folder where the QIF files will be exported.
    * Click the “Export” button. The data files will be generated. The transactions in the spreadsheet will be marked as “Y” in the “Exported” column.

**Note**: The payroll sample in this project is made from the point of view of accounting of an employee. The example in the GNUCash documentation is made from the point of view of a company accounts to pay salaries.


## How to download bank account transactions and export them to QIF

1.	Download the transactions in spreadsheet format, as you normally would
2.	Paste them int the "Area for bank data " of the "checkin_accout"
3.	Mark the rows for downloaded transactions to "N" in the "(Exported)" column
4.	Go to the Control tab and click "Export"

## What are the "auxiliary formulas" columns?


## How can I re-export a set of transactions?

You just manually mark them with ’N’ in the“Exported” column.