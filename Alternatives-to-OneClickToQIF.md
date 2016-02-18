GnuCash documentation includes [several ways to export from Excel to QIF](http://wiki.gnucash.org/wiki/FAQ#Q:_How_do_I_convert_from_CSV.2C_TSV.2C_XLS_.28Excel.29.2C_or_SXC_.28OpenOffice.org_Calc.29_to_a_QIF.3F).

However I do not find practical neither of them, for two reasons:

1. Each time you export a spreadsheet, these alternative methods require entering various data and make several clicks.

    For example, the macros at "[xl2qif.chez-alice.fr](xl2qif.chez-alice.fr)" need for each export to select the columns to be exported (and which ones not to be), and click on them in the proper order. This is error-prone and takes time to make that choice.

    Let’s say you have to export 6 spreadsheet tabs (4 for bank accounts and 2 for credit cards) once a week. So each week, you would have to enter each of the tabs and repeat that process 6 times.

    Other methods including pre-export to CSV format are even worse. 

    With _**OneClickToQIF**_, this process is done in a single click for the 6 tabs.

2. In these alternative methods, there is no way to export spreadsheets with **split transactions**.

    Therefore, I can not export my payroll spreadsheet to QIF format, or other spreadsheets containing split transactions.
With OneClickToQIF, this process is also carried out in a single click

Furthermore, OneClickToQIF is **Open Source and released under the GNU GPL license**, so you can view the code, modify it if you consider it necessary, and have the support of many other contributors that will improve the functionality and solve potential issues.