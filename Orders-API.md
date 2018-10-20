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