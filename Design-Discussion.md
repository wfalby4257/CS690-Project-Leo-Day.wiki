# Class Diagrams

The class diagrams show one view of the system, the object view. These diagrams are subject to change as implementation proceeds. You must forgive my lack of artistry in creating the class diagrams. My inability to create stunning diagrams has never been an impediment to my creating good design documents.

![image](https://github.com/user-attachments/assets/dc006277-2d5e-4d53-b9a2-d1ee2e0b26c2)


As mentioned in the Architecture discussion, the app, KoffeeKount, is the originating object. A brief description of the attributes and methods of the other classes of this app follows.

## Koffee Class

This class contains how much Leo paid for a particular cup of coffee and how many he purchased. It also contains the type of coffee. This may prove useful for later reporting. The day number makes it easier to report coffee consumption over a time period. The date of the purchase will make for easier future reporting.

## Reminder Class

This class contains the date and time the reminder should trigger. There is also a recurrence count, should Leo want this reminder to trigger more than once. Leo can add a note to this reminder. There is an alert time interval. That is a reminder of the reminder. The date the reminder was added may be useful for future reporting and give Leo a hint as to when he added this reminder.

## Log Class

This class contains the date, time and text of the log.

## File Class

This class performs the various file operations.

# Activity Diagrams

These diagrams may change during implementation.

## Buying a Koffee

![image](https://github.com/user-attachments/assets/72aceae7-38f9-4a89-92ee-bab07f550ee0)


Leo can set the base price for a cup of coffee when he makes the first purchase or use the system default. The app defaults to a count of one cup, unless Leo enters another value. The app creates the Koffee object and passes it to the File handler to be written to the datastore.

## List Koffee Count

![image](https://github.com/user-attachments/assets/00931b1f-637f-4be7-a020-3a14a2f9f154)

In the initial implementation, Leo can ask how many cups of Koffee have I purchased in the last six days. In future iterations, Leo will be able to ask how many lattes have I purchased between these two dates.

## Add Log Entry

Leo can add an entry to his log. This is free-form text. The app adds the date/time when the log entry was added.

![image](https://github.com/user-attachments/assets/45f9fb89-df85-4981-ad4e-138c02e73138)

## Add Reminder

Leo adds the trigger date/time, the recurrence count and alert interval. There are system defaults for the count and interval. The app adds the date/time when the reminder was added.

![image](https://github.com/user-attachments/assets/84d20082-e1e4-4be3-90d7-4ee14a91a4a2)

## Housekeeping

This section describes various maintenance functions that makes the app easier to use.

![image](https://github.com/user-attachments/assets/8eef4607-b66d-470f-81da-bd2497984e6c)

### Set Base Koffee Price

![image](https://github.com/user-attachments/assets/daef21e0-53b2-4230-a9b7-7c01942e3a6d)

### List Files
 
The file to list, either the log file or the reminder file, is passed into this function.

![image](https://github.com/user-attachments/assets/16ca8d82-d8bc-4f29-b9ce-f67e04487dbb)

### Delete Files

The file to delete is passed into this function. The special value, "ALL" may be passed in to indicate that both files are to be deleted.

![image](https://github.com/user-attachments/assets/1c90494b-b89d-43ea-ac58-da2804b4048b)


