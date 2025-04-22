# File Formats

The app manages four files. One for the base Koffee price. One for the Koffee purchases. Another for the Reminders. And another for the Log entries. All files will contain only strings. Each "record" in the file is terminated by a semicolon. A "record" is a single Koffee purchase, a single reminder or a single log entry. The spaces separating the items are for readability and will not be in the file.

## Base Koffee price

xx.xx

A string representing the price for a cup of Koffee. A simplifying assumption is that all Koffee selections are the same price.

## Koffee Purchases File

purchase date/time, price, count, type, day number;

Where `count` is the number of Koffees purchased. And `day number` is a number representing the sequential count of the day with January 1st being number 1. This simplifies determining how many Koffees have been purchased in the last number of days.

## Reminder File

added date/time, title, trigger date, trigger time, alert interval, note;

Where `title` is a meaningful note for this Reminder. For example, a title might be "Doctor's Appointment."

## Log File

added date/time, note;

