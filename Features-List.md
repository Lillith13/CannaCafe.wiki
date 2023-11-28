## User (signup, login, logout)

- [ ] Create an account (signUp)
- [ ] Log in and log out functionality
- [ ] Delete account capability (in profile)
- [ ] Edit account capability (in profile)
- [ ] Employee accounts & hours tracking
	* Employee accounts are only able to be created by management
- [ ] When redirected to login from a link that requires a user to be logged in a message will also be sent with that redirect that informs them that if they wish to do that thing they must either log in or create an account first


## Shopping cart

- [ ] Add items
- [ ] Remove items
- [ ] Edit quantity
- [ ] Must be logged in
- [ ] Ordering foods & items hit 2 different cart types
	* Ordering items goes to the standard shopping cart
	* Ordering food items acts more like grub-hub (delivery & pickup options)


## Wishlist

- [ ] Created on sign up
- [ ] Add items
- [ ] Remove items
- [ ] Deleted on account deletion
- [ ] Can only add non-edible items to the wishlist


## Favorites

- [ ] Created on sign up
- [ ] Add dishes
- [ ] Remove dishes
- [ ] Deleted on account deletion
- [ ] Can only add food/menu items


## User profile

- [ ] Add a profile image
- [ ] Edit account details
- [ ] Delete account (button)
- [ ] Can view other people's profiles
- [ ] Quick access to all of the reviews you've left (with the ability to delete or edit them)


## Products (all displayed)

- [ ] Not signed in, items display limited to non-age-restricted items only
- [ ] Age-restricted items viewable when logged in (must be 21 or older to sign up in the first place)
- [ ] Managers can create new products/food items
- [ ] Managers can edit products/food items
- [ ] Managers can delete products/food items


## Product Details

- [ ] Cannot navigate to age-restricted product details pages without logging in
- [ ] Can view all product images, product reviews, add item to cart, etc


## Search & Pagination

- [ ] Search bar that searches for items based on keywords or tags
- [ ] Pagination to limit items listed on all products page


## Reviews
- [ ] Create, edit, and delete posted reviews
- [ ] View reviews on profile & on product details page


## Complaints
- [ ] Create, edit, and delete complaints submitted
- [ ] Readable only by the user who created the complaint and the management staff associated with the location the complaint is for


## Accessibility based on Logged-in Status

### Not Logged In Accessible:

- Products (age-restricted)
- Product details (age-restricted)
	- Reviews (read-only)
- Login/Signup


### Login Required:

- Products (unrestricted)
- Product details (unrestricted)
	- Reviews (full CRUD)
- Logout
* Shopping Cart (non-edible items)
	* Starred because I may allow for guest checkout (guest checkout will not track orders)
- Delivery/Pickup Orders (edible/foodstuffs)
- Wishlist (non-edible items)
- Favorites (edible/foodstuffs)
- Complaint forms
	- Form to submit a complaint to be handled by the location you ordered from to respond and potentially resolve


### Employee and Above Only Accessible:

- Time clock (clock in and out)
- Customer orders
	- Only viewable when on the clock
	- Only viewable for food orders if the order is placed is at your location
	- Only viewable for item orders if product shipping employee
- Pay stubs (past, present, and est. future)
	- Based on hours & per hour pay


### Management and Above Only Accessible:

- Time clock adjustments
- Customer order help requests from other locations
	- Shipping location requests for stock to be sent
		* For if the shipping facility doesn't have that item in stock but a store does
- Customer complaint forms
	- Ability to respond/resolve to those customer complaints
- Create an employee account
	- Backend handles the cases where the employee already has a member account replacing member discounts for employee discounts and adding access to employee-only links
