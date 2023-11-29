## The image version of DB schema can be found in [ReadMe.md file](https://github.com/Lillith13/CannaCafe/blob/main/ReadMe.md)

#### Schema likely to be expanded at a later date as necessary & does not include joins tables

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

Table products {
  id integer [primary key]
  name varchar [unique]
  description text
  price float
  category_id integer
  added_by integer
}

Table orders {
  id integer [primary key]
  user_id integer
  product_id integer
  quantity integer
  ordered_on timestamp
}

Table categories {
  id integer [primary key]
  name varchar [unique]
  age_restricted boolean
  shippable boolean
}

Table reviews {
  id integer [primary key]
  user_id integer
  product_id integer
  review text
  rating integer
}

Table complaints {
  id integer [primary key]
  user_id integer
  body text
  resolved boolean
  resolved_by integer
}

Table roles {
  id integer [primary key]
  name varchar [unique]
}

Table favorites {
  id integer [primary key]
  user_id integer
  products list [note: "joins tables implemented"]
}

Table wishlists {
  id integer [primary key]
  user_id integer
  products list [note: "joins tables implemented"]
}

Table timecards {
  id integer [primary key]
  user_id integer
  clocked_in timestamp
  clocked_out timestamp
}

Ref: timecards.user_id > users.id
Ref: reviews.user_id > users.id
Ref: reviews.product_id > products.id
Ref: complaints.user_id > users.id
Ref: complaints.resolved_by > users.id
Ref: users.role_id > roles.id
Ref: orders.user_id > users.id
Ref: orders.product_id > products.id
Ref: favorites.user_id > users.id
Ref: wishlists.user_id > users.id
Ref: products.category_id > categories.id
