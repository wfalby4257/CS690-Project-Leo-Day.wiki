# File Formats

The app manages four files. One for the base Koffee price. One for the Koffee purchases. Another for the Reminders. And another for the Log entries. All files will contain only strings. Each "record" in the file is terminated by a semicolon. A "record" is a single Koffee purchase, a single reminder or a single log entry. The spaces separating the items are for readability and will not be in the file.

## Base Koffee price

xx.xx

A string representing the price for a cup of Koffee. A simplifying assumption is that all Koffee selections are the same price.

## Koffee Purchases File

price, count, day number, purchase date/time, type;

## Reminder File

added date/time, trigger date, trigger time, recurrence count, alert interval, note;

## Log File

added date/time, note;

