Authenticating against LotWing API:

**BASE_URL**: `https//app.lotwing.com`

We utilize "JWT" to authenticate each request against a known user. All development can be done against production, using a "Test Dealership".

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

This token will last for `n` hours, so we will need to discuss reauthentication strategies (Alex + Dietmar + Adwoa)

------------------------------------
To interact with data

For resource `Vehicle`
```
Method: GET
Endpoint: `/api/vehicles`
Headers:
  Content-Type application/x-www-form-urlencoded
  Authorization Bearer <JWT_TOKEN>
```
If successful the server will respond:

```
  {
    [
      {vehicle}, 
      {vehicle}
    ]
    
  }
```

Other vehicle endpoints are:

GET /vehicle/:id


------------------------------------
To "draw" shapes on a map. We have a few non-RESTful resource endpoints. These will give you all shapes (Buildings, Parking Lot, parking spaces) for the current dealership

`GET /api/shapes/parking_lots`

`GET /api/shapes/buildings`

`GET /api/shapes/parking_spaces`
  This endpoint gives you parking spaces in the following format:
  ```
     { 

       new_vehicle_occupied_spaces:[{PARKING_SPACE},{PARKING_SPACE},{PARKING_SPACE}],
       used_vehicle_occupied_spaces:[{PARKING_SPACE},{PARKING_SPACE},{PARKING_SPACE}],
       empty_parking_spaces:[{PARKING_SPACE},{PARKING_SPACE},{PARKING_SPACE}]

     }
  ```

  This will allow you to render parking spaces on a map and indicate whether or not they have a vehicle currently in them.


`GET /api/shapes/:id`
  - This will give you the current info about any parking space. This includes what vehicle is contained, the events associated (note, tag, test drive, etc)

------------------------------------

To "move" a vehicle to a new parking space you create a "Tag". Creating a tag has a few components to it. The endpoint you'll want to use is
```
  Method: POST
  Endpoint: /api/tags
  Headers:
    Content-Type application/json
  Body:
    {
      "tag": {
        "vehicle_id": 12,
        "shape_id": 8
      },
      "event": {
        "event_type": {EVENT_TYPE},
        "event_details": {FREE TEXT FIELD}
      }
    }
 ```
 - This endpoint expects the following parameters
   - `vehicle_id` (which vehicle is this)
   - `shape_id` (which parking space is this)
   - `event_type` (is it a "tag", "note", "test drive", etc)
   - `event_details` (for notes/test drives/etc, leave a comment here)

  `EVENT_TYPE` will be one of:
  'tag', 'note', 'test_drive', 'fuel_vehicle', 'odometer_update', 'photo_update', 'write_up', 'mark_sold'

  On success you will get the following JSON:
  ```
    {
      status: 200,
      parking_space: {PARKING_SPACE}
      vehicle: {VEHICLE}
    }
  ```
  This information should be enough to determine the new parking space and its appropriate state (based on the vehicles `is_used` boolean value.

------------------------------------

To update an event I.E. end a test drive, you would hit the following endpoint
```
  Method: PUT
  Endpoint: /api/events/:id
  Headers:
    Content-Type application/json
  Body:
    {
      "acknowledged": {true/false},
      "event_details": {FREE TEXT FIELD},
    }
 ```
 - This endpoint can update a single event record, as decided by the :id attribute. This is the database id of the event in question
   
On success you will receive the event that has been updated w/ new attributes for rendering or other
  


------------------------------------

### Stock Numbers
There are two endpoints to facilitate stock number interactions.
```
  Method: GET
  Endpoint: /api/vehicles/stock_numbers
  Headers:
    Content-Type application/x-www-form-urlencoded
    Authorization Bearer <JWT_TOKEN>
 ```
 - This endpoint will return an array of all stock numbers associated with the dealership that the user is currently logged in as. Note this is a rolling list that gets updated every night during the data sync. It should match the same data coming out of the `/api/vehicles` index endpoint.
   
To fetch a vehicle based on a unique stock number:
```
  Method: GET
  Endpoint: /api/vehicles/stock_numbers/{stock_number_here}
  Headers:
    Content-Type application/x-www-form-urlencoded
    Authorization Bearer <JWT_TOKEN>
 ```

On success you will get JSON that represents a vehicle:
  ```
    {
      id: 200,
      vin: {vin},
      make: {make},
      stock_number: {stock_number_here}
      ...,
      ...,
      is_used: true
    }
  ```
