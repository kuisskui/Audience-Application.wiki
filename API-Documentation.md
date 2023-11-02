## Information
This api uses Rest API, and JSON format as data.
HTTP GET method is available on resources.
No authentication is required to access this API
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

}
```

### Type
> A sport program object

id 

- A pk of model

