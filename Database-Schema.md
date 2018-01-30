## Users

|  Column Name 	|   Column Type	|   Column Restriction	|
|---	|---	|---	|
|   id	|   integer	|   not null, primary key	|
|   username	|   string	|   not null, unique	|
|   password_digest	|   string	|   not null	|
|   email	|   string	|   not null, unique	|
|   session token	|   string	|   not null, indexed	|

## Games

|  Column Name 	|   Column Type	|   Column Restriction	|
|---	|---	|---	|
|   id	|   integer	|   not null, primary key	|
|   developer_id	|   string	|   not null, foreign key	|
|   title	|   string	|   not null	|
|   image_url	|   text	|   not null	|
|   description	|   text	|   not null	|
|   amazon_url	|   text	|   not null	|
|   release_date	|   text	|   not null	|

## Collections

|  Column Name 	|   Column Type	|   Column Restriction	|
|---	|---	|---	|
|   id	|   integer	|   not null, primary key	|
|   name	|   string	|   not null	|
|   user_id	|   integer	|   not null, foreign key	|

## Reviews (Join Table)

|  Column Name 	|   Column Type	|   Column Restriction	|
|---	|---	|---	|
|   id	|   integer	|   not null, primary key	|
|   game_id	|   integer	|   not null, foreign key	|
|   user_id	|   integer	|   not null, foreign key	|
|   body	|   text	|   not null	|
|   rating	|   integer	|   not null	|

## CollectionGames (Join Table)

|  Column Name 	|   Column Type	|   Column Restriction	|
|---	|---	|---	|
|   id	|   integer	|   not null, primary key	|
|   game_id	|   integer	|   not null, foreign key	|
|   collection_id	|   integer	|   not null, foreign key	|

## Developer (bonus)
|  Column Name 	|   Column Type	|   Column Restriction	|
|---	|---	|---	|
|   id	|   integer	|   not null, primary key	|
|   name	|   string	|   not null	|

## Genre Tags (Bonus)
|  Column Name 	|   Column Type	|   Column Restriction	|
|---	|---	|---	|
|   id	|   integer	|   not null, primary key	|
|   name	|   string	|   not null	|

## Genre Tagging (Bonus)
|  Column Name 	|   Column Type	|   Column Restriction	|
|---	|---	|---	|
|   id	|   integer	|   not null, primary key	|
|   game_id	|   integer	|   not null, foreign key	|
|   genre_id	|   integer	|   not null, foreign key	|

## UserFriends (Join Table)(Bonus)
|  Column Name 	|   Column Type	|   Column Restriction	|
|---	|---	|---	|
|   id	|   integer	|   not null, primary key	|
|   requestor_id	|   integer	|   not null, foreign key	|
|   requestee_id	|   integer	|   not null, foreign key	|


