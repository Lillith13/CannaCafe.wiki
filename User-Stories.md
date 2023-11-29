## Users

### Sign Up

- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
- When I'm on the /signup page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form. 
         - So that I can seamlessly access the site's functionality
- When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password). 
         - So that I can try again without needing to refill forms I entered valid data into.
- As a logged-in user with the role of Manager, I want to be able to create a new account for a new employee

### Log in

- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
- When I'm on the /login page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form. 
         - So that I can seamlessly access the site's functionality
- When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password). 
         - So that I can try again without needing to refill forms I entered valid data into.

### Demo User

- As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
- When I'm on either the /signup or /login pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user. 
         - So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

- As a logged-in user, I want to log out via an easy-to-find log-out button on the navigation bar.
- While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets. 
         - So that I can easily log out to keep my information secure.


## Profile

### View

- As a logged-in user, I want to be able to view my own profile as well as other user's profiles
- While viewing my own profile:
    * I can access my wishlist
    * I can access my favorites
    * I can access all the reviews I have posted
    * I can access my past product orders
    * I can access my past delivery/pick-up menu orders
- While viewing my profile as an Employee:
    * I have access to clock in & out
    * I can view my past pay stubs
    * I can view my current timesheet
    * I can view my schedule
- While viewing my profile as a Manager:
    * I can view all of my employees with links to their profiles

### Update

- As a logged-in user, I want to be able to edit my profile & user details
- As a logged-in user with the role of Manager, I want to be able to adjust timesheets for my employees

### Delete

- As a logged-in user, I want to be able to delete my account
- As a logged-in user with the role of Manager, I want to be able to delete an employee account if an employee quits or is fired
    * When doing so I would like to have the option to revert them to a basic member account if the employee requests it
         - So the employee doesn't lose their access to use the site as a member entirely if they don't want to

## Shopping Cart

### View

- As a logged-in or guest user, I want to be able to easily access my shopping cart to view what items I have added to it

### Update

- As a logged-in or guest user, I want to be able to add items to my cart
- When viewing my shopping cart:
    * I can increase or decrease the quantity of an item in my cart
    * I can remove an item from my cart entirely

## Wishlist

### View

- As a logged-in user I would like to be able to view a list of all items I have added to my wishlist
- While viewing my wishlist:
    * I can see the product image, the description of the item, the item's price, and the quantity in stock
    * I can quickly access the product's details page via a link or button via a link or button

### Update

- As a logged-in user I would like to be able to add and remove items from my wishlist
    * I would like for the ability to add items to my wishlist to be available to me on the products page, product details page, and from within my wishlist
    * I would like for the ability to remove items from my wishlist to be available to me on the products page, product details page, and from within my wishlist

## Favorites

### View

- As a logged-in user I would like to be able to view a list of all menu items I have added to my favorites
- While viewing my favorites:
    * I can see the menu item preview image, the description of the dish, and the dish's price
    * I can quickly access the menu item's details page

### Update

- As a logged-in user I would like to be able to add and remove menu items from my favorites
    * I would like for the ability to add menu items to my favorites to be available to me on the menu page, menu items details page, and from within my favorites
    * I would like for the ability to remove menu items from my favorites to be available to me on the menu page, menu items details page, and from within my favorites

## Products

### Create

- As a logged-in user with the role of Manager, I want to be able to add items to the listed available products
- As a logged-in user with the role of Manager, I want to be able to add items to the menu

### View

- As a logged-in user, I want to be able to easily tell which items are age-restricted and which aren't
- While viewing all the products available:
    * I can easily access shippable products to view
    * I can easily access menu items to place delivery or pick-up orders

### Update

- As a logged-in user with the role of Manager, I want to be able to edit products
- As a logged-in user with the role of Manager, I want to be able to edit menu items

### Delete

- As a logged-in user with the role of Manager, I want to be able to delete products
- As a logged-in user with the role of Manager, I want to be able to delete menu items

## Reviews

### Create

- As a logged-in user, I want to be able to leave a review on products and menu items
- When I'm on the details page for a product or menu item:
    * I can write a review and give it a star rating
         - So I can share my opinions on those products and menu items with others viewing and the staff

### View

- As a logged-in or logged-out user, I want to be able to easily access reviews on all products and menu items from the details page of the product or menu item
- When I'm on a product or menu item's details page:
    * I can view 5 of the most recent reviews
    * I can easily navigate to a page that will display ALL of the product or menu item's reviews sorted from most to least recent

### Update

- As a logged-in user, while I'm viewing a product or menu item's details page:
    * I can edit my own review

### Delete

- As a logged-in user, while I'm viewing a product or menu item's details page:
    * I can delete my own review

## Complaints

### Create

- As a logged-in user, I want to be able to submit any complaints I may have directly to management to be handled

### View

- As a logged-in user, I want to be able to view all the complaints I have submitted
- While viewing my complaints:
    * I can see whether or not they are being addressed
    * I can see any responses from management regarding my complaint
    * I can see when the complaint was submitted
    * I can see when the complaint was resolved
- As a logged-in user with the role of Manager, I want to be able to view all complaints filed for my store's location
    * So I can respond and resolve them

### Update

- As a logged-in user, I want to be able to edit my complaint
    * So in the case I made some typos or got some information incorrect I can change it
- As a Manager, I don't want customers to be able to edit their complaints after they have been responded to.
    * Rather I would like for the user who filed the complaint to have the ability to comment to add information until the complaint is marked as resolved

### Delete

- As a logged-in user, I want to be able to delete my complaint
    * So in the case I was mistaken and realize the complaint is unjust I can remove it


