# API Documentation

## Notes
All API methods accessible to the app are GET methods.   
For responses in JSON, add the "Accept:application/json" header.   

## Category
Path: /api/category   
Sample cURL: curl -X GET -H "Accept:application/json" "http://localhost:8080/directory-service/api/category" | python -m json.tool

Sample Response:
```
[
    {
        "iconPath": null,
        "id": 1,
        "keywords": [
            "Health",
            "Medical",
            "Sick"
        ],
        "name": "Medical"
    },
    {
        "iconPath": null,
        "id": 2,
        "keywords": [
            "Sports",
            "Sport",
            "Footy"
        ],
        "name": "Sports Groups"
    },
    {
        "iconPath": null,
        "id": 3,
        "keywords": [
            "Sports",
            "Sport",
            "Footy"
        ],
        "name": "Aid Services"
    },
    {
        "iconPath": null,
        "id": 4,
        "keywords": [
            "Learning",
            "Education"
        ],
        "name": "Education Centres"
    }
]
```


## ServiceProvider

Path: /api/serviceProvider   
Sample cURL: curl -X GET -H "Accept:application/json" "http://localhost:8080/directory-service/api/serviceProvider" | python -m json.tool   

Sample Response:
```
[
    {
        "category": {
            "iconPath": null,
            "id": 4,
            "keywords": [
                "Learning",
                "Education"
            ],
            "name": "Education Centres"
        },
        "description": "Learn how to English",
        "id": 1,
        "imagePath": null,
        "locations": [
            {
                "hoursOfOperation": [
                    {
                        "days": [
                            "Friday"
                        ],
                        "endTime": "20:00:00Z",
                        "id": 3,
                        "startTime": "18:00:00Z"
                    }
                ],
                "id": 2,
                "latitude": "-33.767714",
                "longitude": "150.830227",
                "name": "The Aengus Kavanagh Education and Equity Centre",
                "postcode": "2770",
                "shopNumber": null,
                "streetName": "Railway Street",
                "streetNumber": "59",
                "suburb": "Mount Druitt",
                "website": null
            }
        ],
        "name": "Language Class",
        "website": null
    },
    {
        "category": {
            "iconPath": null,
            "id": 1,
            "keywords": [
                "Health",
                "Medical",
                "Sick"
            ],
            "name": "Medical"
        },
        "description": "We're here to help you",
        "id": 2,
        "imagePath": null,
        "locations": [
            {
                "hoursOfOperation": [
                    {
                        "days": [
                            "Monday",
                            "Tuesday",
                            "Wednesday",
                            "Thursday",
                            "Friday",
                            "Saturday",
                            "Sunday"
                        ],
                        "endTime": "17:00:00Z",
                        "id": 1,
                        "startTime": "09:00:00Z"
                    }
                ],
                "id": 3,
                "latitude": "-33.769582",
                "longitude": "150.811787",
                "name": "Aboriginal Medical Services Western Sydney",
                "postcode": "2770",
                "shopNumber": null,
                "streetName": "Palmerston Rd (Mount Druitt Village)",
                "streetNumber": "2",
                "suburb": "Mount Druitt",
                "website": null
            }
        ],
        "name": "Free Medical Assistance",
        "website": null
    },
    {
        "category": {
            "iconPath": null,
            "id": 2,
            "keywords": [
                "Sports",
                "Sport",
                "Footy"
            ],
            "name": "Sports Groups"
        },
        "description": "Come and make some new friends",
        "id": 3,
        "imagePath": null,
        "locations": [
            {
                "hoursOfOperation": [
                    {
                        "days": [
                            "Tuesday"
                        ],
                        "endTime": "16:00:00Z",
                        "id": 2,
                        "startTime": "14:00:00Z"
                    }
                ],
                "id": 1,
                "latitude": "-33.767606",
                "longitude": "150.821143",
                "name": "Town Square",
                "postcode": "2770",
                "shopNumber": null,
                "streetName": "Chris Murphy Walk Path",
                "streetNumber": null,
                "suburb": "Mount Druitt",
                "website": null
            }
        ],
        "name": "Hopskotch!",
        "website": null
    },
    {
        "category": {
            "iconPath": null,
            "id": 3,
            "keywords": [
                "Sports",
                "Sport",
                "Footy"
            ],
            "name": "Aid Services"
        },
        "description": "Weekly discussion on aid services",
        "id": 4,
        "imagePath": null,
        "locations": [
            {
                "hoursOfOperation": [
                    {
                        "days": [
                            "Monday",
                            "Wednesday"
                        ],
                        "endTime": "20:00:00Z",
                        "id": 4,
                        "startTime": "18:00:00Z"
                    }
                ],
                "id": 4,
                "latitude": "-33.773077",
                "longitude": "150.810517",
                "name": "Mount Druitt Community Hall",
                "postcode": "2770",
                "shopNumber": null,
                "streetName": "Mount Druitt Rd",
                "streetNumber": "85 - 87",
                "suburb": "Mount Druitt",
                "website": null
            }
        ],
        "name": "Community Discussion",
        "website": null
    }
]
```