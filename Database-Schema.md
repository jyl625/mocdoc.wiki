###### [back to Home...](https://github.com/jyl625/mocdoc/wiki)

# Database Schema

## `users`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `email` | string | not null, unique, indexed |
| `password_digest` | string | not null |
| `first_name` | string | not null |
| `last_name` | string | not null |
| `date_of_birth` | date | not null |
| `insurance_id` | integer |   |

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
| `doctor_id` | integer | not null, foreign key, indexed |
* [`appointment_time`, `doctor_id`] indexed, unique

## `reviews`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `appointment_id` | integer | not null, foreign key, indexed, unique |
| `overall_rating` | integer | not null |
| `bedside_manner_rating` | integer | not null |
| `wait_time_rating` | integer | not null |
| `body` | text | not null |

## `specialties`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `specialty_name` | string | not null, indexed, unique |

## `doctors-specialties`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `doctor_id` | integer | not null, foreign key |
| `specialty_id` | integer | not null, foreign key |
* [`doctor_id`, `specialty_id`] indexed, unique

## `insurances`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `carrier` | string | not null |
| `plan` | string | not null |
* [`carrier`, `plan`] indexed, unique

## `doctors-insurances`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `doctor_id` | integer | not null, foreign key |
| `insurance_id` | integer | not null, foreign key |
* [`doctor_id`, `insurance_id`] indexed, unique