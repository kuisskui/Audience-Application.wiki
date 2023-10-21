## Information
This api uses Rest API, and JSON format as data.
HTTP GET method is available on resources.
No authentication is required to access this API
## Routes
### Method 
GET: audiences/
```
{
audiences:[
{
countryID: TH,
sportID: [ 1, 2, 3 ]
},
   		{
countryID: US,
sportID: [ 1, 2, 3 ]
},
   	]
}
```
### Type
audiences list

- The object of the audience listed in different audiences.

countryID string

- ISO 3166-1 - Alpha-2 code

sportID list

- The integer id list in different sports.
