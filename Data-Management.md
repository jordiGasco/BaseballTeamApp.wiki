### Data Management

**Overview:** The data management functions allow you to save and load data related to players and their statistics. This ensures that your app can store and retrieve data even after it's closed and reopened.

#### Save Data

The `save` function is used to save all player and statistic data to a file, ensuring that it can be retrieved later. Here's how it works:

-   When you invoke the `save` function, it takes all the player and statistic data and writes it to a file named "players.json."
    
-   If the operation is successful, it will display "Save Successful."
    
-   In case of an error during the saving process, it will display an error message.
    

#### Load Data

The `load` function allows you to load previously saved player and statistic data.