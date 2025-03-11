# Scenario: A Day in the Life of Leo

### Morning

Leo wakes up and glances at his phone to check the time. He remembers that he planned to start his day with meditation but realizes he forgot to set a reminder. “I’ll just do it tomorrow,” he tells himself for the third day in a row.

### Late Morning

At work, Leo chats with his coworker, Mia, who talks about how she’s successfully developed a habit of journaling every evening. “I keep track of my habits in an app,” she says. Leo nods, thinking it sounds useful but worries it might be too much effort.

### Lunch

Over lunch, Leo remembers he wanted to cut back on caffeine. “How many cups of coffee have I had this week?” he wonders, trying to count them in his head. He realizes he doesn’t have a clear way to monitor his progress.

### Afternoon

While scrolling through social media, Leo sees a post about a fitness challenge. “I should start exercising regularly again,” he thinks. He feels motivated for a moment but quickly loses track of what steps to take first.

### Evening

As Leo winds down for the day, he reflects on his goals: meditating, cutting back on coffee, and exercising regularly. “If I had a way to log my habits and track progress, I could stay motivated,” he resolves, determined to create better routines.

## Business Requirement:

Create an app that would enable Leo to:
* Track coffee consumption
* Set reminders
* Log activities.

In my opinion, Leo doesn't need an app, he needs a partner. Someone to work out with. Someone to have lunch with. Keep his coffee drinking in check. Maybe meditate together at lunch. A partner would provide much more motivation, and guilt, than an app. Let's build an app anyway.

## Use Cases:

* **UC1**: Track coffee consumption (**High**)
* * Counts the number of coffees purchased and reports that number plus how much was spent.
* * [FR1 Set coffee price](https://github.com/wfalby4257/CS690-Project-Leo-Day/issues/1)
* * [FR2 Buy a Coffee](https://github.com/wfalby4257/CS690-Project-Leo-Day/issues/2)
* * [FR3 Return coffee count](https://github.com/wfalby4257/CS690-Project-Leo-Day/issues/3)
* * [FR4 Buy more than one coffee](https://github.com/wfalby4257/CS690-Project-Leo-Day/issues/4)
* * [FR5 Add date to coffee info](https://github.com/wfalby4257/CS690-Project-Leo-Day/issues/5)
* * [FR6 Support on-line payments](https://github.com/wfalby4257/CS690-Project-Leo-Day/issues/9)
* * [NFR1 Clear reporting](https://github.com/wfalby4257/CS690-Project-Leo-Day/issues/16)
* * [NFR2 Easy to use UI](https://github.com/wfalby4257/CS690-Project-Leo-Day/issues/17)
* **UC2**: Set Reminders (**High**)
* * Set date and time reminder should trigger. May have a note with the reminder. List outstanding reminders.
* * [FR1 Set date and time](https://github.com/wfalby4257/CS690-Project-Leo-Day/issues/6)
* * [FR2 Add recurrence count](https://github.com/wfalby4257/CS690-Project-Leo-Day/issues/7)
* * [FR3 Add note](https://github.com/wfalby4257/CS690-Project-Leo-Day/issues/8)
* * [NFR2 Easy to use UI](https://github.com/wfalby4257/CS690-Project-Leo-Day/issues/17)
* **UC3**: Log activity. (**High**)
* * Add notes about activities. List notes.
* * [FR1 Add note](https://github.com/wfalby4257/CS690-Project-Leo-Day/issues/10)
* * [FR2 Max character count](https://github.com/wfalby4257/CS690-Project-Leo-Day/issues/11)
* * [NFR2 Easy to use UI](https://github.com/wfalby4257/CS690-Project-Leo-Day/issues/17)
* **UC4**: Perform various app housekeeping (**Low**)
* * Set base coffee price. Clear coffee consumption, reminder and log files.
* * [FR1 Set base price](https://github.com/wfalby4257/CS690-Project-Leo-Day/issues/12)
* * [FR2 List reminders](https://github.com/wfalby4257/CS690-Project-Leo-Day/issues/13)
* * [FR3 List activity notes](https://github.com/wfalby4257/CS690-Project-Leo-Day/issues/13)
* * [FR4 Delete files](https://github.com/wfalby4257/CS690-Project-Leo-Day/issues/15)
* * [NFR1 Clear reporting](https://github.com/wfalby4257/CS690-Project-Leo-Day/issues/16)
* * [NFR2 Easy to use UI](https://github.com/wfalby4257/CS690-Project-Leo-Day/issues/17)

## Constraints

* Use .Net version 8 for development.
* The UI is a console project.

## Discussion Points

There is the idea that a UI that forces a user to log on to an application provides some type of data security. That's a stretch. If a user has access to the device, then they have access to the files on that device. Of course, if the operating environment demands that each user logs on to the device, then there likely will be restrictions on what data can be accessed by a particular user. But that has nothing to do with logging on to an application. That's why I did not include a log on in my application. I'm assuming that Leo is using his own device and not a public computer to run this application.

Another question that comes to mind is: How will you decide if the completed project satisfies the business requirement? If the requirement statement views the problem from too high a level, is purposely vague, then the decision is made more difficult. If the statement is detailed and specific, the decision is much easier to make. Of course, that speaks to who creates the requirement, who manages the project and who makes the final decision.

I do think this would make a good app for a mobile device. It would be available to Leo at all times. People who use mobile phones have them close at hand at all times. That's why I included a requirement to access on-line payment system data.
