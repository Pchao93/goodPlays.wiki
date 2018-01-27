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
|   developer	|   string	|   not null	|
|   title	|   string	|   not null	|
|   image_url	|   text	|   not null	|
|   platform_tags	|   string[]	|   not null	|
|   description	|   text	|   not null	|
|   amazon_url	|   text	|   not null	|
|   release_date	|   text	|   not null	|
|   genre_tags	|   string[]	|   not null	|