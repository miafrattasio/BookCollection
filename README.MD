
---

# Book Collection

Glitch Link: https://a3-miafrattasio1.glitch.me/index.html
Local Host link: http://localhost:3000/index.html 

### Summary: 

The goal of this application is to provide users with a place to keep track of their book information, along with if it has been read, and what the rating on a scale of 1-5 is. When a user opens the site, they are prompted to put in a username and password on the index.html page. To make things simple, if a user is not registered, this will register and log them in. If they are registered, this will simply log them in. 

Once logged in/registered, the user is brought to the collection.html page, their book collection. Each username has their own book collection. One this page, a user can type in a book title, author, and genre, as well as give it a rating. Once the submit button is hit, this will add the book to their collection below. If a rating was given, the book with say "Read", but if not, it will say "Not Read". 

A user is able to delete a book entry, as well as update the rating, which will update the read status as well. On this page, a user is able to see their username, and given the option of signing out, which brings them back to the login page.  

### Authentication and Styling:

I chose the localStorage strategy for authentication and Tailwind CSS for styling. I chose to use yellows and browns for the color scheme, as it gives a cozy "bookstore" vibe. I also designed the main box in the main Book Collection page to resemble a page in a book. 

### Picture of main page:
As you can see, The 100 was given a rating, and therefore was automated to say Read for the status, however Dune was not given a rating, and therefore says Not Read.

![Screenshot 2025-02-10 174644](https://github.com/user-attachments/assets/a4e1021a-a04d-4e79-91eb-59acd75d8243)


## Design

### Pictures for Desktop Lighthouse Test:
![Screenshot 2025-02-10 134313](https://github.com/user-attachments/assets/03409817-36f5-4a34-8568-72135a2a64f2)

![Screenshot 2025-02-10 162632](https://github.com/user-attachments/assets/f23fba5f-baa7-4c91-997d-4b004367680f)


