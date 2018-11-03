## /update_vehicle_location [POST]
### Request Body
```
{
  'vehicle_id': integer
  'latitude': float
  'longitude': float
}
```

### Response Body
```
{
  'error': 'none' / error description
}
```

#### Information
* Implemented
* Forwards information to WebApp at 'http://10.90.138.37:8083/update_position'