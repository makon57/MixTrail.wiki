# Users
| column name | data type | details|
| ---- | ------ | ------------ |
| id | interger | not null, PK |
| username | string(50) | not null, unique |
| email | string(255) | not null, unique |
| password |    | not null |
| createdAt |  date  | not null |
| updatedAt |  date  | not null |
* unique index on username
* unique index on email

# States
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| name | string(50) | null, unique|
| createdAt | date | not null |
| updatedAt | date | not null |

# Trails
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| name | string(50) | null, unique|
| description | text | not null |
| createdAt | date | not null |
| updatedAt | date | not null |

# Trail Route List
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| name | string(255) | null, unique|
| userId | integer | not null,FK(users) |
| createdAt | date | not null |
| updatedAt | date | not null |


# IDK YET
| title | value | whatever |
| ---- | ------ | ------------ |
| info1 | val1 | whatev1 |
| info2 | val2 | whatev2 |
| info3 | val3 | whatev3 |


# IDK YET
| title | value | whatever |
| ---- | ------ | ------------ |
| info1 | val1 | whatev1 |
| info2 | val2 | whatev2 |
| info3 | val3 | whatev3 |
