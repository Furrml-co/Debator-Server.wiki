# API Outline

***

## Authentication
### Initial login (`auth-init`)
#### Description
The initial request used to login to the API for the first time and gain access to a usable token.

#### Request

| Name | Type | Description |
| -- | -- | -- |
| `user` | String | The username of the user signing in. |
| `password` | String | The SHA-512 has of the password of the user signing in. |

#### Response

| Name | Type | Description |
| -- | -- | -- |
| `error` | String | The ID of the error thrown, only present if authentication fails. |
| `token` | String | The authorisation token that should be used for requests, only present if authentication succeeds. |