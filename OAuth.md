# OAuth 2
The API can use OAuth 2 to validate if a request comes from a trusted client. Currently only the client credentials grant is implemented to authenticate the requests coming from clients in the gym like the check-in client. In the future the other types of grants can easily be implemented if need be because the endpoints already exist and the code is set up in a generic way. However these other grants are not implemented yet because there was no need for them yet.

## Client credentials grant
The client credentials flow is a way for the requesting client to authenticate itself to the API. This grant is only usable by confidential clients. Permissions can be assigned to authenticated clients using the `client:confidential` principal as show below.

```
from pyramid.security import Allow


def __acl__(self):
    return ((Allow, 'client:confidential', 'checkin'),)
```