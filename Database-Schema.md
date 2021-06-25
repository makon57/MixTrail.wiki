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
* hasMany TrailLists 
* hasMany Trails through Visited association


# Trails
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| name | string(50) | null, unique|
| description | text | not null |
| state | string(50) | not null |
| createdAt | date | not null |
| updatedAt | date | not null |

* belongsToMany Users through Visited association
* belongsTo TrailLists 
* hasMany Reviews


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
* hasMany Trails

# Reviews
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| trailId | integer| null, FK(Trails|
| userId | integer | not null,FK(Users)|
| text | text | not null |
| createdAt | date | not null |
| updatedAt | date | not null |

* belongsTo Users 
* belongsTo Trails

![MixTrail Database Schema](https://imgur.com/gallery/XsBMH2L)