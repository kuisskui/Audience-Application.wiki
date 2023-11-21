## Information
This api uses Rest API, and JSON format as data.
HTTP method is available on resources.
## Routes
### Method 
POST -> IOC: /audience/update_audient_info
```
{
    "audience": [{
        id: '1'
        country: TH,
        sport_ids: [ 1, 2, 3 ],
        gender: "M",
        age: 18
    }]
}
```

### Type
> An list of audience object

### Keys' Definition

id _string_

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
GET -> POC: /api/schedule/all
```
{
    "schedule_list": [
        {
            "datetime": "2021-10-1T00:00:00",
            "sport": [
                {
                    "_id": null,
                    "revision_id": null,
                    "sport_id": 1,
                    "sport_name": "Badminton",
                    "sport_type": [
                        {
                            "_id": null,
                            "revision_id": null,
                            "type_id": 1,
                            "type_name": "Singles",
                            "status": "RECORDED"
                        },
                        {
                            "_id": null,
                            "revision_id": null,
                            "type_id": 2,
                            "type_name": "Doubles",
                            "status": "RECORDED"
                        }
                    ],
                    "is_ceremonies": false,
                    "sport_status": "RECORDED"
                }
            ]
        },
        ]
}
```

### Type
> A day object

### Keys' Definition

datetime _string_

- A string of datetime.

sport _list_

- A list of the sport competitions' collection which belongs to each date
sport_id _string_ 

- A distinctive identification number of each sports

sport_type _string_ 

- A list of the specified sport kinds' collection

status _string_ 

- A keyword to inform the current standing of each sport kinds. There are 4 determined status shown below.
    - _CEREMONIES_ An event which occurs on the same day as an opening day or a closing day
    - _COMPETITIVE_ A sport competition for qualification
    - _TROPHY_ A sport competition to determine the medal
    - _RECORDED_ A sport competition to determine the medal that is confirmed to record a final result by a POC Group
    
### Method 
POST -> IOC: /api/schedule/sport
```
{
    "sport_list": [
        {
            "sport_id": 0,
            "sport_name": "Ceremonies",
            "sport_icon": [svg path]
        },
        {
            "sport_id": 1,
            "sport_name": "Football"
            "sport_icon": [svg path]
        },
        {
            "sport_id": 2,
            "sport_name": "Archery"
            "sport_icon": [svg path]
        },
        {
            "sport_id": 3,
            "sport_name": "Artistic Gymnastics"
            "sport_icon": [svg path]
        },
        ...
        ]
}
```

### Type
> An list of sport object

### Keys' Definition

sport_id _string_

- A id of sport id.

sport_name _string_

- A name of the sport.

sport_icon _list_

- An image of the sport.