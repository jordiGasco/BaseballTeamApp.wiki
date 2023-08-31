### Player Class

**Overview:** The `Player` class represents a baseball player and provides methods for managing player profiles and statistics.

#### Adding a Player

To add a new player to the database, you can use the `addPlayer` method. It will prompt the user to input the following information:

-   First Name
-   Last Name
-   Age
-   Height (between 0.01 and 3.00 meters)
-   Weight

The player's position will also be selected, which can be one of the following:

-   Infield
-   Outfield
-   Pitcher

#### Updating a Player

To update an existing player's information, use the `updatePlayer` method. It will first display a list of all stored players and ask you to choose the ID of the player you want to update. Then, you'll be required to enter new data for the following fields:

-   First Name
-   Last Name
-   Age
-   Height
-   Weight
-   Position

#### Deleting a Player

Deleting a player is possible through the `deletePlayer` method. It presents a list of all stored players and asks you to choose the ID of the player to be removed from the database.

#### Listing All Players

To see a list of all currently stored players, use the `listPlayers` method. This will display the details of each player, including their name, age, height, weight, and position.