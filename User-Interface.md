# Overview

The Prototype shows a Graphical User Interface (GUI). We will implement a console application. That interface will resemble what is shown below. Even that may change as implementation proceeds. Certain portions of this display are due to the tool used to create this Wiki page. For instance, lists show as bullet points. They will not be bullet points in the implementation.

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

Make a selection:
* Americano
* Cappuccino
* DoubleDouble
* Expresso
* Latte

[System response]

You bought a Koffee for $xx.xx.

## Get Koffee Count

The following messages are displayed when **Get Koffee count** is selected. The main menu is displayed after these messages.

[Prompt]

Enter range in number of days: n

[System response]

Number of Koffees purchased in last n days: x

Total money spent:                          $xx.xx

If the file is empty or Leo has not made any purchases in the last n days, the following message is displayed.

[System response]

You have not made any Koffee purchases in the last n days.

## Set a Reminder

The following messages are displayed when **Set a Reminder** is selected. The main menu is displayed after these messages. You need not enter a value for recurrence count or add a note. The count defaults to one. You can have an empty note. Just press enter to bypass entering these values.

[Prompt]

Enter Reminder date:

Enter Reminder time:

Enter recurrence count:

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

Select Reminders to list:
* Next
* All

If Next is selected, the reminder closes to the current date is displayed. If All is selected, all future reminders are displayed. If the file is empty, the following message is displayed.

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

Select one of the following options:
* All
* Log entries
* Reminders
* Koffee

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