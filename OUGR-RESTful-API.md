# Overview
The OUGR RESTful API is both a convenient way of extracting data from the server, and a method of pushing historical or live data to the server. Currently there are only three API functions: retrieving a key, retrieving data (in JSON format), and pushing data to the server.

# Using the API
## Getting a Token
To GET a token, simply issue a GET request to `ougr.its.ohio.edu/get_key` with username and password credentials. (Note: OUGR API will only issue a token to admin users)

To retrieve a key using Python, use the following code:
```
#!python3
# GET server token

import requests
import json

page = 'http://ougr.its.ohio.edu/get_key'
username = 'admin_username'
password = 'secret_admin_password'

auth = HTTPBasicAuth(username, password)
req = requests.get(page, auth=auth)
response = json.loads(req.content.decode('UTF-8'))
```

The response contains some information about the token, along with the token string itself. This token can then be used to issue requests for data and to push data to the server. (Note: The token expires after 10 minutes)

## Getting Server Data
To GET parameter data (JSON formatted), simply issue a GET request to `ougr.its.ohio.edu/data` with the following parameters: 
```
'parameter_ids': [<parameter public_id>, <parameter public_id>, ...],
'averages': 0,   # if averages == 1, request will return hourly/ daily averages with min/ max values.
'data_start':<data start timestamp in seconds>,
'data_end': <data end timestamp in seconds>,
'token': <token string retrieved from get_key>
```
To retrieve data using Python, use the following code:
```
#!python3
# GET data from server

import requests
import json

page = 'http://ougr.its.ohio.edu/data'
params = {
    'parameter_ids': [000000000, 111111111, 222222222],
    'averages': 0,
    'data_start': 1605065264,
    'data_end': 1605065464,
    'token': 'aabbccddeeff123456789'
}
req = requests.get(page, params=params)
response = json.loads(req.content.decode('UTF-8'))
```

## Posting Data to the Server
POSTing data functions similarly to GETting data. Simply issue a POST request to `ougr.its.ohio.edu/push` with the following parameters:
```
'parameter_id': <parameter public_id>,
'timestamp': <timestamp in seconds>,
'value': <numeric value>,
'token': <token string retrieved from get_key>
```
To POST data using Python, use the following code:
```
#!python3
# POST data to server

import requests
import json

page = 'http://ougr.its.ohio.edu/push'
params = {
        'parameter_id': 0000000000,
        'timestamp': 1606177219,
        'value': 19,
        'token': 'aabbccddeeff123456789'
}
req = requests.post(page, params=params)
response = json.loads(req.content.decode('UTF-8'))
```