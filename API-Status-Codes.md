The following are the Swing Watcher return status codes:

| Code   | Status        | Description                              |Resolution    |
| ------ | ------------- |------------------------------- |------------- |
| 200    | OK            | The request was successfully completed.|
| 400    |Bad Request    | The request was invalid.               |Check any missing parameters|
|401     | Unauthorized  |The request did not include an authentication token or the authentication token was expired. | Check if the token is valid or not missing |