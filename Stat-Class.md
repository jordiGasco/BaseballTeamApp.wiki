### Stat Class

**Overview:** The `Stat` class represents statistics for a baseball player, including data such as hits, at-bats, doubles, triples, home runs, strikeouts, walks, and runs.

#### Adding a Stat

To add new statistics for a player, you can use the `addStat` method. It will prompt the user to input data for the following fields:

-   Hits
-   Number at Bat (Veces al bate)
-   Doubles
-   Triples
-   Home Runs
-   Strikeouts
-   Walks
-   Runs

These statistics will be associated with the player.

#### Updating a Stat

Updating player statistics can be done using the `updateStat` method. It will first display a list of all stored players and ask you to choose the ID of the player for whom you want to update statistics. Then, you'll be required to enter new data for the following fields:

-   Hits
-   Number at Bat
-   Doubles
-   Triples
-   Home Runs
-   Strikeouts
-   Walks
-   Runs

#### Deleting a Stat

Deleting player statistics is possible through the `deleteStat` method. It presents a list of all stored players and asks you to choose the ID of the player whose statistics you want to delete.

#### Listing All Stats

To see a list of all player statistics currently stored, use the `listStats` method. This will display the details of each player's statistics, including hits, at-bats, doubles, triples, home runs, strikeouts, walks, and runs.

#### Method Usage

-   `addStat(stat: Stat)`: Prompts the user to input player statistics and associates them with the player.
    
-   `updateStat(playerId: Int, updatedStat: Stat)`: Allows the user to select a player to update statistics for and provides prompts for new statistics.
    
-   `deleteStat(playerId: Int)`: Permits the user to select a player to delete statistics for.
    
-   `listStats()`: Lists all currently stored player statistics.