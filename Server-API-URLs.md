|URL|method|required parameters|optional parameters|response|success response data|
|---|------|-------------------|-------------------|--------|---------------------|
|`/login`|GET|username, password||json: models.Response|logged in user as “models.Account” object|
|`/sign_ap`|GET|username, password||json: models.Response|signed up user as “models.Account” object|
|`/shop/search`|GET|token|search, type|json: models.Response|signed up user as “models.Account” object|
