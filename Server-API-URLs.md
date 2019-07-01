##### All api functions must be called with GET method
|URL|required parameters|optional parameters|response|success response data|
|---|-------------------|-------------------|--------|---------------------|
|`/login`|username, password||json: models.Response|logged in user as “models.Account” object|
|`/sign_up`|username, password||json: models.Response|signed up user as “models.Account” object|
|`/shop/search`|token|search, type|json: models.Response|list of cards as a HashMap|
|`/collection/search`|token|search, type|json: models.Response|list of cards as set|
