# Overview

The Prototype shows a Graphical User Interface (GUI). We will implement a console application. That interface will resemble what is shown below. Even that may change as implementation proceeds. Certain portions of this display are due to the tool used to create this Wiki page. For instance, lists show as bullet points. They will not be bullet points in the implementation.

Select one of the following actions:
* Buy a Koffee
* Get Koffee count
* Set a Reminder
* Create a Log entry
*
* List Reminders
* List Log entries
* Set base Koffee price
* Reset files
*
* Exit

## Buy a Koffee

The following message is displayed when **Buy a Koffee** is selected. The main menu is displayed after this message.

[System response]

You bought a Koffee for $xx.xx.

## Get Koffee Count

The following messages are displayed when **Get Koffee count** is selected. The main menu is displayed after these messages.

[Prompt]

Enter range in number of days: n

[System response]

Number of Koffees purchased in last n days: x

Total money spent:                          $xx.xx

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

If Next is selected, the reminder closes to the current date is displayed. If All is selected, all future reminders are displayed.

## List Log Entries

The following messages are displayed when **List Log entries** is selected. The main menu is displayed after these messages.

[System response]

All log entries are displayed.

## Set Base Koffee Price

The following messages are displayed when **Set Base Koffee price** is selected. The main menu is displayed after these messages.

[Prompt]

Enter base Koffee price:  $xx.xx

[System response]

Base price $xx.xx saved.

## Reset Files

The following messages are displayed when **Reset files** is selected. The main menu is displayed after these messages.

Select one of the following options:
* All
* Log entries
* Reminders

If All is selected, both log entry and reminder files are deleted. If Log entries is selected, only the log file is deleted. If Reminders is selected, 
only the reminder file is deleted.

## Exit

The following message is displayed when **Exit** is selected.

[System response]

Leo has left the building!