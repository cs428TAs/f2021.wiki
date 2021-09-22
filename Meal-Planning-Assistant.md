# Git Respositories

- [meal-planning-assistant-api](https://github.com/Chris4942/meal-planning-assistant-api)
- TODO: front-end

# Inspiration

My wife meal plans each week before going to the grocery store. She has a list of recipes that she keeps in a directory on her computer that she chooses from; however, this can easily become a tedious task.

# Description

The Meal Planning Assistant aims to automate the process and the allow for tweaks to the recipe. It would in and end product require a dB, an API and a frontend, but I think for this project, only a DB and an API would be necessary and instead of setting up actual network calls, we could just connect it to a terminal.

## Features:
- A database of recipes
    - recipes can be tagged with attributes (ev. "Ovenless", "Gluten Free", "Under 30 minutes", "One-pot" etc.)
- A randomizer can be used to plan recipes for the week with certain constraints (eg. It's summertime and hot, so all recipes must be "Ovenless" or we're having our Vegan friend over on Tuesday for dinner, so Dinner on Tuesday needs to be "Vegan")

# Technologies
Flexible, but I think using Kotlin (or Java) for the API and a MYSQL DB would be good.
_Note: I think Mongo would be better for the DB, but I've never used it before. If someone else knows how to use Mongo, then that sounds great._

# Tasks _(this will likely change as we work, but this is a place to start)_

**I tiered the list such that high level tasks should be done before lower level tasks**
- Plan the MVP (minimum viable product)
    - determine the features we're providing 
    - Architecture / language / technology planned
    - distribution of tasks 
- Create a Database Schema
    - implement Database
        - Method to add recipes
        - Methods to retrieve recipes according to feature (not sure exactly what the signature will look like on this one yet)
- Decide how user will interact with System
    - Adding recipe
    - Input meal plan criteria
- Decide how randomizer will interact with database and with user
    - Implement Meal Randomizer

# Team Members

* Antonius Tolman
* Christopher West
* Corey Devenport
* Jacob West
* Megan Thornton
* Reagan Weston
* Sarah Benson
