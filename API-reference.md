API reference for the DB Interface. Those are subject to change.

Use `Content-Type: application/json` header when sending requests that expect JSON.

Template:

## URL [REQUEST TYPE]
### Request Body
### Response Body
#### Information
* Implemented?

## /register_new_employee [POST]

### Request Body: 
```
{ 
  “login”: string, 
  “password_hash”: string, 
  “role”: integer - role id in the system
}
```

### Response Body:

#### Information
* Implemented
* Available roles:

| id | role |
| --- | --- |
| 1 | Customer
| 2 | SysAdmin
| 3 | TopManager
| 4 | OrderOperator
| 5 | ControllOperator
| 6 | TruckDriver
| 7 | DeliveryOperator
