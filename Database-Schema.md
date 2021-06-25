# Users
| column name | data type | details|
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| username | string(50) | not null, unique |
| email | string(255) | not null, unique |
| password |    | not null |
| createdAt |  date  | not null |
| updatedAt |  date  | not null |

* hasMany Reviews 
* hasMany TrailShelves 
* hasMany TrailLists through TrailShelves association
* hasMany Trails through Reviews association


# TrailShelves
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| name | string(255) | null, unique|
| userId | integer | not null,FK(Users) |
| createdAt | date | not null |
| updatedAt | date | not null |

* belongsTo Users 
* hasMany TrailList 


# TrailLists 
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| name | string(255) | null, unique|
| trailId | integer| null, FK(Trails)|
| trailShelvesId | integer | not null,FK(TrailShelves) |
| hasVisited | boolean | |
| wantToVisit | boolean | |
| createdAt | date | not null |
| updatedAt | date | not null |

* belongsTo TrailShelves 
* hasMany Trails 


# Trails
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| name | string(50) | null, unique|
| description | text | not null |
| state | string(50) | not null |
| createdAt | date | not null |
| updatedAt | date | not null |

* belongsToMany TrailLists 
* hasMany Reviews


# Reviews
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| trailId | integer| null, FK(Trails|
| userId | integer | not null,FK(Users)|
| rating | integer | not null |
| text | text | not null |
| createdAt | date | not null |
| updatedAt | date | not null |

* belongsTo Users 
* belongsTo Trails

![MixTrail Database Schema](https://i.imgur.com/smg0uCW.png)