## **`users`**

|   column name     |   data type |         details       |
|:-----------------:|:-----------:|:---------------------:|
| `id`              | integer     | not null, primary key |
| `email`           | string      | not null              |
| `password_digest` | string      | not null              |
| `session_token`   | bigInt      | not null, indexed     |

* index on **`username`**, unique: true 
* index on **`session_token`**, unique: true 
***

## **`carts`**

|  column name | data type | details               |
|:------------:|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null, foreign key |

* index on **`user_id`**, unique: true 
* **`user_id`** foreign key referencing **`user`** table primary key
***

## **`products`**

|   column name  | data type |        details        |
|:--------------:|:---------:|:---------------------:|
| `id`           | integer   | not null, primary key |
| `title`        | string    | not null              |
| `description`  | string    | not null              |
| `size`         | string    |                       |
| `style`        | string    |                       |
| `price`        | decimal   | not null              |
| `stock`        | integer   | not null              |
| `category_id`  | integer   | foreign key, indexed  |

* index on **`title`**, unique: true 
* index on **`category_id`**
* **`category_id`** foreign key referencing **`categories`** table primary key
***


## **`cart_products`**

|   column name  | data type |        details        |
|:--------------:|:---------:|:---------------------:|
| `quantity`     | integer   | not null              |
| `cart_id`      | integer   | foreign key, indexed  |
| `product_id`   | integer   | foreign key, indexed  |


* index on **`cart_id`**, unique: true
* index on **`product_id`**, unique: true 
* **`cart_id`** foreign key referencing **`carts`** table primary key
* **`product_id`** foreign key referencing **`products`** table primary key
***


## **`reviews`**

|  column name  | data type |        details        |
|:-------------:|:---------:|:---------------------:|
| `id`          | integer   | not null, primary key |
| `title`       | string    | not null              |
| `body`        | text      | not null              |
| `rating`      | integer   | not null              |
| `helpful`     | integer   | not null              |
| `reviewer_id` | integer   | foreign key, indexed  |
| `product_id`  | integer   | foreign key, indexed  |
 
* index on **`[product_id, reviewer_id]`**, unique: true 
* **`reviewer_id`** foreign key referencing **`users`** table primary key
* **`product_id`** foreign key referencing **`products`** table primary key
***

## **`categories`**

|   column name     |   data type |         details       |
|:-----------------:|:-----------:|:---------------------:|
| `id`              | integer     | not null, primary key |
| `title`           | string      | not null              |
| `category_id`     | string      | foreign key, indexed  |

* index on **`category_id`**, unique: true 
* **`category_id`** foreign key referencing **`categories`** table primary key
***