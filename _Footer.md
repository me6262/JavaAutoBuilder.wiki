## Setting Up Your Robot Project

currently, this program just outputs a json file that you can parse in any way you'd like. it is intended to be used to assemble lists of predefined commands and commandgroups, and edit their set their constructor parameters. They should then be parsed on startup so that they can be executed in auto.

At the moment I have no plans to make a library for this. However, this may change.

### Project Structure

the program assumes you are using the default folder structure of an frc command-based java project.
the json file will be placed in the deploy directory