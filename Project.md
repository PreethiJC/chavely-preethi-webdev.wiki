## Project Description
The aim of this project is to create a social cataloging application designed to help users to catalog books that are of interest to them. The user should be able to share the catalogs with their friends and can view, comment, review, and like the shared catalogs. 

The website will act the user’s personal digital library, where they can add, rate, and review the books they are reading or have completed reading. They can also view the current reading list of their friends and favorite authors. They can also participate in discussions and get suggestions for future readings based on their chosen genre of books. However, anonymous users can only view the public bookshelves of the registered users and read the discussions. In order to access the site’s offerings, one must login. 

## Problem Statement
Provide a platform where readers and authors can interact with one another; rate, review, and suggest books; and expand their reading base by suggesting books to read in their chosen genre.

## Proposed Solution
A user can register or login using their email. Once logged in, the user can create, update, or delete their bookshelves. They can choose to make their bookshelves public or private or share among select friends registered on the website.  They can rate and review the books that they have read. They can also participate in discussions with other readers or their favourite authors. They can also choose the genre that they are interested in so that they can get suggestions for the next book to be read.

## Potential Domain Objects
1. Bookshelves
2. Discussion board
3. Book suggestions

## Potential Human Users
1. Admin user
2. Anonymous user
3. Reader
4. Author

## User Goals
### Admin user
1. CRUD readers and authors
2. CRUD bookshelves of any user
3. CRUD discussion topics/threads
4. CRUD book reviews
### Anonymous user
1. Browse bookshelves
2. Read reviews of a book
3. Read discussions
### Reader
1. CRUD bookshelves
2. Participate in discussions with readers or authors
3. Rate and review the books read
### Author
1. CRUD bookshelves
2. Promote new releases
3. Participate in discussions with readers

## User Relations
### Admin user
1. CRUD readers and authors
2. Monitor user discussions
### Anonymous user
1. Browse bookshelves created by registered users
2. Read the book reviews posted by registered users
### Reader
1. Share bookshelves with other readers
2. Participate in discussions with other readers and authors
### Author
1. Participate in discussions or interviews with other readers
2. Share blurbs of new books to the target audience

## User Relations with Domain Objects 
### Admin user
1. CRUD bookshelves
2. CRUD discussion board
### Anonymous user
1. Browse bookshelves
2. Browse discussion board
### Reader
1. CRUD bookshelves
2. Suggest books for friend on the website or get suggestions based on chosen genre
### Author
1. CRUD bookshelves
2. Create discussion boards

## Domain Object Relations
### Bookshelves
1. Provide a genre for book suggestions
2. Link a book in bookshelf with its review in the discussion board 
### Discussion board
1. Start a discussion based on suggested books
2. Comment on a shared bookshelf
### Book suggestions
1. Get book suggestions based on genre of the books in bookshelf 
2. Suggest books on Discussion board






