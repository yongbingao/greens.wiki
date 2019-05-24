## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
  
## `watchlists`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `company_id`         | integer   | not null, indexed, foreign key |
| `creater_id`         | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `creater_id` references `users`
+ `company_id` references `companies`
+ index on `creater_id`
+ index on `company_id`
  
## `companies`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `ticker`          | string    | not null, indexed, unique      |
| `name`            | string    | not null, unique               |  
| `CEO`             | string    | not null,                      |
| `market_cap`      | integer   | not null,                      |  
| `employees`       | integer   | not null,                      |  
| `dividend`        | float     | not null,                      |                         
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `ticker, unique: true`

## `transactions`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |             
| `company_id`      | integer   | not null, indexed, foreign key |
| `date`            | date      | not null,                      |             
| `purchase_price`  | float     | not null,                      |             
| `purchase_shares` | integer   | not null,                      |                       
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `[:user_id, :company_id]`

## `prices`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `ticker`          | string    | not null, indexed foreign key  |
| `date`            | date      | not null,                      |                        
| `start_price`     | float     | not null,                      |             
| `end_price`       | float     | not null,                      |             
| `high_price`      | float     | not null, (candle stick graph  |             
| `low_price`       | float     | not null,     leave for last)  |             
| `traded_volumn`   | integer   | not null,                      |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `[:ticker]`


