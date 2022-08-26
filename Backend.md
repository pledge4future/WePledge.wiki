The backend uses Python 3.9 and Django, Graphene and GraphQL. 

### GraphQL API

1. [Endpoint overview](https://github.com/pledge4future/WePledge/wiki/Backend:-Endpoints)  
2. [User management requests](https://github.com/pledge4future/WePledge/wiki/Backend:-User-Management)  
3. [Working group management requests](https://github.com/pledge4future/WePledge/wiki/Backend:-Working-Group-Management)  
4. [GraphQL Mutations](https://github.com/pledge4future/WePledge/wiki/Backend:-GraphQL-Mutations)  
5. [GraphQL Queries](https://github.com/pledge4future/WePledge/wiki/Backend:-GraphQL-Queries)  
6. [Trouble Shooting](https://github.com/pledge4future/WePledge/wiki/Backend:-Trouble-Shooting)  
7. [Test data](https://github.com/pledge4future/WePledge/wiki/Backend:-Test-data)

For an **up-to-date documentation of the API** open the `./backend/docs/graphdoc/index.html` locally. It might also be useful to look at the [GraphQL API Tests](https://github.com/pledge4future/WePledge/tree/dev/backend/src/emissions/tests) to see how the requests work.

## Django Settings

### User account verification via email

During development the verification token can be either printed in the console of the backend container or be sent via email. This setting can be changed by editing `EMAIL_BACKEND` in [./backend/src/pledge4future/settings.py](https://github.com/pledge4future/WePledge/blob/dev-backend/backend/src/pledge4future/settings.py).

`EMAIL_BACKEND = "django.core.mail.backends.console.EmailBackend"`: Verification token printed in console
`EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'`: Verification through sending email

## Generate API documentation

Generate a [GraphDoc documentation](./graphdoc/index.html) of the current API while the API is running on docker. This requires installing [GraphDoc](https://2fd.github.io/graphdoc/).

```
cd ./backend/
graphdoc -e http://localhost:8000/graphql/ -o ./docs/graphdoc --force
```
