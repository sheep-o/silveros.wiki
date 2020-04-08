# Silver OS API

### `/accounts/login` POST
Login to an SilverOS account. Returns token.

**Request Body**:
`{"username": "admin", "password": "admin"}`
***
### `/accounts/register` POST
Creates a SilverOS account with 

**Request Body**:
`{"email": "test@example.com", "username": "admin", "password": "admin"}`
***
### `/accounts/data` POST
Returns all data on a SilverOS. Requires authentication.
***
### `/global/startup` POST
Returns the startup message.
***
### `/global/version` POST
Returns the latest version of SilverOS.
***

_This list of endpoints is incomplete._