# Users
| column name | data type | details|
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| username | string(50) | not null, unique |
| email | string(255) | not null, unique |
| password |    | not null |
| createdAt |  date  | not null |
| updatedAt |  date  | not null |
* unique index on username
* unique index on email
* Sequelize hasMany TrailList association
* Sequelize belongsToMany Trails through Visited association


# States
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| name | string(50) | null, unique|
| createdAt | date | not null |
| updatedAt | date | not null |
*unique index on name
*Stat Trails

# Trails
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| name | string(50) | null, unique|
| description | text | not null |
| createdAt | date | not null |
| updatedAt | date | not null |

* unique index on name
* Sequelize belongsToMany Users through Visited association
* Sequelize belongsToMany TrailLists through RoutesParks association
* Sequelize belongsToMany States through Locations association


# TrailList
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| name | string(255) | null, unique|
| userId | integer | not null,FK(Users) |
| createdAt | date | not null |
| updatedAt | date | not null |


# Visited 
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| trailId | integer| null, FK(Trails|
| userId | integer | not null,FK(Users)|
| rating | integer | |
| createdAt | date | not null |
| updatedAt | date | not null |

# Reviews
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| visitedId | integer| null, FK(Visited|
| text | text | not null |
| createdAt | date | not null |
| updatedAt | date | not null |