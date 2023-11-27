## New Commands were added along with improving existing commands.

### New Commands:
1. Since searching through all existing transactions is exhausting, we created a new command `/search` by which you can search historical transactions based on the category of the transaction.

![image](https://github.com/Mrityunjay243/dollar_bot/assets/50790953/33712add-ce5c-485b-8ec2-c3343f7073c5)

2. The application originally only supported exporting data in PDF format. The format is easy for humans to understand but for software not so much. Therefore, we created a command `/export`, which can export transaction data in either CSV or Excel format.

![image](https://github.com/Mrityunjay243/dollar_bot/assets/50790953/5c853ca7-c340-4a57-ae26-34eb0558ef61)

3. The stakeholders of the application now contact us, the developers by using the `/support` command. This command will display contact information and also a way for stakeholders to create new issues.

![image](https://github.com/Mrityunjay243/dollar_bot/assets/50790953/2cf21e8f-b87e-4623-b809-d47f911d6f45)

### Improved Commands
1. Originally the application only supported transactions to be added in USD. However, to us, it felt very restrictive and hindered with the internationalization of the application. So we added the feature that whenever a user adds/updates a new expense or adds/updates a new budget the user can specify the three-character currency code in which the amount is being entered. It'll be converted to USD and stored in USD format. If no currency code is specified then it is assumed to be USD.

![image](https://github.com/Mrityunjay243/dollar_bot/assets/50790953/f5e8eed6-a99b-4fe1-ae29-8bffd6c0d51c)

2. The PDF command originally generated PDF for all the historical transactions stored in the bot. But, the user might not need very old transaction details in the pdf, therefore we improved the command to handle from and to dates too. The user can specify from and to date and pdf will contain data only for that time period.

![image](https://github.com/Mrityunjay243/dollar_bot/assets/50790953/3d5c8ef8-6952-4ba3-8972-42c40cdd287c)

# Discord Support 

Added Discord support and now it can be added as a bot to your server.

Features added to Discord support
- Add an Expense 
- Delete an expense
- See Interactive diagrams for Expenses added 
- Filter Out using Date

Video Demonstrating it.. 
[DiscordBot](https://github.com/Mrityunjay243/dollar_bot/assets/48481966/8fd64294-9718-4a39-a718-75ec2925cb9e)

 


