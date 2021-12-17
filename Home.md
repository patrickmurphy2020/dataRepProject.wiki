Welcome to the dataRepProject wiki!
This app allows the user to enter the title of a game, the year it was released,the consoles its on, some art of the game and a rating of the game. This data is then sent to a mongo gb database. The user can then have these displayed and make changes or even delete it. All of these changes are also reflected on the mongodb database aswell.

To create a new game you go to the navigation bar and click on "Add Game to list" here you can enter the title,year,image,console and rating. Clicking the button will send the information to the database

To display the list of games you click on "List of games" and all the data in the database will be displated. There are two buttons underneath each entry a red button titled "delete" and blue one called "edit". If you click on delete that game will be removed from the collection and the page will refresh, if you click on edit you can now change details about the game and these changes will be reflected on the database.

Clicking "Home" on the navbar will bring you to the home page of the app

The url "http://localhost:4000/list" will display a list of the data in its raw form. "http://localhost:4000/list/:id" where the :id is an id of one of the entries will display just that game. "http://localhost:4000/count" will tell you how many entries there are in the database.