## /create_parcel [POST]
### Request Body
```
{
  "order_id": integer
  "warehouse_id": integer
  "reciep_date": datestring
  "height": float
  "width": float
  "depth": float 
  "weight": float
}
```
### Response Body
```
{
  "error": "none" / error description
  "parcel_id": integer
}
```
#### Information
* Implemented


### /get_parcel [GET]
### Request Parameters
```
parcel_id: integer
```
### Response Body
```
{
  'error': 'none' / error description
  'parcel': {
    'id': integer,
    'status': string,
    'reciept_date': datestring,
    'arrival_date': datestring,
    'verify_code': string,
    'volume': float,
    'height': float,
    'width': float,
    'depth': float,
    'weight': float
  }
}
```
#### Information
* Implemented