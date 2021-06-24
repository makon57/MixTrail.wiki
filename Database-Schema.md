# ![](https://files.slack.com/files-pri/T03GU501J-F0265GLL8QK/screen_shot_2021-06-24_at_6.14.42_pm.png)# Users
| column name | data type | details|
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| username | string(50) | not null, unique |
| email | string(255) | not null, unique |
| password |    | not null |
| createdAt |  date  | not null |
| updatedAt |  date  | not null |

* hasMany TrailLists association
* belongsToMany Trails through Visited association


# States
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| name | string(50) | null, unique|
| createdAt | date | not null |
| updatedAt | date | not null |

* hasMany Trails


# Trails
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| name | string(50) | null, unique|
| description | text | not null |
| createdAt | date | not null |
| updatedAt | date | not null |

* belongsToMany Users through Visited association
* belongsTo TrailLists 
* belongsTo States 


# TrailLists 
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| name | string(255) | null, unique|
| trailId | integer| null, FK(Trails)|
| userId | integer | not null,FK(Users) |
| hasVisited | boolean | |
| createdAt | date | not null |
| updatedAt | date | not null |

* belongsTo Users 
* hasMany Trails 


# Visited 
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| trailId | integer| null, FK(Trails|
| userId | integer | not null,FK(Users)|
| rating | integer | |
| createdAt | date | not null |
| updatedAt | date | not null |

* belongsTo Users
* hasMany Reviews 
* hasMany Trails

# Reviews
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| visitedId | integer| null, FK(Visited|
| text | text | not null |
| createdAt | date | not null |
| updatedAt | date | not null |

* belongsTo Visited 