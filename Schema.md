# Database Schema

## `users`

|   column name   	| data type 	|          details          	|
|---------------	|---------	|-------------------------	|
| `id`             	| integer   	| not null, primary key     	|
| `first_name`      	| string    	| not null                  	|
| `last_name`       	| string    	| not null                  	|
| `email`           	| string    	| not null, indexed, unique 	|
| `password_digest` 	| string    	| not null                  	|
| `session_token`   	| string    	| not null, indexed, unique 	|
| `created_at`      	| datetime  	| not null                  	|
| `updated_at`      	| datetime  	| not null                  	|
| `city`      	        | string    	|                               |

* index on `email, unique: true`
* index on `session_token, unique: true`

## `products`

| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| `id`          | integer   	| not null, primary key          	|
| `price`  	| integer   	| not null	                        |
| `description` | text      	| not null                       	|
| `details`  	| string  	| not null                              |
| `created_at`  | datetime      | not null                       	|

## `sizes`

| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| `id`          | integer   	| not null, primary key          	|
| `product_id`  | integer   	| not null, foreign key	                |
| `size`        | string      	| not null                       	|

* `product_id` references `products`

## `colors`

| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| `id`          | integer   	| not null, primary key          	|
| `count`  	| integer  	| not null                              |
| `color`       | string      	| not null                       	|
| `size_id`     | integer      	| not null, foreign key                 |

* `size_id` references `sizes`

## `tags`

| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| `id`          | integer   	| not null, primary key          	|
| `tag`         | string      	| not null                       	|

## `reviews`

| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| `id`         	| integer   	| not null, primary key          	|
| `author_id`  	| integer   	| not null, indexed, foreign key 	|
| `body`       	| text      	| not null                       	|
| `created_at` 	| datetime  	| not null                       	|
| `product_id`  | integer   	| not null, indexed, foreign key 	|
| `star`        | integer   	| not null	                        |

* `author_id` references `users`
* `product_id` references `products`

## `cart`

| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| `id`         	| integer   	| not null, primary key          	|
| `sku_id`      | integer   	| not null, indexed, foreign key 	|
| `user_id` 	| integer       | not null, indexed, foreign key        |
| `count` 	| integer	| not null                       	|

* `sku_id` references `sku`
* `user_id` references `users`
* `count` references the amount of items in the user's cart

## `sku`

| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| `id`         	| integer   	| not null, primary key          	|
| `product_id`  | integer   	| not null, indexed, foreign key 	|
| `color_id`    | integer    	| not null, indexed, foreign key        |
| `size_id` 	| integer       | not null, indexed, foreign key        |
| `count` 	| integer	| not null                       	|

* `product_id` references `products`
* `color_id` references `colors`
* `size_id` references `sizes`
* `count` references count of inventory