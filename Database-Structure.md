# Description

The root node contains the following fields by default:

| Field | Description |
| ----- | ----------- |
| `category`          | categories defined by the user                             |
| `user`              | users                                                      |
| `user_definition`   | definitions of fields defined by the user                  |
| `system_definition` | definitions of the fields defined by the system by default |

For every `category` defined by the user, a node with be created at the root node. In the example below, `movies` is a `category` defined by the user that exists at the root node.

For every entry for a `category`, a node will be created at the under the node under the `[category_name]` where the `user_id` is equal to the user's `id`. In the example below, node `0` with the `title` "The Avengers" is a node created under the node in the `movies` category where the `user_id` matches the `id` of the user "John Doe" who created the entry.

# Example
```
.  
+-- category  
|   +-- 0  
|   |   +-- field  
|   |   |   +-- 0
|   |   |   |   +-- data_type : string  
|   |   |   |   +-- name : title  
|   |   |   |   +-- order : 1  
|   |   |   +-- 1
|   |   |   |   +-- data_type : movie_genre  
|   |   |   |   +-- name : genre  
|   |   |   |   +-- order : 2  
|   |   |   +-- 2
|   |   |   |   +-- data_type : movie_status  
|   |   |   |   +-- name : status  
|   |   |   |   +-- order : 3  
|   |   |   +-- 3
|   |   |   |   +-- data_type : string  
|   |   |   |   +-- name : comments  
|   |   |   |   +-- order : 4  
|   |   +-- id : 0  
|   |   +-- last_updated : 11/16/2017 15:35  
|   |   +-- name : movies  
|   |   +-- user_id : 0  
|   +-- ...  
|   |   +-- ...  
+-- movies  
|   +-- user_id : 0  
|   +-- value  
|   |   +-- 0  
|   |   |   +-- id : 0  
|   |   |   +-- last_updated : 11/16/2017 16:12  
|   |   |   +-- title : The Avengers  
|   |   |   +-- genre : action  
|   |   |   +-- status : watched  
|   |   |   +-- comments : dank movie  
|   +-- ...  
|   |   +-- ...  
|   |   |   +-- ...  
+-- user  
|   +-- 0  
|   |   +-- id : 0  
|   |   +-- name : John Doe  
|   |   +-- data_type_id  
|   |   |   +-- 0  
|   |   |   +-- 1  
|   |   +-- ...  
|   +-- ...  
+-- user_definition  
|   +-- data_type  
|   |   +-- 0
|   |   |   +-- user_id : 0  
|   |   |   +-- name : movie_genre  
|   |   |   +-- value  
|   |   |   |   +-- action  
|   |   |   |   +-- horror  
|   |   |   |   +-- mystery  
|   |   |   |   +-- ...  
|   |   +-- 1
|   |   |   +-- user_id : 0  
|   |   |   +-- name : movie_status  
|   |   |   +-- value  
|   |   |   |   +-- watched  
|   |   |   |   +-- plan on watching  
|   |   +-- ...  
|   |   |   +-- ...  
+-- system_definition  
|   +-- data_type  
|   |   +-- array  
|   |   +-- datetime  
|   |   +-- field  
|   |   +-- number  
|   |   +-- string  
|   +-- field  
|   |   +-- 0
|   |   |   +-- data_type : string  
|   |   |   +-- name : data_type  
|   |   +-- 1  
|   |   |   +-- data_type : string  
|   |   |   +-- name : name  
|   |   +-- 2  
|   |   |   +-- data_type : number  
|   |   |   +-- name : order  
|   +-- default_field  
|   |   +-- 0
|   |   |   +-- data_type : number
|   |   |   +-- name : id  
|   |   +-- 1  
|   |   |   +-- data_type : datetime  
|   |   |   +-- name : last_updated  
|   +-- category  
|   |   +-- field  
|   |   |   +-- 0  
|   |   |   |   +-- data_type : string  
|   |   |   |   +-- name      : name  
|   |   |   +-- 1  
|   |   |   |   +-- data_type : field  
|   |   |   |   +-- name      : field  
|   |   |   +-- 2  
|   |   |   |   +-- data_type : number  
|   |   |   |   +-- name      : user_id  
|   +-- user  
|   |   +-- field  
|   |   |   +-- 0  
|   |   |   |   +-- data_type : string  
|   |   |   |   +-- name      : name  
|   |   |   +-- ...  
|   |   |   |   +-- ...  
```