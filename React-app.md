Create a small React web application that meets the following requirements:

* The application has three pages:
  * An unauthenticated Login page where a user can enter their username and password
  * An authenticated Home page which is only accessible to logged in users
  * An authenticated My Account page which is only accessible to logged in users
* The Login page form should be vertically and horizontally centered within the page, and should be about 60% of the width of the viewport.
* Entering a username/password combination of me/letmein should successfully authenticate the user
* The application should remember that the user has successfully logged in once they enter the correct username/password combination
* The application should keep track of each time the user successfully logs in or logs out.
* When attempting to go directly to the Home or My Account pages when not authenticated, the application should force the user to successfully authenticate first. Once the user has successfully authenticated, the app should remember the page the user was trying to go to, and automatically bring them to that page.
* The Home page displays a "Welcome Home!" message
* The My Account page displays the list of all login/logout events and their associated timestamps for the logged in user.
* The My Account page displays a "Clear History" button. When clicked, it clears the user's login/logout history events.
* The My Account page displays a "Logout" button. When clicked, the button should log the user out.
* The Home and My Account pages should have the same header and footer.
* The header should display a menu with links to the Home and My Account pages
* The footer should display the current date & time
* All pages should be responsive, and display appropriately when viewed on mobile devices.
* All pages/components should include tests
* Be creative with the UI/UX! Show us your design skills.

It should not take you more than an hour or two to complete the exercise, so please do not spend more than that on the exercise. When your solution is ready for us to review, send an email with a zip file containing your solution to jobs@merryfield.com with the subject line "React coding exercise" and be sure to include your name in the email as well. All submissions should include clear instructions on how to build/run your app, and how to run the tests.

We will be looking for the following in all submissions:
- State management
- Use of components
- UX/UI design
- Testing