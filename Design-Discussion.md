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