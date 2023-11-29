# The image version of DB schema can be found in [ReadMe.md file](https://github.com/Lillith13/CannaCafe/blob/main/ReadMe.md)


## Users

```sql
Table users {
  id integer [primary key]
  firstName varchar
  lastName varchar
  birthday timestamp
  address varchar
  city varchar
  state varchar
  zipcode varchar
  username varchar [unique]
  email varchar [unique]
  password varchar
  role_id integer [note: "backend decided"]
  orders list [note: "joins tables implemented"]
  created_at timestamp
}

Ref: users.role_id > roles.id
```

## Products

Table products {
  id integer [primary key]
  name varchar [unique]
  description text
  price float
  category_id integer
  added_by integer
}

Ref: products.category_id > categories.id


## Orders

Table orders {
  id integer [primary key]
  user_id integer
  product_id integer
  quantity integer
  ordered_on timestamp
}

Ref: orders.user_id > users.id

Ref: orders.product_id > products.id


## Categories

Table categories {
  id integer [primary key]
  name varchar [unique]
  age_restricted boolean
  shippable boolean
}


## Reviews

Table reviews {
  id integer [primary key]
  user_id integer
  product_id integer
  review text
  rating integer
}

Ref: reviews.user_id > users.id

Ref: reviews.product_id > products.id


## Complaints

Table complaints {
  id integer [primary key]
  user_id integer
  body text
  resolved boolean
  resolved_by integer
}

Ref: complaints.user_id > users.id

Ref: complaints.resolved_by > users.id


## Roles

Table roles {
  id integer [primary key]
  name varchar [unique]
}


## Favorites

Table favorites {
  id integer [primary key]
  user_id integer
  products list [note: "joins tables implemented"]
}

Ref: favorites.user_id > users.id


## Wishlists

Table wishlists {
  id integer [primary key]
  user_id integer
  products list [note: "joins tables implemented"]
}

Ref: wishlists.user_id > users.id


## Timecards

Table timecards {
  id integer [primary key]
  user_id integer
  clocked_in timestamp
  clocked_out timestamp
}

Ref: timecards.user_id > users.id


## Notes:

* Schema will expand as needed, as it does this file will be updated
