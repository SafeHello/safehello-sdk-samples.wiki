


/events [get] event[]
/events/{id} [get] *
/events [post] *
/events/{id}/receivers [post]

# Create Token for client
***
Creates an ephemeral token that can be used by a single client within the scope of the customer account.


## Authentication

Requires customer global API token

## URL

[POST] /auth/tokens

## Request Object
| Field         | Type          | Description |
| ------------- | ------------- | ----------- |
| userId.       | string  | The user identification that will be used to reference that client in subsequent calls using the return value. This must be a unique identifier within the customer system. There are no requirements on the type of id used. It could be a UUID, GUID, Email, integer. As long as it can serialize into a string it will work.   |

## Example Request 

`
{
    "userId": "3984fa16-db8e-4bc2-989e-a58409781e64"
}
`
## Response Object
| Field         | Type          | Description |
| ------------- | ------------- | ----------- |
| token         |  string       | This is case sensitive. Do not change the casing of this value.       |

## Example Response
`
{
"token": "01G7D3CGH26T2EHDPW5YKDFFJX"
}
`
