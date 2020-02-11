## stalls
* id
* name
* address
* latitude
* longitude

## images
* id
* stall_id (foreign key)
* date
* time
* notes

## categories
* id
* name

## image_category (many-to-many relationship)
* image_id (foreign key)
* category_id (foreign key)