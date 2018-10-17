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
  "error": "none"/error description
}
```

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

## /orders_to_approve [GET]
### Request Body
### Response Body

```
{
  "error": "none" / description of error
  "orders": [ <-- list
    {
      "id": integer, 
      "delivery_type": string (for example, "Ordinary")
      "pickup_type": string (for example, "HomeToHome")
      "receiver": {
        "address": {
          "country": string (for example, "Russia")
          "region": string (for example, "Voronezhskaya Oblast")
          "city": string (for example, "Voronezh")
          "street": string (for example, "Otradnenskaya")
          "building": string (for example, "19")
          "additional_info": (for example, "Available from 9 to 18")
        }, 
        "name": string (for example, "Kirill", 
        "surname": string (for example, "Fedoseev")
        "phone_number": string (for example, "89103476717")
      }, 
      "sender": {
        "address": {
          "country": string (for example, "Russia")
          "region": string (for example, "Republic of Tatarstan")
          "city": string (for example, "Innopolis")
          "street": string (for example, "Universitetskaya")
          "building": string (for example, "1")
          "additional_info": string (for example, "1-411")
        }, 
        "name": string (for example, "Kirill")
        "surname": string (for example, "Fedoseev")
        "phone_number": string (for example, "89103476717")
      },
      "order_status": string (for example, "OnValidating")
      "attached_notes": string
    },
    ...
  ]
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