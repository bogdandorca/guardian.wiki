## API
Can be accessed via the */api* access path.

### Users

#### /users

**GET**
```
GET /api/users HTTP/1.1
Content-Type: application/json
Cache-Control: no-cache
```

**POST**
```
POST /api/users HTTP/1.1
Content-Type: application/json
Cache-Control: no-cache

{
    "firstName": "Test",
    "lastName": "User",
    "email": "test.user@nookie.com",
    "password": "secretPass",
    "role": 0
}
```

**PUT**
```
PUT /api/users HTTP/1.1
Content-Type: application/json
Cache-Control: no-cache

{
    "firstName": "Test",
    "lastName": "User",
    "email": "test.user@nookie.com",
    "password": "secretPass",
    "role": 0
}
```


#### /users/:id

**GET**
```
GET /api/users/123123 HTTP/1.1
Content-Type: application/json
Cache-Control: no-cache
```

**DELETE**
```
DELETE /api/users/123123 HTTP/1.1
Content-Type: application/json
Cache-Control: no-cache
```


#### /users/search/:input

**GET**
```
GET /api/users/search/testuser HTTP/1.1
Content-Type: application/json
Cache-Control: no-cache
```


### Stats

#### /stats/users/number

**GET**
```
GET /api/stats/users/number HTTP/1.1
Content-Type: application/json
Cache-Control: no-cache
```
