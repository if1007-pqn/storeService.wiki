=== POST /store - cria loja
```
head {
    username (string),
    name (string),
    password (string),
    levels: [ { nextLevel (double), percent (double) } ]
}
```
```
return (
    200,
    400, //invalid format
    500
)
```


=== GET /login - retorna token da loja
```
head {
    username (string),
    password (string)
}
```
```
return (
    200,
    401, //login or password incorrect
    500
)
```
```
200 - (
    string
)
```
=== PUT /levels - atualiza levels de uma loja
```
head {
    token (string),
    levels: [ { nextLevel (double), percent (double) } ]
}
```
```
return (
    200,
    401, // invalid/expired token
    500
)
```

=== GET /purchaseinfo  - Diz a porcentagem de volta atual e a expiração
```
head {
    token (string),
    amount (double)
}
```
```
return (
    200,
    401, //expired/invalid token
    500
)
```
```
200 - (
    {porcent, expiration}
)
```