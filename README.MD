
---

# Book Collection

Glitch Link: https://a3-miafrattasio1.glitch.me/index.html
Local Host link: http://localhost:3000/index.html 

### Summary: 

The goal of this application is to provide users with a place to keep track of their book information, along with if it has been read, and what the rating on a scale of 1-5 is. When a user opens the site, they are prompted to put in a username and password on the index.html page. To make things simple, if a user is not registered, this will register and log them in. If they are registered, this will simply log them in. 

Once logged in/registered, the user is brought to the collection.html page, their book collection. Each username has their own book collection. One this page, a user can type in a book title, author, and genre, as well as give it a rating. Once the submit button is hit, this will add the book to their collection below. If a rating was given, the book with say "Read", but if not, it will say "Not Read". 

A user is able to delete a book entry, as well as update the rating, which will update the read status as well. On this page, a user is able to see their username, and given the option of signing out, which brings them back to the login page.  

### Challenges:

I had a few challenges when making this website, mostly with the backend. I struggled to learn how to use MongoDB and connect the databases correctly. I also struggled with connecting books and users together, so that each user only saw their own books. Lastly, I struggled with imlpementing the log in and log out functions. I mostly did frontend programming in my software engineering course. 

### Authentication and Styling:

I chose the localStorage strategy for authentication for two reasons: 1, it was something I had never tried before, and 2, it was suggested to be simple by Professor Wong. I chose to use Tailwind CSS for styling. I had never used it before, and wanted to get practice as my project group chose to use it for our upcoming project. I chose to use yellows and browns for the color scheme, as it gives a cozy "bookstore" vibe. I also designed the main box in the main Book Collection page to resemble a page in a book. Overall, I learned a lot in this project, and the next big steps would be to create a feature where you can see other users, and their book lists, and seperating the login and registering.

### Picture of main page:
As you can see, The 100 was given a rating, and therefore was automated to say Read for the status, however Dune was not given a rating, and therefore says Not Read.

![Screenshot 2025-02-10 174644](https://github.com/user-attachments/assets/a4e1021a-a04d-4e79-91eb-59acd75d8243)


## Design/Evaluation Achievements
-- **Design Achievement 1**: I designed the webpage to have 100 on each of the Google Lighthouse tests. This process took a while, as my code originally had low Performance and Best Practices score. Working on these two categories was very beneficial because I tend to write code to make it work, without thinking of the efficiency. I learned a lot by working on this achievment! I tested on both the login page and the book collection page. (5pts)

### Pictures for Desktop Lighthouse Test:
![Screenshot 2025-02-10 134313](https://github.com/user-attachments/assets/03409817-36f5-4a34-8568-72135a2a64f2)

![Screenshot 2025-02-10 162632](https://github.com/user-attachments/assets/f23fba5f-baa7-4c91-997d-4b004367680f)


- **Design Achievement 2**: I designed the webpage to be accessible on a mobile device as well. I edited the code so that each category on Google Lighthouse was at least a 90. This process took time, as even though my desktop passed the tests, the Performance and Accessibility tests were much lower. I originally only designed the page for desktop. I tested on both the login page and the book collection page. I also sent friends and family the glitch link, and had them test the usability of the page on a mobile phone. I created this achievment myself, and believe it should be worth 5 points.

### Pictures for Mobile Lighthouse Test:
![Screenshot 2025-02-10 222928](https://github.com/user-attachments/assets/3a1eb7a5-e40c-4cb3-9cd0-8d03a64db009)


![Screenshot 2025-02-10 190926](https://github.com/user-attachments/assets/ecf41e43-a361-4a2c-b8af-30638fda2dc6)
