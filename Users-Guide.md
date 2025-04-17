# Introduction

The application allows Leo to buy a Koffee from a list of choices. He can find out how many Koffees he has purchased over a number of days. 

Leo can set reminders to perform a task, attend an event or any other thing he would like to do in the future.

Leo can add notes to a log. Think of it as a mini diary. He can keep track of this thoughts.

Additionally, Leo can display all of his reminders and notes. There are housekeeping functions Leo can perform to keep the application running smoothly.

# Main Menu

The main menu is shown below. Enter the number of the function you want to perform. An invalid entry returns you to this menu.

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

# Buy a Koffee

The following selection list is displayed when **Buy a Koffee** is selected. An invalid selection returns you to this menu. The main menu is displayed after you complete your selection.

Make a selection (use the number):
* 1 Americano
* 2 Cappuccino
* 3 DoubleDouble
* 4 Expresso
* 5 Latte

The following message is displayed when you have made a selection, where nnnn is the selected Koffee and xx.xx is the price.

`You bought a nnnn Koffee for xx.xx.`

# Get Koffee Count

The following prompt is displayed when **Get Koffee count** is selected. Enter a number of days in the past you want searched for Koffee purchases. An invalid entry displays the prompt again. The main menu is displayed after these messages.

`Enter range in number of days: n`

If Koffees have been purchased during the entered time period, the following message is displayed.

`Number of Koffees purchased in last n days: x`

If the file is empty or Leo has not made any purchases in the last n days, the following message is displayed.

`You have not made any Koffee purchases in the last n days.`

# Set a Reminder

The following series of prompts are displayed when **Set a Reminder** is selected. The main menu is displayed after these messages. You need not enter a value for the alert interval or add a note. The default is no alert interval. You can have an empty note. Just press enter to bypass entering these values. 

The alert interval alerts you to an upcoming reminder.

`Enter Reminder title:`

Give your reminder a title. Such as Doctor's Appt or Go to the gym.

`Enter Reminder trigger date (MM/DD/YYYY):`

`Enter Reminder trigger time (HH:MM AM/PM):`

`Enter alert interval (optional):`

`Add a reminder note (optional):`

The following message is displayed when setting a reminder is successful.

`Reminder: _title_ set for _date_ at _time_.`

# Create a Log Entry

The following prompt is displayed when **Create a Log entry** is selected. You type the content of the log message after the prompt message. The log entry is not saved if nothing is entered. The main menu is displayed after these messages. 

`Enter Log entry.`

The following message is displayed when creating a log entry is successful.

`Log entry saved.`

# List Reminders

All reminder entries are displayed when **List Reminders** is selected. The main menu is displayed after these messages.

If the file is empty, the following message is displayed.

`There are no reminders to display.`

# List Log Entries

All log entries are displayed when **List Log entries** is selected. The main menu is displayed after these messages.

If the file is empty, the following message is displayed.

`There are no log entries to display.`

# Set Base Koffee Price

The following prompt is displayed when **Set Base Koffee price** is selected. You enter a price in dollars and cents. The main menu is displayed after these messages.

`Enter base Koffee price:  xx.xx`

The application displays the following message when setting the base price is successful.

`Base price xx.xx saved.`

# Reset Files

The following selection list is displayed when **Reset files** is selected. The main menu is displayed after these messages.

Make a selection (use the number). Enter Exit to terminate.
* 1 All
* 2 Log entries
* 3 Reminders
* 4 Koffee

If All is selected, all files are deleted. If Log entries is selected, only the log file is deleted. If Reminders is selected, 
only the reminder file is deleted. If Koffee is selected, only the Koffee file is deleted. The app is silent if a file is not found.

A warning message is displayed before a file is deleted. If All is selected, the following message is displayed.

`Do you want to delete all files? Reply Yes to delete. Reply No to keep files.`

If a single file is selected, the following message is displayed.

`Do you want to delete _name_ file? Reply Y or N.` 

Where _name_ is one of the following:
* Log
* Reminder
* Koffee.

# Exit

The following message is displayed when **Exit** is selected. This terminates the application.

`Leo has left the building!`