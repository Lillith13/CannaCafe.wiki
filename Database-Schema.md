# The image version of DB schema can be found in [ReadMe.md file](https://github.com/Lillith13/CannaCafe/blob/main/ReadMe.md)


## Users

```SQL
CREATE TABLE "users" (
  "id" integer PRIMARY KEY,
  "firstName" varchar,
  "lastName" varchar,
  "birthday" timestamp,
  "address" varchar,
  "city" varchar,
  "state" varchar,
  "zipcode" varchar,
  "username" varchar UNIQUE,
  "email" varchar UNIQUE,
  "password" varchar,
  "role_id" integer REFERENCES "roles" ("id"),
  "orders" list,
  "created_at" timestamp
);
COMMENT ON COLUMN "users"."role_id" IS 'Backend will decide based on where the sign-up is done';
COMMENT ON COLUMN "users"."orders" IS 'Implemented/filled by joins table';
```

## Products

```SQL
CREATE TABLE "products" (
  "id" integer PRIMARY KEY,
  "name" varchar UNIQUE,
  "description" text,
  "price" float,
  "category_id" integer REFERENCES "categories" ("id"),
  "added_by" integer REFERENCES "users" ("id")
);
```


## Orders

```SQL
CREATE TABLE "orders" (
  "id" integer PRIMARY KEY,
  "user_id" integer REFERENCES "users" ("id"),
  "product_id" integer REFERENCES "products" ("id"),
  "quantity" integer,
  "ordered_on" timestamp
);
```


## Categories

```SQL
CREATE TABLE "categories" (
  "id" integer PRIMARY KEY,
  "name" varchar UNIQUE,
  "age_restricted" boolean,
  "shippable" boolean
);
```

## Reviews

```SQL
CREATE TABLE "reviews" (
  "id" integer PRIMARY KEY,
  "user_id" integer REFERENCES "users" ("id"),
  "product_id" integer REFERENCES "products" ("id"),
  "review" text,
  "rating" integer
);
```


## Complaints

```SQL
CREATE TABLE "complaints" (
  "id" integer PRIMARY KEY,
  "user_id" integer REFERENCES "users" ("id"),
  "body" text,
  "resolved" boolean,
  "resolved_by" integer REFERENCES "users" ("id")
);
```


## Roles

```SQL
CREATE TABLE "roles" (
  "id" integer PRIMARY KEY,
  "name" varchar UNIQUE
);
```


## Favorites

```SQL
CREATE TABLE "favorites" (
  "id" integer PRIMARY KEY,
  "user_id" integer REFERENCES "users" ("id"),
  "products" list
);
COMMENT ON COLUMN "favorites"."products" IS 'Implemented/filled by joins table';
```


## Wishlists

```SQL
CREATE TABLE "wishlists" (
  "id" integer PRIMARY KEY,
  "user_id" integer REFERENCES "users" ("id"),
  "products" list
);
COMMENT ON COLUMN "wishlists"."products" IS 'Implemented/filled by joins table';
```


## Timecards

```SQL
CREATE TABLE "timecards" (
  "id" integer PRIMARY KEY,
  "user_id" integer REFERENCES "users" ("id"),
  "clocked_in" timestamp,
  "clocked_out" timestamp
);
```

## Notes:

* Schema will expand as needed, as it does this file will be updated
