# Authentication:

* **Authenticate User ('GET /api/auth/'):**
  * Retrieve authenticated user info.
* **User Login ('POST /api/auth/login'):**
  * Authenticate user, return info.
* **User Logout ('GET /api/auth/logout'):**
  * Log out authenticated user.
* **User Signup ('POST /api/auth/signup'):**
  * Register new user or update existing user.

# Users:

* **Get All Employees ('GET /api/users/'):**
  * Retrieve list of employees.
* **Get User by ID ('GET /api/users/<int:id>'):**
  * Retrieve user details by ID.
* **Delete User Account ('DELETE /api/users/<int:userId>'):**
  * Delete user account by ID.
* **Edit User Account ('PUT /api/users/<int:id>'):**
  * Edit user account details.

# Reviews:

* **Get User Reviews ('GET /api/reviews'):**
  * Retrieve reviews submitted by authenticated user.
* **Create Product Review ('POST /api/products/<int:id>/reviews'):**
  * Create a new review for a specific product.

# Products:

* **Get All Products ('GET /api/products'):**
  * Retrieve list of all products.
* **Get Product by ID ('GET /api/products/<int:id>'):**
  * Retrieve product details by ID.
* **Get Product Reviews by ID ('GET /api/products/<int:id>/reviews'):**
  * Retrieve reviews associated with a specific product.
* **Create, Update, or Delete Product ('POST /api/products/', 'PUT /api/products/<int:id>', 'DELETE /api/products/<int:id>'):**
  * Perform CRUD operations on a product.

# Orders:

* **Get Past Orders ('GET /api/orders'):**
  * Retrieve list of past orders for authenticated user.
* **Place a New Order ('POST /api/orders'):**
  * Place a new order for authenticated user.
* **Get Order Details ('GET /api/orders/<int:id>'):**
  * Retrieve details of a specific order by ID.
* **Add Item to Order ('POST /api/orders/<int:id>'):**
  * Add a new item to an existing order.
* **Remove Item from Order ('DELETE /api/orders/<int:orderId>/<int:itemId>'):**
  * Remove an item from a specific order.
* **Process Return ('DELETE /api/orders/<int:orderId>/<int:itemId>'):**
  * Process a return for a specific order item.

# Favorites and Wishlist:

* **Get User Favorites ('GET /api/favorites'):**
  * Retrieve list of products added to user's favorites.
* **Add or Remove to/from Favorites ('POST /api/favorites/<int:id>', 'DELETE /api/favorites/<int:id>'):**
  * Add or remove a product to/from user's favorites.
* **Get User Wishlist ('GET /api/wishlist'):**
  * Retrieve list of products added to user's wishlist.
* **Add or Remove to/from Wishlist ('POST /api/wishlist/<int:id>', 'DELETE /api/wishlist/<int:id>'):**
  * Add or remove a product to/from user's wishlist.

# Timecard:

* **Get User Timecards ('GET /api/timecard/<int:userId>'):**
  * Retrieve list of timecards for the specified employee.
* **Clock In ('POST /api/timecard/clockin'):**
  * Record the employee's clock-in time.
* **Clock Out ('POST /api/timecard/clockout'):**
  * Record the employee's clock-out time.
* **Employee Time Correction ('POST /api/timecard/<int:empId>', 'PUT /api/timecard/<int:empId>', 'DELETE /api/timecard/<int:empId>'):**
  * Create, edit, or delete a timecard entry for an employee.

# AWS Helper:

* **Get Unique Filename (AWS Helper - get_unique_filename(filename)):**
  * Generate a unique filename for a given file.
* **Upload File to S3 (AWS Helper - upload_file_to_s3(file, acl="public-read")):**
  * Upload a file to an S3 bucket.
* **Remove File from S3 (AWS Helper - remove_file_from_s3(image_url)):**
  * Remove a file from an S3 bucket.

## AWS S3 Configuration Constraints:

* **BUCKET_NAME, S3_LOCATION, ALLOWED_EXTENSIONS.**

## AWS S3 Client Initialization:

* AWS S3 client