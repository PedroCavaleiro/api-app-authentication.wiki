## Dependencies

_No dependencies required_

## Using API APP Authentication Library with an Python written server

First and foremost import the required files and initialize the library
```python
# make sure to import everything since there are exceptions referenced in this file
from appauth import *


# during the initialization of the class we must pass a array of tuples containing the APPID and APPKey
# they should have a format like this `[("appid1", "app1key")]`
appauth = AppAuthenticationServer(apps)
```

Now that we have the library initialized we can start using it, the following example is using Flask, but the same principle applies to other servers

```python
@app.route("/auth/login", methods=['POST'])
def login():
    try:
        if not appauth.authenticateApp(request.headers, request.method, dict(request.form)):
            return json.dumps({ "error": "Unknown error authenticating app" }) # something went wrong here
    except (InvalidAppAuthenticationChallenge, AppAuthHeaderNotFound, InvalidMethod, InvalidBody, AppIdNotFound) as ex:
        return json.dumps({ "error": ex.message })
    
    # the rest of the code
```

## Advanced usage

The most advanced usage provided by this library as of now is the support for a custom signature the signature a string must be passed in the `customsig` argument (check the table of arguments below)

The default string is `{appid}{method}{timestamp}{nonce}{bodyhash}` for the "POST", "PATCH" and "PUT" methods and `{appid}{method}{timestamp}{nonce}` for the "GET", "HEAD" and "DELETE"

You can rearrange this fields as you wish even placing more text between them for example
```python
sig_str_body = "{method} for: {appid} on {timestamp} with uuid {nonce} with body hash {bodyhash}"
sig_str = "{method} for: {appid} on {timestamp} with uuid {nonce}"
```

As long as the placeholders for `method`, `appid`, `timestamp` and `nonce` are present for all methods and `bodyhash` is present for "POST", "PATCH" and "PUT" it will generate a valid signature, just need to inform the developers of the client app what signature to use

### Arguments

| Argument | Type | Optional | Default | Explanation | 
--- | --- | --- | --- | ---
`headers` | `dic` | False | - | The headers from the request, the function will extract the needed headers for the authentication
`method` | `str` | True | GET | The method of the request can be one of the following `{ "GET", "HEAD", "DELETE", "POST", "PATCH", "PUT" }` , using the incorrect method will result in `InvalidAppAuthenticationChallenge` or `InvalidMethod`
`body` | `str` or `dic` | True | None | The body of the request, required only if it's one of the following methods `{ "POST", "PATCH", "PUT" }` it must be a string or a dictionary.
`isjson` | `bool` | True | True | Marks the body as a `dic` if body is `None` this value is ignored
`customsig` | `str` | True | `None` | Uses a custom string for the signature check the advanced usage on how to properly use it

### Exceptions that can be triggered during the authentication

| Exception | Possible Causes | Explanation |
--- | --- | ---
`InvalidAppAuthenticationChallenge` | Tempered Headers, Tempered Body, Non Authorized App, Invalid Key | The app id exists but the key is invalid or the headers / body was tempered with thus invalidating the request
`AppAuthHeaderNotFound` | Missing App Auth Headers | The required headers to perform the authentication are missing
`AppIdNotFound` | No such authorized app | There is no authorized app with the provided id
`InvalidMethod` | Invalid Request Method | We are trying to compare signatures for different method (i.e.: Comparing POST request as GET will trigger this exception)
`InvalidBody` | The body isn't a valid type | The body must be a string or a dictionary in order to perform the authentication
 
**Improve Security:** Do not explicitly say to the client the errors `AppIdNotFound` and `InvalidAppAuthenticationChallenge` separately as they can be used to brute force the API output this exceptions separately only if you're in development mode otherwise provide always the `InvalidAppAuthenticationChallenge`