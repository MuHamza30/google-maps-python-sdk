
# Custom Query Parameter



Documentation for accessing and setting credentials for apiKey.

## Auth Credentials

| Name | Type | Description | Getter |
|  --- | --- | --- | --- |
| key | `str` | - | `key` |



**Note:** Auth credentials can be set using `CustomQueryAuthenticationCredentials` object, passed in as named parameter `custom_query_authentication_credentials` in the client initialization.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```python
from googlemapsplatformcoreapis.googlemapsplatformcoreapis_client import GooglemapsplatformcoreapisClient
from googlemapsplatformcoreapis.http.auth.custom_query_authentication import CustomQueryAuthenticationCredentials

client = GooglemapsplatformcoreapisClient(
    custom_query_authentication_credentials=CustomQueryAuthenticationCredentials(
        key='key'
    )
)
```


