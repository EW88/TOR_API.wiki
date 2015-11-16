###
***
 Search Restaurants
[tor.ethanwang.ca/api/restaurants/search](tor.ethanwang.ca/restaurants/search)
GET
param: keyword
result:
    {  
    "status":1,
    "info":"success",
    "data":[  
        {  
            "id":"1",
            "name":"ABC",
            "type":"DEF",
            "tel":"6471234567",
            "address":"10 Moonstone Byway Toronto ON M2H 3J3",
            "latitude":"43.8014325",
            "longitude":"-79.35439910000002",
            "description":"This is a nice restaurant! This is a nice restaurant! This is a nice restaurant! This is a nice restaurant! This is a nice restaurant! This is a nice restaurant! This is a nice restaurant! This is a nice restaurant! This is a nice restaurant! This is a nice restaurant! This is a nice restaurant!",
            "rating":"4.50",
            "image":"1"
        },
        {  
            "id":"2",
            "name":"DEF",
            "type":"ABC",
            "tel":"",
            "address":"   ",
            "latitude":"",
            "longitude":"",
            "description":null,
            "rating":null,
            "image":null
        }
    ]
    }


## Get Restaurant by Id
[tor.ethanwang.ca/api/restaurants/{id}](tor.ethanwang.ca/restaurants/{id})
GET
param: id

## Post Review
[tor.ethanwang.ca/api/reviews](tor.ethanwang.ca/api/reviews)
POST
param: restaurant_id, user_id, user_name, rating, comment