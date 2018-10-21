# ALL of the Order Requests, if not specified otherwise, return the following structure:
```
{
  "error": "none" / description of error
  "orders": [ <-- possibly list
    {
      "id": integer, 
      "delivery_type": string (for example, "Ordinary")
      "pickup_type": string (for example, "HomeToHome")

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

      "order_status": string (for example, "OnValidating")
      "attached_notes": string
    },
    ...
  ]
}
```

## /orders [GET]
### Request Body
### Response Body
Standard structure

#### Information
* Implemented

## /get_order_by_id [GET]
### Request Body
```
{
    'order_id': integer
}
```
### Response Body
Standard structure

#### Information
* Implemented

## /orders_to_approve [GET]
### Request Body
### Response Body
Standard structure

#### Information
* Implemented

## /add_order [POST]
### Request Body
There are several variations of possible request bodies for this method. PLEASE, READ IT CAREFULLY:

1. First of all, you **can** provide customer ID:
```
{
    'customer_id': integer?
```
2. You need to provide information about sender, like this:
```
    'sender': {
        'name': string
        'surname' string
        'phone_number': string
        'address': {
            'country': string
            'region': string
            'city': string
            'street': string
            'building': string
            'additional_info': string
        }
    },
```
You can also replace fields 'name', 'surname' and 'phone_number' by field 'id', containing id of the sender, if you know it, AND you can replace all fields in address object by field 'id', containing id of address of sender, if you know it. **NOTE**: you **CAN'T** use this if you don't provide customer_id!

3. Next, you need to provide same information about receiver:
```
    'receiver': {
        'name': string
        'surname' string
        'phone_number': string
        'address': {
            'country': string
            'region': string
            'city': string
            'street': string
            'building': string
            'additional_info': string
        }
    },
```
Note that you CAN'T use id's here.

4. Finally, you need to provide information about order:
```
    'attached_notes': string
    'delivery_type': string
    'pickup_type': string
}
```

### Response Body
```
{
  'order_id': integer
}
```
#### Information
* Implemented, not tested