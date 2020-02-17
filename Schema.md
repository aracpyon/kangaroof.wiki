# Database schema

## ```users``` (Kangaroos(hosts) & Joeys(guests))

| column name      | data type  | details                   |
|------------------|------------|---------------------------|
| id               |  integer   | not null, primary key     |
| name             |  string    | not null                  | 
| email            |  string    | not null, indexed, unique |
| password_digest  |  string    | not null  |
| session_token    |  string    | not null, indexed, unique |
| created_at       |  datetime  | not null |
|  updated_at      |  datetime  | not null  |

* hosts are ```Kangaroo```
* guests are ```joey```
* has both hosts and guests
* ```host``` has many ```spots```
* ```guest``` has many ```reservations```
* index on ```username, unique: true```
* index on ```email, unique: true```
* index on ```session_token, unique: true```


## ```Spots```(Pouches)

| column name      | data type  | details                        |
|------------------|------------|--------------------------------|
| id               |  integer   | not null, primary key          |
| title            | string     | not null   |
| address          |  string    | not null, indexed              |
| city             |  string    | not null                       |
| lat              |  float     | not null                       |
| lng             |  float     | not null                       |
| description      |  text      | not null                       |
| price            |  float     | not null                       |
| host_id          |  integer   | not null, indexed, foreign key |
| created_at       |  datetime  | not null |
| updated_at       |  datetime  | not null  |

* has many ```guests```
* has many ```reviews```
* has many ```guests``` through ```reservations```
* ```host_id``` references ```users```
* index on ```author_id```
 

## ```Bookings```
| column name      | data type  | details                        |
|------------------|------------|--------------------------------|
| id               |  integer   | not null, primary key          |
| start_date       |  datetime  | not null                       |
| end_date         |  datetime  | not null                       |
| num_guests       |  integer   | not null                       |
| spot_id          |  integer   | not null, indexed, foreign key | 
| guest_id         |  integer   | not null, indexed, foreign key |
| created_at       |  datetime  | not null |
| updated_at       |  datetime  | not null  |

* ```spot_id``` references ```Spots``` 
* ```guest_id``` references ```Users```
* call ```host_id``` through ```Spots```
* index on ```[:spot_id, :guest_id]```, unique: true


## ```Reviews```
| column name      | data type  | details                        |
|------------------|------------|--------------------------------|
| id               |  integer   | not null, primary key          |
| author_id        |  integer   | not null, indexed, foreign key |
| body             |  text      | not null | 
| rating           |  integer   | not null |
| spot_id          |  integer   | not null, indexed, foreign key |
| created_at       |  datetime  | not null |
| updated_at       |  datetime  | not null  |

* ```author_id``` references ```Users```
* ```spot_id``` references ```Spots```


