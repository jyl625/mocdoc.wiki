###### [back to Home...](https://github.com/jyl625/mocdoc/wiki)

# Database Schema

## `users`
| column name | data type | details |
|---|---|---|
| id | integer |   |
| email | string |   |
| password_digest | string |   |
| first_name | string |   |
| last_name | string |   |
| date_of_birth | date |   |
| insurance_id | integer |   |

## `doctors`
| column name | data type | details |
|---|---|---|
| id | integer |   |
| npi | integer |   |
| first_name | string |   |
| degree | string |   |
| education | string |   |
| specialty_id | integer |   |

## `appointments`
| column name | data type | details |
|---|---|---|
| id | integer |   |
| appointment_time | datetime |   |
| user_id | integer |   |
| doctor_id | integer |   |

## `reviews`
| column name | data type | details |
|---|---|---|
| id | integer |   |
| appointment_id | integer |   |
| overall_rating | integer |   |
| bedside_manner_rating | integer |   |
| wait_time_rating | integer |   |
| body | text |   |

## `specialties`
| column name | data type | details |
|---|---|---|
| id | integer |   |
| specialty_name | string |   |

## `doctors-specialties`
| column name | data type | details |
|---|---|---|
| id | integer |   |
| doctor_id | integer |   |
| specialty_id | integer |   |

## `insurances`
| column name | data type | details |
|---|---|---|
| id | integer |   |
| carrier | string |   |
| plan | string |   |

## `doctors-specialties`
| column name | data type | details |
|---|---|---|
| id | integer |   |
| doctor_id | integer |   |
| insurance_id | integer |   |