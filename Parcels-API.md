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
    'id': res[0],
    'status': res[1],
    'reciept_date': res[2],
    'arrival_date': res[3],
    'verify_code': res[4],
    'volume': res[5],
    'height': res[6],
    'width': res[7],
    'depth': res[8],
    'weight': res[9]
  }
}
```
#### Information
* Implemented