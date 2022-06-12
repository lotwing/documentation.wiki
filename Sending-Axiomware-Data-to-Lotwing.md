**BASE_URL**: `https//app.lotwing.com`

We utilize "JWT" to authenticate each request against a known user. All development can be done against production, using an "Axiomware User".

The flow is:

1) To log in, the client makes a request:
```
  Method: POST
  Endpoint: /api/auth/login
  Headers:
    Content-Type application/x-www-form-urlencoded
  Params
    email user@fake.com
    password *******
```

If successful, the server responds with JSON in the shape:
```
  {
    "access_token": "JWT_TOKEN",
    "message": "Login Successful"
  }
```

You can test a correct authentication via this endpoint:
```
Method: GET
  Endpoint: /api/auth/test
  Headers:
    Content-Type application/x-www-form-urlencoded
    Authorization Bearer <JWT_TOKEN>
```

Will return:

```
message: "Correct Authentication",
user_info: {
  full_name: {current_user.full_name},
  dealership_name: {current_user.dealership.name}
}
```

------------------------------------
To post beacon/devicce location data:

This endpoint will expect JSON in the following format

```
  Method: POST
  Endpoint: /api/v1/waypoints
  Headers:
    Content-Type application/json
  Body:
    {
      "data": [
       {
        "beacon_id": {ENTER RFID DEVICE ID HERE (STRING)},
        "position":  { "latitude": FLOAT, "longitude": FLOAT },
        "confidence": ""
       },
       {
        "beacon_id": {ENTER RFID DEVICE ID HERE (STRING)},
        "position":  { "latitude": FLOAT, "longitude": FLOAT },
        "closest_ground_station": ""
       }],
    }
 ```
Will return:

```
status: 200
```

**Note**

If you want to include any additional data within each `beacon` json object, that will be helpful for debugging purposes. In the above example `confidence` and `closest_ground_station` are included as examples. You can pass any keys here, the only required keys are `beacon_id` and `position`