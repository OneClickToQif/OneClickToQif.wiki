If you have a spreadsheet with split transactions:
•	Insert a new row. It can be at any position (any row number) on the top of the data. 
•	In this new row:
o	Label the first cell (column #1) as “QIF”. 
o	Label the cell over the date column in the former row as “Date”
o	Label the cell of the export column as “Exported”. This column indicates which transactions have already been exported. 
o	Label the cell over the column with comments as “Memo”
o	Label the cell over the columnn with the amount going to the actual account as “Main”
o	Label the cells over other columns for amounts going to other accounts, with the name of those accounts. If you want to invert the amount when exporting (from positive to negative and viceversa), append “(neg)” to the label.

The next step is to import the macros:
1.	Download these files:
•	Module_export_split_transactions.bas
•	Module_util_split_transactions.bas
 from the project at:
https://github.com/OneClickToQif/OneClickToQif
2.	Press “Alt+F11” to open Visual Basic editor. 
3.	Click right button on the VBAProject, and select “Import File”. 
4.	Import the two files above

Note: The payroll sample in this project is made from the point of view of accounting of an employee. The example in the GNUCash documentation is made from the point of view of a company accounts to pay salaries.
