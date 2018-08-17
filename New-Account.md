# New Account Window
Please note that this is the same as the "Edit Account Window", but will just start with all of the information being blank.

[![new_account.png](https://s33.postimg.cc/am7p7s0y7/new_account.png)](https://postimg.cc/image/e5tmxl3nv/)

## Auto-Detect
The Auto-Detect button is used to have the program try and figure out what settings are needed in your file. It will scan your file for common terms and if those terms are found it will know for example; which column contains your dates, and which column contains your debits.
It is **strongly** advised that you click this button and then check it for reasonability. If you do discover any error you can update the settings prior to saving. If you do encounter an error please upload a copy of your CSV and notify me so I can make future updates to the program to detect it.

## Account Name
Account name can be anything you want it to be, this is used only for your identification purposes, and is not used by Quicken.

## Account Number
This is your unique indentifer with the bank, while the bank number would be for anyone at the bank this is your account. The account number must be numeric and must be great than one digit long. For more information on account number go here: [https://www.ecsi.net/help/help_bcgi16_check.html](https://www.ecsi.net/help/help_bcgi16_check.html)

## Bank Number
Bank numbers must be all numeric, and has to be exactly nine digits. The reason it has to be exactly nine due to how the ABA assigns numbers. For more information on the ABA and how to determine your bank number go here: [https://www.ecsi.net/help/help_bcgi16_check.html](https://www.ecsi.net/help/help_bcgi16_check.html)

## Currency
Currency has to be USD. If you are wondering why it is because Quicken requires non-USD based accounts to made into QIF format. Furthermore, you have to have certain settings and versions of Quicken to even be able to do this. I will gladly add support for non-USD based currencies given enough feedback and monetary support as it would require a decent amount of additional research, as well as programming. If you would like me to create this please leave a comment on my YouTube and also upload a QIF file that is non-USD so I can see how the file has to be structured.

### Sources Found: 

[https://www.quicken.com/support/how-do-i-set-quicken-use-multiple-currencies](https://www.quicken.com/support/how-do-i-set-quicken-use-multiple-currencies)

[https://getsatisfaction.com/quickencommunity/topics/foreign-checking-account-currency-corrupted-by-qfx-import-web-connect-file](https://getsatisfaction.com/quickencommunity/topics/foreign-checking-account-currency-corrupted-by-qfx-import-web-connect-file)

[https://getsatisfaction.com/quickencommunity/topics/problem-importing-non-us-transactions-into-quicken](https://getsatisfaction.com/quickencommunity/topics/problem-importing-non-us-transactions-into-quicken)

## Account Type
Currently checking, savings, credit card, and credit line are supported. If there is another type besides investments that you are need please upload a working QFX so I can take a look on how to make my program make it. The more comments and donations I get the more likely I will be able to add these types in the future.

### Why not investments?
Investments are far more tricky as you need a lot of additional information which is not usually provided on the CSV. Some information that is likely missing is, CUSIP/Ticker, Lot, Par, if it is a corporate action, stock exchange on which it took place, etc. If I go off of missing information it could cause disastrous downstream effect to your account. Personally I love [SigFig](https://www.sigfig.com/site/#/home/am) and I am not affiliated with them in any way, just a happy customer.

## Date Column
This is the column where you dates are populated in the CSV. You should type the letter that corresponds to where it is in the file (like Excel) the first column will be "A" for example. You can enter your column letter as "A" or "a", but not a number.

### Conversion Error? Check here first.
This is also usually the biggest cause for error during the conversion process. Since dates come in multiple formats MM/DD/YYYY, DD/MM/YYYY, YYYY/MM/DD, including two digit year, hyphens instead of dashes, serial numbers, and even spaces before or after the date; it can be hard to know all of the weird things everyone's bank will do. If you are having an error, format you dates to MM/DD/YYYY and make sure to remove all spaces before and after the date. If you do run into an error please upload a copy of your CSV and leave a comment on my YouTube. The more comments I get and donations I get the more I can prioritize these types of issues.

## Payee Column
This is who you are paying, or who you are receiving money from. You should type the letter that corresponds to where it is in the file (like Excel) the first column will be "A" for example. You can enter your column letter as "A" or "a", but not a number.

In the older version I used to call this the Long Description Column, but more people are familiar with this terminology.

## Memo Column
This is typically the same as the payee for most banks, but sometimes banks will have an alternative description. For example if you write a check to someone and you put "for services rendered", that part would be the memo. You should type the letter that corresponds to where it is in the file (like Excel) the first column will be "A" for example. You can enter your column letter as "A" or "a", but not a number.

In the older version I used to call this the Short Description Column, but more people are familiar with this terminology.

## Debits Column
For most CSVs this would be the transactions with negative numbers. This can be the same as the column with positive numbers, but some banks have two separate columns. You should type the letter that corresponds to where it is in the file (like Excel) the first column will be "A" for example. You can enter your column letter as "A" or "a", but not a number.

## Credits Column
For most CSVs this would be the transactions with positive numbers. This can be the same as the column with negative numbers, but some banks have two separate columns. You should type the letter that corresponds to where it is in the file (like Excel) the first column will be "A" for example. You can enter your column letter as "A" or "a", but not a number.

## Entry Type Column
**This is not used in most banks. Typically this should be left blank!**

If all of your transactions are positive, but there are supposed to be debits and credits, some banks have a separate column that will say if it is a debit or a credit. If this is the case then you should type the letter that corresponds to where it is in the file (like Excel) the first column will be "A" for example. You can enter your column letter as "A" or "a", but not a number.

## Check # Column
**This is not used in most banks. Typically this should be left blank!**

If you write checks, and if your banks supports this data in the CSV you can import what check numbers are used. If this is the case then you should type the letter that corresponds to where it is in the file (like Excel) the first column will be "A" for example. You can enter your column letter as "A" or "a", but not a number.