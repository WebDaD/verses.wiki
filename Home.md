# myVerses
A Small Websolution to display the most loved verses of an user

It is based on a Database and php-scripts. Design is Material Lite.

## Structure

## Database

The Database consists of 3 tables:
- user
- user_verses
- translations
- count


### user
Has the User Information 
 
| Fieldname   | Type               | description                        |
|-------------|--------------------|------------------------------------|
| id          | INT auto_increment | ID of the User                     |
| login       | VARCHAR(50)        | Login of User                      |
| email       | VARCHAR(255)       | E-Mail of User                     |
| vorname     | VARCHAR(255)       | Vorname of User                    |
| name        | VARCHAR(255)       | Name of the User                   |
| color       | VARCHAR(6)         | HEX-Color for some design thingies |
| translation | INT(11)            | ID of translation to Use           |


### user_verses
Has the Verses for the User

### translations
Has the avaiable Translations of the Bible

### count
Has all Books of the Bible with chapters and number of Verses in it


## Website

### Visitor

### Login

### Add Verse

### Stats

### Biblestats