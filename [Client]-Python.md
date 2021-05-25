## Dependencies

_No dependencies required_

## Using API APP Authentication Library in a python client app

First and foremost import the required files and initialize the library
```python
# make sure to import everything since there are exceptions referenced in this file
from appauth import *

class App(object):
    def __init__(self):
        # during the initialization of the class we must pass the app id and the app key
        # it's up to the developer to keep the app key stored safely
        self._appauth = AppAuthenticationClient(appid, appkey)
```

Now with the library initialized we can start performing requests, the example will use the requests library from python.

The library provides two methods to generate the headers, one method to generate headers for methods as "GET", "HEAD" and "DELETE", that method is `generateHeaderWitoutBody` and for methods "POST", "PATCH" and "PUT" `generateHeaderWithBody`

```python
# a request with body
def loginUser(self, username, password):
        data = {
            'username' : str(username),
            'password' : str(password)
        }

        try:
             headers = self._appauth.generateHeaderWithBody(data, "POST")
        except (InvalidMethod, InvalidBody) as ex:
             print(ex.message)

        r = requests.post(
            url=f"{self._url}/auth/login",
            data=data,
            headers=headers
        )
        # rest of the code

# request without a body
def getEmail(self, id_user):
        try:
             headers = self._appauth.generateHeaderWithoutBody(data, "GET")
        except (InvalidMethod) as ex:
             print(ex.message)

        r = requests.get(
            url=f"{self._url}/user/email",
            params={'id' : id_user},
            headers=self._appauth.generateGetHeader()
        )
        
        # rest of the code
```

## Advanced Usage

The most advanced usage provided by this library as of now is the support for a custom signature the signature a string must be passed in the `customsig` argument (check the table of arguments below)

The default string is `{appid}{method}{timestamp}{nonce}{bodyhash}` for the "POST", "PATCH" and "PUT" methods and `{appid}{method}{timestamp}{nonce}` for the "GET", "HEAD" and "DELETE"

You can rearrange this fields as you wish even placing more text between them for example
```python
sig_str_body = "{method} for: {appid} on {timestamp} with uuid {nonce} with body hash {bodyhash}"
sig_str = "{method} for: {appid} on {timestamp} with uuid {nonce}"
```

As long as the placeholders for `method`, `appid`, `timestamp` and `nonce` are present for all methods and `bodyhash` is present for "POST", "PATCH" and "PUT" it will generate a valid signature, just need to conform with the server signature pattern

### Arguments

Method: `generateHeaderWithBody`
| Argument | Type | Optional | Default | Explanation | 
--- | --- | --- | --- | ---
`body` | `str` or `dic` | False | - | The body of the request, it must be a string or a dictionary.
`method` | `str` | True | "POST" | The method of the request can be one of the following { "POST", "PATCH", "PUT" } , using the incorrect method will result in InvalidMethod
`isjson` | `bool` | True | True | Marks the body as a `dic` if body is `None` this value is ignored
`customsig` | `str` | True | `None` | Uses a custom string for the signature check the advanced usage on how to properly use it

Method: `generateHeaderWithoutBody`
| Argument | Type | Optional | Default | Explanation | 
--- | --- | --- | --- | ---
`method` | `str` | True | "POST" | The method of the request can be one of the following { "GET", "HEAD", "DELETE" } , using the incorrect method will result in InvalidMethod
`customsig` | `str` | True | `None` | Uses a custom string for the signature check the advanced usage on how to properly use it

### Exceptions that can be triggered during the generation of the headers
| Exception | Possible Causes | Explanation |
--- | --- | ---
`InvalidMethod` | Invalid Request Method | We are trying to compare signatures for different method (i.e.: Comparing POST request as GET will trigger this exception)
`InvalidBody` | The body isn't a valid type | The body must be a string or a dictionary in order to perform the authentication