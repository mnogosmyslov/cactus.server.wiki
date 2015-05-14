# Doc for Auth API

**LOGIN URL**: "/api/authentication/login" _[for local project: http://localhost:8080/server/api/authentication/login]_

**Parameters**:
* username
* password

**Send POST request with parameters:**
![](https://monosnap.com/file/meHcmX4v47P7VGqbBUiRfHZRcvCtcG.png)]

**Now server autorized your user account and give access to other API.**


***

To check authorization, send GET request to [http://localhost:8080/server/api/authentication/check]
![](https://monosnap.com/file/rf6dAmOEZRKpVCoJfkwVOauvpUTGxN.png)


***


**ACHTUNG! IMPORTANT!** When user logging out he must be unauthorized from the server. To unauthorize a user use the same url as for the authorization, but with **DELETE** HTTP request **without** username and passwords fields attached to it.