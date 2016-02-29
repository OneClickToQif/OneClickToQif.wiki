Insert a new row under the header, which should be row # 2 (*). Tag this row of the spreadsheet with the following labels (without quotes):
•	“(Memo)” column: el comentario del movimiento
•	“(Category)” column: the category. In Gnucash this corresponds to the target account. Based on this value, the transaction will be imported into the appropriate account. In the sample templates this field is validated from a list.
•	“(Exported)” column: this field indicates whether the transactions have previously been exported. Only transactions with "N" value will be exported. The export macro will automatically set the value to "Y". 
•	“(Amount)” column: transaction value
•	“(Date)” column: date of the transaction
The next step is to import the macros:
1.	Download these files:
•	Module_export.bas
•	Module_format.bas
•	Module_util.bas
 from the project at:
https://github.com/OneClickToQif/OneClickToQif
2.	Press “Alt+F11” to open Visual Basic editor. 
3.	Click right button on the VBAProject, and select “Import File”. 
4.	Import the three files above
To begin to export you have two options:
a)	Press “Alt+F8”, then select “ExportAllToQIF” macro
b)	Add a button to run the macro: At “Programmer” menu tab, “Insert” button, Form controls, click the button item to create a button in the spreadsheet. Then assign the “ExportAllToQIF” macro  to the new button 

(*)The position of the labels row can not be changed for the simple transactions spreadsheet. If you need it, make a request at the address in the “How to get help” section.
