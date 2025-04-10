# Introduction

The application allows Leo to buy a Koffee from a list of choices. He can find out how many Koffees he has purchased over a number of days. 

Leo can set reminders to perform a task, attend an event or any other thing he would like to do in the future.

Leo can add notes to a log. Think of it as a mini diary. He can keep track of this thoughts.

Additionally, there are housekeeping functions Leo can perform to keep the application running smoothly.

Select one of the following actions (use the number):
* 1 Buy a Koffee
* 2 Get Koffee count
* 3 Set a Reminder
* 4 Create a Log entry
*
* 5 List Reminders
* 6 List Log entries
* 7 Set base Koffee price
* 8 Reset files
*
* 99 Exit

## Buy a Koffee

The following message is displayed when **Buy a Koffee** is selected. The main menu is displayed after this message.

[Prompt]

Make a selection (use the number):
* 1 Americano
* 2 Cappuccino
* 3 DoubleDouble
* 4 Expresso
* 5 Latte

[System response]

You bought a Koffee for $xx.xx.

## Get Koffee Count

The following messages are displayed when **Get Koffee count** is selected. The main menu is displayed after these messages.

[Prompt]

Enter range in number of days: n

[System response]

Number of Koffees purchased in last n days: x

If the file is empty or Leo has not made any purchases in the last n days, the following message is displayed.

[System response]

You have not made any Koffee purchases in the last n days.

## Set a Reminder

The following messages are displayed when **Set a Reminder** is selected. The main menu is displayed after these messages. You need not enter a value for recurrence count, alert interval or add a note. The count defaults to one. The default is no alert interval. You can have an empty note. Just press enter to bypass entering these values. The alert interval alerts you to an upcoming reminder.

[Prompt]

Enter Reminder date:

Enter Reminder time:

Enter recurrence count:

Enter alert interval (integer in days):

Add a Note:

[System response]

Reminder set for _date_ at _time_.

## Create a Log Entry

The following messages are displayed when **Create a Log entry** is selected. The main menu is displayed after these messages. The log entry is not saved if nothing is entered.

[Prompt]

Enter Log entry.

[System response]

Log entry saved.

## List Reminders

The following messages are displayed when **List Reminders** is selected. The main menu is displayed after these messages.

All reminder entries are displayed.

If the file is empty, the following message is displayed.

[System response]

There are no reminders to display.

## List Log Entries

The following messages are displayed when **List Log entries** is selected. The main menu is displayed after these messages.

[System response]

All log entries are displayed.

If the file is empty, the following message is displayed.

[System response]

There are no log entries to display.

## Set Base Koffee Price

The following messages are displayed when **Set Base Koffee price** is selected. The main menu is displayed after these messages.

[Prompt]

Enter base Koffee price:  $xx.xx

[System response]

Base price $xx.xx saved.

## Reset Files

The following messages are displayed when **Reset files** is selected. The main menu is displayed after these messages.

[Prompt]

Select one of the following options (use the number):
* 1 All
* 2 Log entries
* 3 Reminders
* 4 Koffee

If All is selected, all files are deleted. If Log entries is selected, only the log file is deleted. If Reminders is selected, 
only the reminder file is deleted. If Koffee is selected, only the Koffee file is deleted. The app is silent if a file is not found.

A warning message is displayed before a file is deleted. If All is selected, the following message is displayed.

[System response]

Do you want to delete all files? Reply Yes to delete. Reply No to keep files.

If a single file is selected, the following message is displayed.

[System response]

Do you want to delete _name_ file? Reply Yes to delete. Reply No to keep file. 

Where _name_ is one of the following:
* Log
* Reminder
* Koffee.

## Exit

The following message is displayed when **Exit** is selected.

[System response]

Leo has left the building!