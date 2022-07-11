


/events [get] event[]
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

## Example Response
`
{


}
`
