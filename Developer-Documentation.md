# Developer Documentation

This document describes the steps you need to perform and the tools you need to install in order to make changes to the application.

## SDK and Tools

You need to install a supported version of .Net and an appropriate version of git.

Download .Net from here: `https://dotnet.microsoft.com/en-us/download/dotnet`

Download git from here: `https://git-scm.com/downloads`

## Clone the environment

Run the following command to clone the git environment.

`https://github.com/wfalby4257/CS690-Project-Leo-Day.wiki.git`

## Testing

Go into the project folder.

`cd KoffeeKountProject`

Run the test command.

`dotnet test`

If the tests pass, then your development environment is correctly setup.

## Running the application

Go into the project folder.

`cd KoffeeKountProject`

Go into the application folder.

`cd KoffeeKount`

Issue the following command.

`dotnet run`

## Development How-To

* Create a branch.
* Make changes.
* Create tests for changes - all must pass.
* Perform regression testing - all must pass.
* Commit/push branch.
* Create pull request.

## Create a release

This may be performed by a release engineering team. They may have their own procedures to create a release. 

Go into the solution directory.

`cd KoffeeKountProject`

Issue the following comand.

`dotnet publish`

Run the zip command to compress all the files in the directory.

`zip -r KoffeeKount.zip *`

Create a release in Github with updated version information and release notes. 