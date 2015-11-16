### Search Restaurants
GET [http://tor.ethanwang.ca/api/restaurants/search](http://tor.ethanwang.ca/restaurants/search)

@param: keyword

result:
```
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
```


### Get Restaurant by Id
GET [http://tor.ethanwang.ca/api/restaurants/{id}](http://tor.ethanwang.ca/restaurants/{id})

@param: id

Result:
```
{  
    "status":1,
    "info":"success",
    "data":{  
        "id":"1",
        "name":"ABC",
        "type":"DEF",
        "tel":"6471234567",
        "address":"147 Finch Ave W Toronto ON ",
        "latitude":"43.7768036",
        "longitude":"-79.4281451",
        "description":"This is a nice restaurant! This is a nice restaurant! This is a nice restaurant! This is a nice restaurant! This is a nice restaurant! This is a nice restaurant! This is a nice restaurant! This is a nice restaurant! This is a nice restaurant! This is a nice restaurant! This is a nice restaurant!",
        "rating":"4.50",
        "images":[  
            {  
                "id":"1"
            }
        ],
        "menus":[  
            {  
                "id":"1",
                "name":"a",
                "description":"aaa"
            },
            {  
                "id":"5",
                "name":"bb",
                "description":"bbb"
            },
            {  
                "id":"6",
                "name":"cc",
                "description":"ccc"
            }
        ],
        "reviews":[  
            {  
                "id":"1",
                "user_id":"1",
                "user_name":"Yucheng",
                "rating":"5",
                "comment":"Good"
            },
            {  
                "id":"2",
                "user_id":"2",
                "user_name":"Ethan",
                "rating":"5",
                "comment":"Good"
            },
            {  
                "id":"4",
                "user_id":"1",
                "user_name":"Yucheng",
                "rating":"4",
                "comment":"Nice"
            },
            {  
                "id":"5",
                "user_id":"1",
                "user_name":"Yucheng",
                "rating":"4",
                "comment":"Nice"
            }
        ]
    }
}
```

## Post Review
POST [http://tor.ethanwang.ca/api/reviews](http://tor.ethanwang.ca/api/reviews)

param: restaurant_id, user_id, user_name, rating, comment

Result:
```
{  
    "status":1,
    "info":"success",
    "data": []
}
```

## Display a RestaurantImage
GET [http://tor.ethanwang.ca/restaurantImages/{imageId}](http://tor.ethanwang.ca/restaurantImages/{imageId})

Example: <http://tor.ethanwang.ca/restaurantImages/1>

## Display a MenuImage
GET [http://tor.ethanwang.ca/restaurantMenus/{menuId}](http://tor.ethanwang.ca/restaurantMenus/{menuId})

Example: <http://tor.ethanwang.ca/restaurantMenus/5>