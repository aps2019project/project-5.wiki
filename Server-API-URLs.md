### Authentication functions:
|URL|required parameters|optional parameters|success response data|
|---|-------------------|-------------------|---------------------|
|`/login`|username, password||logged in user|
|`/sign_up`|username, password||signed up user|
|`/profile`|token||logged in user|

### Shop functions:
|URL|required parameters|optional parameters|success response data|
|---|-------------------|-------------------|---------------------|
|`/shop/search`|token|search, type|list of cards as a HashMap|
|`/shop/buy`|token, card_name||logged in user after buying card|
|`/shop/sell`|token, card_name||logged in user after selling card|

### Collection functions:
|URL|required parameters|optional parameters|success response data|
|---|-------------------|-------------------|---------------------|
|`/collection/search`|token|search, type|list of cards as set|

- All of api functions must be called with GET method.
- The result of api functions is a "Response" Object.
- All of api functions except login and sign_up need token for user authentication.
