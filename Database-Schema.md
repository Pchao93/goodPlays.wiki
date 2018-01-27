https://docs.google.com/spreadsheets/d/1d2O1BpYXZdlygOM6nn6D_HKFg1H9LF5Yum6q6T7n0w0/edit?usp=sharing

## Users

|  Column Name 	|   Column Type	|   Column Restriction	|
|---	|---	|---	|
|   id	|   integer	|   not null, primary key	|
|   username	|   string	|   not null, unique	|
|   session token	|   string	|   not null, indexed	|

## Games

|  Column Name 	|   Column Type	|   Column Restriction	|
|---	|---	|---	|
|   id	|   integer	|   not null, primary key	|
|   developer_id	|   string	|   not null, foreign key	|
|   title	|   string	|   not null	|
|   image_url	|   text	|   not null	|
|   platform_tags	|   string[]	|   not null	|
|   description	|   text	|   not null	|
|   amazon_url	|   text	|   not null	|
|   release_date	|   text	|   not null	|
|   genre_tags	|   string[]	|   not null	|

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

## Collecting (Join Table)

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

## Friendships (Join Table)(Bonus)
|  Column Name 	|   Column Type	|   Column Restriction	|
|---	|---	|---	|
|   id	|   integer	|   not null, primary key	|
|   requestor_id	|   integer	|   not null, foreign key	|
|   requestee_id	|   integer	|   not null, foreign key	|


