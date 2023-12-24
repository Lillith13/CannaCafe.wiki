# Base URL: '/api/auth'

## Authenticate User

* **Endpoint:** 'GET /'
* **Description:** Retrieves the authenticated user's information.
* **Authentication:** Requires user authentication.
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "id": 1,
     "firstName": "John",
     "lastName": "Doe",
     "username": "john_doe",
     "email": "john@example.com",
     "role": "Member",
     "payRate": 0.00,
     "profileImage": "https://example.com/profile-image.jpg"
   }
   ```
  * Unauthorized (401 Unauthorized):
   ```sql
   {
     "errors": ["Unauthorized"]
   }
   ```

## User Login

* **Endpoint:** 'POST /login'
* **Description:** Authenticates a user and returns user information.
* **Authentication:** Not required.
* **Request:**
  * Method: POST
  * Body:
   ```sql
   {
     "creds": "john_doe",
     "password": "password123",
     "csrf_token": "csrf_token_value"
   }
   ```
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "id": 1,
     "firstName": "John",
     "lastName": "Doe",
     "username": "john_doe",
     "email": "john@example.com",
     "role": "Member",
     "payRate": 0.00,
     "profileImage": "https://example.com/profile-image.jpg"
   }
   ```
  * Unauthorized (401 Unauthorized:
   ```sql
   {
     "errors": ["Invalid credentials"]
   }
   ```

## User Logout

* **Endpoint:** 'GET /logout'
* **Description:** Logs out the authenticated user.
* **Authentication:** Requires user authentication.
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "message": "Logout successful"
   }
   ```
  * Unauthorized (401 Unauthorized):
   ```sql
   {
     "errors": ["Unauthorized"]
   }
   ```

## User Signup

* **Endpoint:** 'POST /signup'
* **Description:** Registers a new user or updates an existing user's role and pay rate.
* **Authentication:** Not required.
* **Request:**
  * Method: POST
  * Body:
   ```sql
   {
     "firstName": "John",
     "lastName": "Doe",
     "birthday": "1990-01-01",
     "address": "123 Main St",
     "city": "Cityville",
     "state": "CA",
     "zipcode": "12345",
     "username": "john_doe",
     "email": "john@example.com",
     "phone": "123-456-7890",
     "password": "password123",
     "role": "Member",
     "profile_pic": FileObject, // Optional
     "csrf_token": "csrf_token_value"
   }
   ```
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "id": 2,
     "firstName": "John",
     "lastName": "Doe",
     "username": "john_doe",
     "email": "john@example.com",
     "role": "Member",
     "payRate": 0.00,
     "profileImage": "https://example.com/profile-image.jpg"
   }
   ```
  * Unauthorized (401 Unauthorized):
   ```sql
   {
     "errors": ["Validation error"]
   }
   ```

## Unauthorized Access

* **Endpoint:** 'GET /unauthorized'
* **Description:** Returns an unauthorized access error message.
* **Authentication:** Not required.
* **Response:**
  * Unauthorized (401 Unauthorized):
   ```sql
   {
     "errors": ["Unauthorized"]
   }
   ```

# Base URL: '/api/uesrs'

## Get All Employees

* **Endpoint:** 'GET /'
* **Description:** Retrieves a list of all employees categorized by roles (Employees, Managers, Owners).
* **Authentication:** Requires user authentication.
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "Employees": [employee1, employee2, ...],
     "Managers": [manager1, manager2, ...],
     "Owners": [owner1, owner2, ...]
   }
   ```
  * Unauthorized (401 Unauthorized):
   ```sql
   {
     "errors": ["Unauthorized"]
   }
   ```

## Get User by ID

* **Endpoint:** 'GET /<int:id>'
* **Description:** Retrieves the details of a specific user by ID.
* **Authentication:** Requires user authentication.
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "User": {
       "id": 1,
       "firstName": "John",
       "lastName": "Doe",
       "username": "john_doe",
       "email": "john@example.com",
       "role": "Member",
       "payRate": 0.00,
       "profileImage": "https://example.com/profile-image.jpg"
     }
   }
   ```
  * Unauthorized (401 Unauthorized):
   ```sql
   {
     "errors": ["Unauthorized"]
   }
   ```

## Delete User Account

* **Endpoint:** 'DELETE /<int:userId>'
* **Description:** Deletes the user account by user ID and logs the user out.
* **Authentication:** Requires user authentication.
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "message": "Account deleted successfully"
   }
   ```
  * Unauthorized (401 Unauthorized):
   ```sql
   {
     "errors": ["Unauthorized"]
   }
   ```

## Edit User Account

* **Endpoint:** 'PUT /<int:id>'
* **Description:** Edits the details of the user account.
* **Authentication:** Requires user authentication.
* **Request:**
  * Method: PUT
  * Body:
   ```sql
   {
     "firstName": "John",
     "lastName": "Doe",
     "address": "123 Main St",
     "city": "Cityville",
     "state": "CA",
     "zipcode": "12345",
     "phone": "123-456-7890",
     "profile_pic": FileObject, // Optional
     "oldpassword": "oldPassword",
     "newpassword": "newPassword",
     "role": "Member",
     "csrf_token": "csrf_token_value"
   }
   ```
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "id": 1,
     "firstName": "John",
     "lastName": "Doe",
     "username": "john_doe",
     "email": "john@example.com",
     "role": "Member",
     "payRate": 0.00,
     "profileImage": "https://example.com/profile-image.jpg"
   }
   ```
  * Unauthorized (401 Unauthorized):
   ```sql
   {
     "errors": ["Validation error"]
   }
   ```
  * Forbidden (403 Forbidden:
   ```sql
   {
     "errors": {"Not_Allowed": "You do not have permission to perform this action"}
   }
   ```

## Get User Reviews

* **Endpoint:** 'GET /reviews'
* **Description:** Retrieves all reviews submitted by the authenticated user.
* **Authentication:** Requires user authentication.
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "Reviews": [
       {
         "id": 1,
         "productId": 2,
         "review": "Great product!",
         "rating": 5,
         "createdAt": "2023-01-15",
         "updatedAt": "2023-01-16"
       },
       {
         "id": 2,
         "productId": 3,
         "review": "Excellent service!",
         "rating": 4,
         "createdAt": "2023-02-01",
         "updatedAt": "2023-02-02"
       }
     ]
   }
   ```
  * Success (200 Ok) - No Reviews:
   ```sql
   {
     "Reviews": null
   }
   ```
  * Unauthorized (401 Unauthorized):
   ```sql
   {
     "errors": ["Unauthorized"]
   }
   ```

# Base URL: '/api/categories'

## Get All Categories

* **Endpoint:** 'GET /'
* **Description:** Retrieves a list of all product categories.
* **Authentication:** Requires user authentication.
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "Categories": [category1, category2, ...]
   }
   ```
  * Age Restricted (404 NotFound):
   ```sql
   {
     "errors": {"Age_Restricted": "Product is age restricted, please log in or create an account to view"}
   }
   ```

## Filter Products by Category

* **Endpoint:** 'GET /<string:name>'
* **Description:** Retrieves a list of products belonging to a specific category.
* **Authentication:** Requires user authentication.
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "Category_Products": [product1, product2, ...]
   }
   ```
  * Age Restricted (404 NotFound):
   ```sql
   {
     "errors": {"Age_Restricted": "Product is age restricted, please log in or create an account to view"}
   }
   ```
  * Not Found (404 NotFound):
   ```sql
   {
     "errors": {"Category_Not_Found": "Category not found"}
   }
   ```

# Base URL: '/api/products'

## Get All Products

* **Endpoint:** 'GET /'
* **Description:** Retrieves a list of all products.
* **Authentication:** Requires user authentication.
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "Products": [product1, product2, ...]
   }
   ```
  * Unauthorized (401 Unauthorized):
   ```sql
   {
     "errors": ["Unauthorized"]
   }
   ```

## Get Products by Path

* **Endpoint:** 'GET /<string:path>'
* **Description:** Retrieves a list of products based on the specified path ("menu" or "shippable").
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "Products": [product1, product2, ...]
   }
   ```
  * Unauthorized (401 Unauthorized):
   ```sql
   {
     "errors": ["Unauthorized"]
   }
   ```

## Get Product by ID

* **Endpoint:** GET /<int:id>
* **Description:** Retrieves the details of a specific product by ID.
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "id": 1,
     "name": "Product Name",
     "description": "Product Description",
     "price": 29.99,
     "units_available": 50,
     "preview_image": "https://example.com/product-image.jpg",
     "preview_image_name": "product-image.jpg",
     "category": {
       "id": 1,
       "name": "Category Name",
       "age_restricted": false,
       "shippable": true
     }
   }
   ```
  * Not Found (404 NotFound):
   ```sql
   {
     "errors": {"Product": "Product doesn't exist"}
   }
   ```

## Get Product Reviews by ID

* **Endpoint:** 'GET /<int:id>/reviews'
* **Description:** Retrieves reviews associated with a specific product by ID.
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "Reviews": [
       {
         "id": 1,
         "productId": 1,
         "userId": 2,
         "review": "Great product!",
         "rating": 5,
         "createdAt": "2023-01-15",
         "updatedAt": "2023-01-16"
       },
       {
         "id": 2,
         "productId": 1,
         "userId": 3,
         "review": "Excellent service!",
         "rating": 4,
         "createdAt": "2023-02-01",
         "updatedAt": "2023-02-02"
       }
     ]
   }
   ```
  * No Reviews (200 Ok):
   ```sql
   {
     "Reviews": null
   }
   ```

## Create Product Review

* **Endpoint:** 'POST /<int:id>/reviews'
* **Description:** Creates a new review for a specific product by ID.
* **Request:**
  * Method: POST
  * Body:
   ```sql
   {
     "rev": "Great product!",
     "rating": 5,
     "csrf_token": "csrf_token_value"
   }
   ```
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "message": "Review created successfully"
   }
   ```
  * Validation Error (401 Unauthorized):
   ```sql
   {
     "errors": {"Review": "Validation error"}
   }
   ```

## Create, Update, or Delete Product

* **Endpoint:** 'POST /' (Create)', 'PUT /<int:id>' (Update), 'DELETE /<int:id>' (Delete)
* **Description:** Performs create, update, or delete operations on a product.
* **Authentication:** Requires user authentication.
* **Request:**
  * Method: POST (Create), PUT (Update), DELETE (Delete)
  * Body (Create/Update):
   ```sql
   {
     "name": "Product Name",
     "description": "Product Description",
     "price": 29.99,
     "units_available": 50,
     "preview": FileObject,
     "category": "Category Name",
     "productId": 1, // Required for update
     "csrf_token": "csrf_token_value"
   }
   ```
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "id": 1,
     "name": "Product Name",
     "description": "Product Description",
     "price": 29.99,
     "units_available": 50,
     "preview_image": "https://example.com/product-image.jpg",
     "preview_image_name": "product-image.jpg",
     "category": {
       "id": 1,
       "name": "Category Name",
       "age_restricted": false,
       "shippable": true
     }
   }
   ```
  * Validation Error (401 Unauthorized):
   ```sql
   {
     "errors": {"Product": "Validation error"}
   }
   ```
  * Not Found (404 NotFound):
   ```sql
   {
     "errors": {"Not_Found": "No product with that id found"}
   }
   ```

# Base URL: '/api/orders'

## Get Past Orders

* **Endpoint:** 'GET /'
* **Description:** Retrieves a list of past orders for the authenticated user.
* **Authentication:** Requires user authentication.
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "Past_Orders": [order1, order2, ...]
   }
   ```
  * Unauthorized (401 Unauthorized):
   ```sql
   {
     "errors": ["Unauthorized"]
   }
   ```

## Place a New Order

* **Endpoint:** 'POST /'
* **Description:** Places a new order for the authenticated user.
* **Authentication:** Requires user authentication.
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "Order": 1
   }
   ```
  * Unauthorized (401 Unauthorized):
   ```sql
   {
     "errors": ["Unauthorized"]
   }
   ```

## Get Order Details

* **Endpoint:** 'GET /<int:id>'
* **Description:** Retrieves details of a specific order by ID.
* **Authentication:** Requires user authentication.
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "Order": {
       "id": 1,
       "user": "username",
       "total": 99.99,
       "products": [product1, product2, ...],
       "createdAt": "2023-01-15",
       "updatedAt": "2023-01-16"
     }
   }
   ```
  * Not Found (404 NotFound):
   ```sql
   {
     "errors": {"Order": "Order not found"}
   }
   ```

## Add Item to Order

* **Endpoint:** 'POST /<int:id>'
* **Description:** Adds a new item to an existing order.
* **Authentication:** Requires user authentication.
* **Request:**
  * Method: POST
  * Body:
   ```sql
   {
     "itemId": 1,
     "quantity": 2,
     "csrf_token": "csrf_token_value"
   }
   ```
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "message": "successful"
   }
   ```
  * Validation Error (401 Unauthorized):
   ```sql
   {
     "errors": {"Review": "Validation error"}
   }
   ```

## Remove Item from Order

* **Endpoint:** 'DELETE /<int:orderId>/<int:itemId>'
* **Description:** Removes an item from a specific order.
* **Authentication:** Requires user authentication.
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "message": "successful"
   }
   ```
  * Not Found (404 NotFound):
   ```sql
   {
     "errors": {"Bad_Request": "Product not found"}
   }
   ```

## Process Return

* **Endpoint:** 'DELETE /<int:orderId>/<int:itemId>'
* **Description:** Processes a return for a specific order item.
* **Authentication:** Requires user authentication.
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "message": "successful"
   }
   ```
  * Not Found (404 NotFound):
   ```sql
   {
     "errors": {"Bad_Request": "Product not found"}
   }
   ```

# Base URL: '/api/reviews'

## Get All Reviews

* **Endpoint:** 'GET /'
* **Description:** Retrieves a list of all reviews.
* **Authentication:** Requires user authentication.
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "Reviews": [review1, review2, ...]
   }
   ```
  * Unauthorized (401 Unauthorized):
   ```sql
   {
     "errors": ["Unauthorized"]
   }
   ```

## Update or Delete Review

* **Endpoint:** 'PUT /<int:revId>' (Update), 'DELETE /<int:revId>' (Delete)
* **Description:** Updates or deletes a review by review ID.
* **Authentication:** Requires user authentication.
* **Request:**
  * Method: PUT (Update), DELETE (Delete)
  * Body (Update):
   ```sql
   {
     "rating": 5,
     "rev": "Great product!",
     "csrf_token": "csrf_token_value"
   }
   ```
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "message": "successful"
   }
   ```
  * Validation Error (401 Unauthorized):
   ```sql
   {
     "errors": {"Review": "Validation error"}
   }
   ```
  * Not Found (404 NotFound):
   ```sql
   {
     "errors": {"Bad_Request": "Review doesn't exist"}
   }
   ```
# Base URL: '/api/favorites'

## Get User Favorites

* **Endpoint:** 'GET /'
* **Description:** Retrieves a list of products added to the user's favorites.
* **Authentication:** Requires user authentication.
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "Favorites": [product1, product2, ...]
   }
   ```
  * Not Found (404 NotFound):
   ```sql
   {
     "errors": {"Favorites_Not_Found": "No favorites found for the user"}
   }
   ```

## Add or Remove to/from Favorites

* **Endpoint:** 'POST /<int:id>' or 'DELETE /<int:id>'
* **Description:** 
  * Adds a product to the user's favorites (POST)
  * Removes a product from the user's favorites (DELETE)
* **Authentication:** Requires user authentication.
* **Parameters:
  * 'id' (int): Product ID
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "message": "successful"
   }
   ```
  * Not Found (404 NotFound):
   ```sql
   {
     "errors": {"Product_Not_Found": "Product doesn't exist"}
   }
   ```
  * Bad Request (400 BadRequest):
   ```sql
   {
     "errors": {"Bad_Request": "Bad Request"}
   }
   ```

# Base URL: '/api/Wishlist'

## Get User Wishlist

* **Endpoint:** 'GET /'
* **Description:** Retrieves a list of products added to the user's wishlist.
* **Authentication:** Requires user authentication.
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "Wishlist": [product1, product2, ...]
   }
   ```
  * Not Found (404 NotFound):
   ```sql
   {
     "errors": {"Wishlist_Not_Found": "No wishlist found for the user"}
   }
   ```

## Add or Remove to/from Wishlist

* **Endpoint:** 'POST /<int:id>' or 'DELETE /<int:id>'
* **Description:** 
  * Adds a product to the user's wishlist (POST)
  * Removes a product from the user's wishlist (DELETE)
* **Authentication:** Requires user authentication.
* **Parameters:**
  * 'id' (int): Product ID
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "message": "successful"
   }
   ```
  * Not Found (404 NotFound):
   ```sql
   {
     "errors": {"Product_Not_Found": "Product doesn't exist"}
   }
   ```
  * Bad Request (400 BadRequest):
   ```sql
   {
     "errors": {"Bad_Request": "Bad Request"}
   }
   ```

# Base URL: '/api/timecard'

## Get User Timecards

* **Endpoint:** 'GET /<int:userId>'
* **Description:** 
  * Retrieves a list of timecards for the specified employee.
  * Managers can retrieve timecards for any employee.
* **Authentication:** Requires user authentication.
* **Parameters:**
  * 'userId' (int): Employee ID
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "Timecards": [timecard1, timecard2, ...]
   }
   ```
  * Not Found (404 NotFound):
   ```sql
   {
     "errors": {"Not_Found": "User or timecards not found"}
   }
   ```
  * Not Allowed (403 Forbidden):
   ```sql
   {
     "errors": {"Not_Allowed": "You do not have permission to perform this action"}
   }
   ```

## Clock In

* **Endpoint:** 'POST /clockin'
* **Description:** Records the employee's clock-in time.
* **Authentication:** Requires user authentication.
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "message": "successful"
   }
   ```
  * Forbidden (403 Forbidden):
   ```sql
   {
     "errors": {"clockerror": "Cannot clock in with an already open timecard"}
   }
   ```

## Clock Out

* **Endpoint:** 'POST /clockout'
* **Description:** Records the employee's clock-out time and calculates worked hours and pay.
* **Authentication:** Requires user authentication.
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "message": "successful"
   }
   ```
  * Unauthorized (401 Unauthorized):
   ```sql
   {
     "errors": {"clockerror": "You haven't clocked in yet"}
   }
   ```

## Employee Time Correction

* **Endpoint:** 'POST /<int:empId>' or 'PUT '/<int:empId>' or 'DELETE /<int:empId>'
* **Description:** 
  * Creates a new timecard entry for an employee (POST)
  * Edits an existing timecard entry (PUT)
  * Deletes a timecard entry (DELETE)
* **Authentication:** Requires user authentication.
* **Response:**
  * Success (200 Ok):
   ```sql
   {
     "message": "successful"
   }
   ```
  * Unauthorized (401 Unauthorized):
   ```sql
   {
     "errors": {"Not_Found": "Timecard doesn't exist"}
   }
   ```

# AWS Helper

## 'get_unique_filename(filename)'

* **Description:** Generates a unique filename for a given file.
* **Parameters:**
  * '**filename**' (str): Original filename.
* **Returns:**
  * '**str**': Unique filename.

## 'upload_file_to_s3(file, acl="public-read")'

* **Description:** Uploads a file to an S3 bucket.
* **Parameters:**
  * '**file**' (FileStorage): File object to be uploaded.
  * '**acl**' (str): Access control for the file (default is "public-read").
* **Returns:**
  * '**dict**': Dictionary containing the URL of the uploaded file.

## 'remove_file_from_s3(image_url)'

* **Description:** Removes a file from an S3 bucket.
* **Parameters:**
  * '**image_url**' (str): URL of the file to be removed.
* **Returns:**
  * '**bool**' or '**dict**': Returns '**True**' if the file is successfully removed. Otherwise, returns a dictionary with an "errors" key containing an error message.

## Configuration Constants:

* '**BUCKET_NAME**': The name of the S3 bucket.
* '**S3_LOCATION**': The base URL for the S3 bucket.
* '**ALLOWED_EXTENSIONS**': A set of allowed file extensions.

## AWS S3 Client Initialization:

* The AWS S3 client is initialized using the '**boto3**' library with the provided AWS access key, secret key, and S3 bucket name.