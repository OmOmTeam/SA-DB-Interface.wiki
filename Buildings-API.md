API reference for the DB Interface. Those are subject to change.

Use `Content-Type: application/json` header when sending requests that expect JSON.

## /add_address [POST]
### Request Body
```
{
  "country": string 
  "region": string
  "city": string
  "street": string, 
  "building": string
  "additional_info": string
}
```

### Response Body
```
{
  "error": "none"/error description
  "address_id": integer
}
```

#### Information
* Implemented

## /add_warehouse [POST]
### Request Body
```
{
  "capacity": integer
  "country": string 
  "region": string
  "city": string
  "street": string, 
  "building": string
  "additional_info": string
}
```

### Response Body
```
{
  "error": "none"/error description
  "warehouse_id": integer
}
```

#### Information
* Implemented


## /get_warehouses [GET]

### Request Body: 
```
```

### Response Body:
```
{
  "error": "none"/error description
  "warehouses": list of objects (can be empty)
  [
   {
     "id": integer 
     "capacity": integer
     "current_load": integer
     "country": string
     "region": string
     "city": string
     "street": string
     "building": string
     "additional_info": string
   }
   ...
  ]
}
```

#### Information
* Implemented