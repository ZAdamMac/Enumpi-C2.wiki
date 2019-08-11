Fundamentally we have two distinct APIs, or at least two sets of API functions:
1. Endpoints for the necessary C2 to the Enumpi Sensor(s), and;
2. Endpoints to service the administrative control panel.

# C2 Endpoints
*Special Note: the final goal will be to have the C2 endpoint* paths *be configurable on the server side. These names are for reference only; actual paths may be arbitrarily different in deployed systems*.

## Control
The `Control` Endpoint is the primary C2 endpoint and has the following methods:
- **GET**: Retrieve a json-encoded command packet.
- **PUT**: Allow the sensor to return a heartbeat packet containing state information or other messages.

The control endpoint should require OAUTH authentication in order to identify specific sensor devices, and should be able to issue device-specific commands. There'll also need to be a standard for what the C2 envelope actually looks like.

## Authenticate
This endpoint should be used to get an expiring token for future requests. It's a custom implementation and may be subject to revision over time as security flaws become obvious.
- **GET** - request a challenge from the server, which is used as part of the authentication process.
- **PUT** - submit a completed challenge - this is based on a few factors, including the original challenge. Returns a JWT consisting of a token string and the expiry date for the token (so that the sensor would know to request a new one).
- **DELETE** - deauthenticate a token. A well-behaved dispatcher should do this on its own.

## Config
This is an authenticated endpoint that pulls over any necessary configuration information for a sensor device on this server's network. Without authentication will return a path to the auth endpoint. With authentication, return all endpoints and any other config state needed. This path should either be not-configurable, or the Sensor will need a way to have its location pre-set.

## File
This endpoint should require both authentication and a valid transfer request (sensors should never be able to place unrequested files!)
- **GET** download the requested file based on some sort of identifier provided in addition to the authentication data.
- **PUT** upload a file. The server should only accept the file if the provided cataloguing envelope is valid and the sensor is authenticated.
- **DELETE** used for the sensor to indicate that a file request failed - either the file doesn't exist or is otherwise nontransferable. Should accept - and log - a reason message.

# UI API Endpoints
*Optionally, these endpoints could be made to be available from localhost only (to help with the masking function in the release version*
## Authenticate User
A basic auth portal used to gate the rest of the functions here.

## User Management
- *PUT* from an authenticated admin account, add a new user account to the system.
- *PATCH* from an authenticated admin account, or the user being affected, save modifications to user parameters.
- *DELETE* from an authenticated admin account, completely remove an account.
- *GET* from an authenticated admin account, list all accounts and their parameters.

## Sensor Management
- *PUT* grant the server-side authentication for a sensor to be allowed to authenticate in, and set some details for management as necessary.
- *PATCH* change parameters about the sensor in question
- *DELETE* remove a sensor from the network's list of included devices. Also revokes any permissions for the sensor.
- *GET* list all sensors and their metrics.

## Command Panel
- *GET* List outstanding commands and any unacknowledged sensor messages.
- *DELETE* remove an outstanding command or sensor message by its ID number
- *PUT* add an outstanding command to the command parser queue.

## File Management
- *GET* Display a list of files, or, if a specific file was sited in the query string, return it as a download.
- *PUT* Upload a file to be downloaded by one or more future sensors.
- *DELETE* remove a file from the server.