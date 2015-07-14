# myVerses
A Small Websolution to display the most loved verses of an user

It is based on a Database and php-scripts. Design is Material Lite.

## How it works
The user logs in and selects a translation of the bible.  
He can than add verses by using a simple dropdown combo (book,chapter,verse) with a preview of the verse.  
The Verse-Texts are pulled from bible-server.com

## Database

The Database consists of 7 tables:
- user
- user_clicks
- user_verses
- translations
- books
- books_names
- books_chapters


### user
Has the User Information  

| Fieldname   | Type               | description                        |
|-------------|--------------------|------------------------------------|
| id          | INT auto_increment | ID of the User                     |
| login       | VARCHAR(50)        | Login of User                      |
| email       | VARCHAR(255)       | E-Mail of User                     |
| oassword    | VARCHAR(255)       | md5/salt pwd of user               |
| vorname     | VARCHAR(255)       | Vorname of User                    |
| name        | VARCHAR(255)       | Name of the User                   |
| color       | VARCHAR(6)         | HEX-Color for some design thingies |
| translation | INT(11)            | ID of translation to Use           |

### user_clicks
How often has a profile been clicked?  

| Fieldname   | Type               | description                        |
|-------------|--------------------|------------------------------------|
| id          | INT auto_increment | ID of the click                     |
| user_id | INT | id of user |
| timestamp_ | TIMESTAMP | time of click

### user_verses
Has the Verses for the User

| Fieldname   | Type               | description                        |
|-------------|--------------------|------------------------------------|
| id          | INT auto_increment | ID of the combination              |
| user_id     | INT 			   | ID of the User			            |
| verse_bc_id       | INT	   | ID of the book and chapter 	            |
| verse_number | INT | Number of the verse |

### translations
Has the avaiable Translations of the Bible

| Fieldname   | Type               | description                        |
|-------------|--------------------|------------------------------------|
| id          | INT auto_increment | ID of the translation           |
| lang  | VARCHAR(255) | Name of Language (native)|
| name | VARCHAR(255) | Name of the translation (native) |
| name_key | VARCHAR(3) | Key of the translation |
| kang_key | VARCHAR(2) | Key of the language|

### books
Has all Books of the Bible with number of chapters 

| Fieldname   | Type               | description                        |
|-------------|--------------------|------------------------------------|
| id          | INT auto_increment | ID of the book               |
| chapter | INT | Number of Chapters |

### books_names
Has Names of the Books per Language

| Fieldname   | Type               | description                        |
|-------------|--------------------|------------------------------------|
| id          | INT auto_increment | ID of the combination              |
| book_id     | INT 			   | ID of the Book			            |
| lang_key       | VARCHAR(2)	   | ID of the language 	            |
| name | VARCHAR(255) | Name of the book|

### books_chapters
Number of verses in book chapters

| Fieldname   | Type               | description                        |
|-------------|--------------------|------------------------------------|
| id          | INT auto_increment | ID of the information               |
| book_id | INT |ID of Book |
| chapter_number | INT | number of chapters |
| verses | INT | number of verses

## Website
The Website is designed using MDL (http://googledevelopers.blogspot.de/2015/07/this-is-material-lite.html)

On the index, it shows:
- Login-Button
-  Cards with Links to most clicked Users
-  Link to Stats
-  Link to BibleStats
-  Impressum

### Visitor
Show Verses of one User.  
Call with `URL/[LOGIN]` OR `URL/[USER_ID]`  
Shows Cards with Verses and all Links from index

### Cards
Either Profiles or Verses.  
Consist of
- title (user login or verse code)
- verse-content (text) OR number of verses
- share-buttons

### Login
Simple Login-Form as Dialog. On Success redirect to my verses

### Settings
Simple Form as Dialog. Allows to change settings in table users

### Add Verse
Simple Form as Dialog.  
Has:  
- Dropdown Book
- Dropdown Chapter (content loaded by selecting book)
- Dropdown Verse (content loaded by selecting chapter)
- Save Button
- Cancel Button

### Stats
Show some stats of the content, like:  
- most clicked profiles
- most cited book
- most cited verse
- ...

### Biblestats
Uses the tables about the bible and show some graphics, like:  
- Barchart of chapters in book
- ...