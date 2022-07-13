# Delete a User
 

## Authentication
Requires customer global API token

## URL

[DELETE] /users/

## Results
| Code | Description |
| -----| ----------- |
| 204 | Deleted |
| 401 | Authentication Error |

## Request Object
| Field   | Type    | Description |
| ------- | ------- | ----------- |
| userId  | string  | The user identification that will be used to reference that user in subsequent calls using the return value. This must be a unique identifier within the customer system. There are no requirements on the type of id used. It could be a UUID, GUID, Email, integer. As long as it can serialize into a string it will work.   |

## Example Request Object
```json
{
    "userId": "3984fa16-db8e-4bc2-989e-a58409781e64"
}
```

## Response Object
| Field   | Type       | Description |
| ------- | ---------- | ----------- |
| n/a   |  n/a    | n/a      |

## Example Response Object
```json
{
  
}
```
