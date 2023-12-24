# CannaCafe SQL Schema

## Users Table

```sql
CREATE TABLE users (
    id INT NOT NULL,
    profile_image VARCHAR(2000),
    firstName VARCHAR(50) NOT NULL,
    lastName VARCHAR(50) NOT NULL,
    birthday DATE NOT NULL,
    address VARCHAR(50) NOT NULL,
    city VARCHAR(50) NOT NULL,
    state VARCHAR(50) NOT NULL,
    zipcode VARCHAR(5) NOT NULL,
    username VARCHAR(40) NOT NULL,
    email VARCHAR(255) NOT NULL,
    phone VARCHAR(20),
    hashed_password VARCHAR(255) NOT NULL,
    role_id INT NOT NULL,
    pay_rate NUMERIC(10, 2),
    created_at DATE NOT NULL,
    FOREIGN KEY (role_id) REFERENCES roles (id),
    PRIMARY KEY (id),
    UNIQUE (email),
    UNIQUE (username)
);
```

## Roles Table

```sql
CREATE TABLE roles (
    id INT NOT NULL,
    name VARCHAR(255) NOT NULL,
    payrate NUMERIC(10, 2),
    PRIMARY KEY (id)
);
```

## Products Table

```sql
CREATE TABLE products (
    id INT NOT NULL,
    name VARCHAR(50) NOT NULL,
    description VARCHAR(2000) NOT NULL,
    price NUMERIC(10, 2) NOT NULL,
    units_available INT NOT NULL,
    preview_image VARCHAR(2000),
    preview_image_name VARCHAR(2000),
    category_id INT,
    added_by INT,
    FOREIGN KEY (added_by) REFERENCES users (id),
    PRIMARY KEY (id)
);
```

## Categories Table

```sql
CREATE TABLE categories (
    id INT NOT NULL,
    name VARCHAR(255) NOT NULL,
    age_restricted BOOLEAN NOT NULL,
    shippable BOOLEAN NOT NULL,
    PRIMARY KEY (id)
);
```

## Orders Table

```sql
CREATE TABLE orders (
    id INT NOT NULL,
    user_id INT NOT NULL,
    total NUMERIC(10, 2) DEFAULT 0,
    placed DATE NOT NULL,
    shipped DATE,
    fulfilled DATE,
    FOREIGN KEY (user_id) REFERENCES users (id),
    PRIMARY KEY (id)
);
```

## Favorites Table

```sql
CREATE TABLE favorites (
    id INT NOT NULL,
    user_id INT,
    FOREIGN KEY (user_id) REFERENCES users (id),
    PRIMARY KEY (id)
);
```

## Wishlists Table

```sql
CREATE TABLE wishlists (
    id INT NOT NULL,
    user_id INT,
    FOREIGN KEY (user_id) REFERENCES users (id),
    PRIMARY KEY (id)
);
```

## Reviews Table

```sql
CREATE TABLE reviews (
    id INT NOT NULL,
    product_id INT NOT NULL,
    user_id INT NOT NULL,
    review VARCHAR NOT NULL,
    rating INT NOT NULL,
    created_at DATE NOT NULL,
    updated_at DATE NOT NULL,
    FOREIGN KEY (product_id) REFERENCES products (id),
    FOREIGN KEY (user_id) REFERENCES users (id),
    PRIMARY KEY (id)
);
```

## Timecards Table

```sql
CREATE TABLE timecards (
    id INT NOT NULL,
    user_id INT NOT NULL,
    clocked_in DATETIME NOT NULL,
    clocked_out DATETIME,
    day_pay NUMERIC(10, 2),
    FOREIGN KEY (user_id) REFERENCES users (id),
    PRIMARY KEY (id)
);
```

## Joins Tables

### Category_Products Table

```sql
CREATE TABLE category_products (
    id INT NOT NULL,
    category_id INT,
    product_id INT,
    FOREIGN KEY (category_id) REFERENCES categories (id),
    FOREIGN KEY (product_id) REFERENCES products (id),
    PRIMARY KEY (id)
);
```

### Order_Products Table

```sql
CREATE TABLE order_products (
    id INT NOT NULL,
    order_id INT,
    product_id INT,
    quantity INT,
    FOREIGN KEY (order_id) REFERENCES orders (id),
    FOREIGN KEY (product_id) REFERENCES products (id),
    PRIMARY KEY (id)
);
```

### Favorite_Details Table

```sql
CREATE TABLE favorite_details (
    id INT NOT NULL,
    favorite_id INT,
    product_id INT,
    FOREIGN KEY (favorite_id) REFERENCES favorites (id),
    FOREIGN KEY (product_id) REFERENCES products (id),
    PRIMARY KEY (id)
);
```

### Wishlist_Details Table

```sql
CREATE TABLE wishlist_details (
    id INT NOT NULL,
    wishlist_id INT,
    product_id INT,
    FOREIGN KEY (wishlist_id) REFERENCES wishlists (id),
    FOREIGN KEY (product_id) REFERENCES products (id),
    PRIMARY KEY (id)
);
```