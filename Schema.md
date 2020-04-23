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
| `size`        | string  	|                       	        |
| `details`  	| string  	| not null                              |
| `color`  	| string   	| not null, indexed, foreign key 	|
| `created_at`  | datetime      | not null                       	|

## `reviews`

| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| `id`         	| integer   	| not null, primary key          	|
| `author_id`  	| integer   	| not null, indexed, foreign key 	|
| `body`       	| text      	| not null                       	|
| `created_at` 	| datetime  	| not null                       	|
| `product_id`  | integer   	| not null, indexed, foreign key 	|

* `author_id` references `users`
* `product_id` references `products`