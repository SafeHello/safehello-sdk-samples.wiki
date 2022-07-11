/events/{id} [get] *
/events [post] *
/events/{id}/receivers [post]

# Get Events
***
Gets events for the given context. Current User or Current Account.

## Authentication

Requires customer global API token or a user token

## URL

[GET] /events

## Request Object
| Field         | Type          | Description |
| ------------- | ------------- | ----------- |
| n/a    | n/a  | n/a |

## Example Request 

`
{
    }
`
## Response Object
| Field         | Type          | Description |
| ------------- | ------------- | ----------- |
| events        |  event array  | This is an array of event objects. |
| id            |  UULID        | event identifier used in subsequent calls |
| status        |  string       |  |


## Example Response
```
[
    {
        "id": "01G1A3DAS9V5SQ222E25Y4JCHM",
        "status": "created"
    },
    {
        "id": "01G1A3F3M1WXB9A2J42H265D4H",
        "status": "created"
    }
]
```


# Get Event
***
Gets an event for the given ID in the current authentication context. Current User or Current Account.

## Authentication

Requires customer global API token or a user token

## URL

[GET] /event/{id}

## Request Object
| Field         | Type          | Description |
| ------------- | ------------- | ----------- |
| id            |  UULID        | event identifier used in subsequent calls |

## Example Request 

`
{
}
`
## Response Object
| Field         | Type          | Description |
| ------------- | ------------- | ----------- |
| id            |  UULID        | event identifier used in subsequent calls |


## Example Response
```
[
    {
        "id": "01G1A3DAS9V5SQ222E25Y4JCHM",
        "status": "created"
    },
    {
        "id": "01G1A3F3M1WXB9A2J42H265D4H",
        "status": "created"
    }
]
```