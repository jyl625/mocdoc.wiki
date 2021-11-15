###### [back to Home...](https://github.com/jyl625/mocdoc/wiki)

# Database Schema

## `users`
| column name | data type | details |
|:--------------------------|:----------------|:-----------------|
| `id` | integer | not null, primary key |
| `email` | string | not null, unique, indexed |
| `password_digest` | string | not null |
| `session_token` | string | not null, unique, indexed |
| `first_name` | string | not null |
| `last_name` | string | not null |
| `date_of_birth` | date | not null |
| `insurance_id` | integer |   |
* `insurance_id` references `insurances`


## `providers`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `npi` | integer | not null, indexed, unique |
| `first_name` | string | not null |
| `last_name` | string | not null |
| `degree` | string |   |
| `education` | string |   |
| `address` | string |   |


## `appointments`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `appointment_time` | datetime | not null |
| `user_id` | integer | not null, foreign key, indexed |
| `providers_id` | integer | not null, foreign key, indexed |
* [`appointment_time`, `providers_id`] indexed, unique
* `user_id` references `users`
* `providers_id` references `providers`


## `reviews`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `appointment_id` | integer | not null, foreign key, indexed, unique |
| `overall_rating` | integer | not null |
| `bedside_manner_rating` | integer | not null |
| `wait_time_rating` | integer | not null |
| `body` | text | not null |
* `appointment_id` references `appointments`


## `specialties`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `specialty_name` | string | not null, indexed, unique |


## `providers-specialties`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `providers_id` | integer | not null, foreign key |
| `specialty_id` | integer | not null, foreign key |
* [`providers_id`, `specialty_id`] indexed, unique
* `providers_id` references `providers`
* `specialty_id` references `specialty`


## `insurances`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `hios_id` | integer | not null |
| `carrier` | string | not null |
| `plan_id` | string | not null |
| `plan` | string | not null |
* [`hios_id`, `plan_id`] indexed, unique


## `providers-insurances`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `providers_id` | integer | not null, foreign key |
| `insurance_id` | integer | not null, foreign key |
* [`providers_id`, `insurance_id`] indexed, unique
* `providers_id` references `providers`
* `insurance_id` references `insurances`