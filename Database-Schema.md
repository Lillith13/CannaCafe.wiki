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
  "role_id" integer,
  "orders" list,
  "created_at" timestamp
);
COMMENT ON COLUMN "users"."role_id" IS 'backend decided';
COMMENT ON COLUMN "users"."orders" IS 'implemented with joins tables ';
ALTER TABLE "users" ADD FOREIGN KEY ("role_id") REFERENCES "roles" ("id");
```

## Products

```SQL
CREATE TABLE "products" (
  "id" integer PRIMARY KEY,
  "name" varchar UNIQUE,
  "description" text,
  "price" float,
  "category_id" integer,
  "added_by" integer
);
ALTER TABLE "products" ADD FOREIGN KEY ("category_id") REFERENCES "categories" ("id");
```


## Orders

```SQL
CREATE TABLE "orders" (
  "id" integer PRIMARY KEY,
  "user_id" integer,
  "product_id" integer,
  "quantity" integer,
  "ordered_on" timestamp
);
ALTER TABLE "orders" ADD FOREIGN KEY ("user_id") REFERENCES "users" ("id");
ALTER TABLE "orders" ADD FOREIGN KEY ("product_id") REFERENCES "products" ("id");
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
  "user_id" integer,
  "product_id" integer,
  "review" text,
  "rating" integer
);
ALTER TABLE "reviews" ADD FOREIGN KEY ("user_id") REFERENCES "users" ("id");
ALTER TABLE "reviews" ADD FOREIGN KEY ("product_id") REFERENCES "products" ("id");
```


## Complaints

```SQL
CREATE TABLE "complaints" (
  "id" integer PRIMARY KEY,
  "user_id" integer,
  "body" text,
  "resolved" boolean,
  "resolved_by" integer
);
ALTER TABLE "complaints" ADD FOREIGN KEY ("user_id") REFERENCES "users" ("id");
ALTER TABLE "complaints" ADD FOREIGN KEY ("resolved_by") REFERENCES "users" ("id");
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
  "user_id" integer,
  "products" list
);
ALTER TABLE "favorites" ADD FOREIGN KEY ("user_id") REFERENCES "users" ("id");
```


## Wishlists

```SQL
CREATE TABLE "wishlists" (
  "id" integer PRIMARY KEY,
  "user_id" integer,
  "products" list
);
ALTER TABLE "wishlists" ADD FOREIGN KEY ("user_id") REFERENCES "users" ("id");
```


## Timecards

```SQL
CREATE TABLE "timecards" (
  "id" integer PRIMARY KEY,
  "user_id" integer,
  "clocked_in" timestamp,
  "clocked_out" timestamp
);
ALTER TABLE "timecards" ADD FOREIGN KEY ("user_id") REFERENCES "users" ("id");
```

## Notes:

* Schema will expand as needed, as it does this file will be updated
