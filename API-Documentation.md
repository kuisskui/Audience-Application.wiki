## Information
This api uses Rest API, and JSON format as data.
HTTP method is available on resources.
## Routes
### Method 
POST -> IOC: audience/update_audient_info
```
{
    id: 1
    country: TH,
    sport_ids: [ 1, 2, 3 ],
    gender: "M",
    age: 18
}
```

### Type
> An audience object

id 

- A pk of model

country _string_

- ISO 3166-1 - Alpha-2 code

sport_ids _list_

- The integer id list in different sports.

gender _string_

- 'M' as male and 'F' as female

age _integer_

- A number of age

### Method 
GET -> POC: PATH
```
{
    "schedule_list": [
        {
            "datetime": "2021-10-1T00:00:00",
            "sport": [
                {
                    "_id": None,
                    "revision_id": None,
                    "sport_id": 1,
                    "sport_name": "Badminton",
                    "sport_type": [
                        {
                            "_id": None,
                            "revision_id": None,
                            "type_id": 1,
                            "type_name": "Singles",
                            "status": "RECORDED"
                        },
                        {
                            "_id": None,
                            "revision_id": None,
                            "type_id": 2,
                            "type_name": "Doubles",
                            "status": "RECORDED"
                        }
                    ],
                    "is_ceremonies": False,
                    "sport_status": "RECORDED"
                }
            ]
        },
        ]
}
```

### Type
> A sport program object

id 

- A pk of model

