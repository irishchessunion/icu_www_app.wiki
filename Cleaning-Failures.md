We get a lot of InvalidAuthenticityToken errors which happen due to weird Safari behaviour.
Periodically, we should invoke the following code in a console on the server.

```
Failure.where(name: "ActionController::InvalidAuthenticityToken").delete_all
```