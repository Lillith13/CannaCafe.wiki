# Splash Page

* **Route:** '**/**'
* **Component:** '**SplashPage**'
* **Description:** Renders the landing page of the application.

# Home Page

* **Route:** '**/home**'
* **Component:** '**HomePage**'
* **Description:** Displays the main page of the application.

# Products by Category

* **Route:** '**/category/:name**'
* **Component:** '**Products**'
* **Description:** Renders a list of products based on the specified category.

# All Products

* **Route:** '**/allProducts**'
* **Component:** '**Products**'
* **Description:** Displays a list of all available products.

# Product Details

* **Route:** '**/product/:id**'
* **Component:** '**ProductDetails**'
* **Description:** Shows detailed information about a specific product.

# Products Overview

* **Route:** '**/products**'
* **Component:** '**Products**'
* **Description:** Provides an overview of all products.

# Menu Item Details

* **Route:** '**/menu/:id**'
* **Component:** '**ProductDetails**'
* **Description:** Displays details for a specific menu item.

# Menu

* **Route:** '**/menu**'
* **Component:** '**Products**'
* **Description:** Shows a menu of products.

# Takeout

* **Route:** '**/takeout**'
* **Component:** '**Takeout**'
* **Description:** Allows users to place takeout orders.

# Cart

* **Route:** '**/cart**'
* **Component:** '**Cart**'
* **Description:** Displays the user's shopping cart.

# User-Authenticated Routes

## Employee Profile

* **Route:** '**/profile/:empId**'
* **Component:** '**EmployeeProfile**'
* **Description:** Displays the profile of a specific employee.

## User Profile

* **Route:** '**/profile**'
* **Component:** '**UserProfile**'
* **Description:** Shows the profile of the authenticated user.

## Paystubs

* **Route:** '**/paystubs/:empId**'
* **Component:** '**PayStubs**'
* **Description:** Provides paystub information for a specific employee.

# Error Handling

* **Fallback Route:** '*'
* **Component:** '**ErrorFourOHFour**'
* **Description:** Displays a 404 error page for any unmatched routes.