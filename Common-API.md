API reference for the DB Interface. Those are subject to change.

Use `Content-Type: application/json` header when sending requests that expect JSON.


## /login [POST]
### Request Body
```
{
  "login": string
  "password_hash": string
}
```

### Response Body
```
{
  "error": "none"/error description
  "access_rights": integer (see below)
}
```

#### Information
* Implemented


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
```
{
  "employee_id": integer
  "error": "none"/error description
}
```

#### Information
* Implemented
* Available roles:

| id | role |
| --- | --- |
| 1 | Customer |
| 2 | SysAdmin |
| 3 | SiteAdmin |
| 4 | TopManager |
| 5 | OrderOperator |
| 6 | ControllOperator |
| 7 | TruckDriver |
| 8 | DeliveryOperator |
| 9 | Blocked |

## /register_customer [POST]

### Request Body: 
```
{ 
  “login”: string, 
  “password_hash”: string
}
```

### Response Body:
```
{
  "error": "none"/error description
}
```
#### Information
* Implemented

## Template:

## /get_access_rights [GET]
### Request Parameters
```
login: string - required
password_hash: string - required
```

### Response Body
```
{
  access_rights: **string**
}
```
#### Information
* Implemented

## /user_by_login [GET]
### Request Parameters
```
login: string
```
### Response Body
```
{
    "error": "none" / error description
    "access_rights_id": integer
    "login": string
    "password_hash": string
}
```
#### Information
* Implemented


## Template:

## URL [REQUEST TYPE]
### Request Body
### Response Body
#### Information
* Implemented?