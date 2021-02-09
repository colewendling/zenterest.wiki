### `users`

|column name    	|data type 	|details                 	|
|-------------------	|-------------	|---------------------------	|
| `id`              	| integer     	| not null, primary key     	|
| `username`           	| string      	| not null, indexed, unique   	|
| `email`           	| string      	| not null, indexed, unique   	|
| `password_digest` 	| string      	| not null                  	|
| `session_token`   	| string      	| not null, indexed, unique 	|
| `created_at`      	| datetime    	| not null                  	|
| `updated_at`      	| datetime    	| not null                  	|
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

### `pins`

|column name    	|data type 	|details                 	|
|-------------------	|-------------	|---------------------------	|
| `id`              	| integer     	| not null, primary key     	|
| `title`        	| string      	| not null, indexed, unique   	|
| `description`         | string      	|                          	|
| `url`                 | string      	|                          	|
| `user_id ` 	        | integer      	| not null, indexed, foreign key|
| `board_id ` 	        | integer      	| not null, indexed, foreign key|
| `created_at`      	| datetime    	| not null                  	|
| `updated_at`      	| datetime    	| not null                  	|
* user_id references `users`
* index on `user_id`
* index on `title`

### `boards`

|column name    	|data type 	|details                 	|
|-------------------	|-------------	|---------------------------	|
| `id`              	| integer     	| not null, primary key     	|
| `title`        	| string      	| not null, indexed, unique   	|
| `description`         | string      	|                          	|
| `user_id ` 	        | integer      	| not null, indexed, foreign key|
| `created_at`      	| datetime    	| not null                  	|
| `updated_at`      	| datetime    	| not null                  	|
* user_id references `users`
* index on `user_id`
* index on `title`

### `board_pins`

|column name    	|data type 	|details                 	|
|-------------------	|-------------	|---------------------------	|
| `id`              	| integer     	| not null, primary key     	|
| `board_id`        	| string      	| not null, indexed, foreign key|
| `pin_id`              | string      	| not null, indexed, foreign key|
| `created_at`      	| datetime    	| not null                  	|
| `updated_at`      	| datetime    	| not null                  	|
* board_id references `boards`
* pin_id references `pins`
* index on `[:board_id, :pin_id], unique: true`

### `follows`

|column name    	|data type 	|details                 	|
|-------------------	|-------------	|---------------------------	|
| `id`              	| integer     	| not null, primary key     	|
| `follower_id`        	| integer      	| not null, indexed, foreign key|
| `followed_id`         | integer     	| not null, indexed, foreign key|
| `created_at`      	| datetime    	| not null                  	|
| `updated_at`      	| datetime    	| not null                  	|
* follower_id references `users`
* followed_id references `users`
