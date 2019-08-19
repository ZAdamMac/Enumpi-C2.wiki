The Enumpi C2 Platform necessarily relies on a mysql-compatible database in order to track various moving parts, excluding state, which are used both by the administrative UI and the sensor-swarm API.

This document broadly describes the tables of this database, in no particular order, as well as expected operations against the tables.

# TABLE actions
This table contains all the necessary information to populate the command builder UI, and ultimately defines (from the server side) which enumpi commands will be available on this C2.

|column|type|description|
|---|---|---|
|action|VARCHAR| A unique string (ideally human readable) acting as the command word.|
|description|VARCHAR| A special string for printing in the UI that explains the command.|
|dummy_command|VARCHAR| The serialised JSON object of the command, used as a template to populate the command.|

# TABLE clients
This table contains basic descriptive information about registered clients, used for populating the UI, and potentially also for reports.

|column|type|description|
|---|---|---|
|client_id|Char(36)| **Primary Key** - UUID corresponding to the client ID of the client.|
|common_name|VARCHAR| Common (human-readible) name for a given sensor device.|
|placement|VARCHAR| Location of the device.|
|Description|VARCHAR| Space for a blurb regarding the disposition, role, etc of this specific sensor.|
|user_id|INT| **foreign key** - users.user_id corresponding to the user who added the client to the system. |


# TABLE client_grants
This table contains the necessary information to process a client token grant, whether initially or for refresh. It also manages bearer tokens.

|column|type|description|
|---|---|---|
|grant_id|INT AUTO_INCREMENT| **Primary** - An incremental Primary Key for the table|
|client_id|CHAR(36)| **Foreign Key (clients)** - the client to which this key corresponds. Should be a UUID|
|device_code|BLOB| BCrypt-Salted device code hash, used for initial authentication|
|device_code_expiry|TIMESTAMP| Epoch timestamp at which the device code expires.|
|bearer_token_key|BLOB| BCrypt-Salted hash of the key used to encrypt this particular bearer token.
|bearer_token_expiry|TIMESTAMP| Epoch Timestamp at which the bearer token expires.|
|refresh_token_key|BLOB| BCrypt-Salted hash of the key used to encrypt this particular refresh token.|
|refresh_token_expiry|TIMESTAMP| Epoch of the timestamp at which the refresh token would expire. This is effectively the ultimate expiry timestamp unless for some reason device_code_expiry is in the future.|

# TABLE commands
This table holds all commands issued past and present against devices in the swarm. One command is entered per row, but multiple commands may be delivered in a given C2 interrogation.

|column|type|description|
|---|---|---|
|command_id|CHAR(36)|*PRIMARY* serial command ID.
|client_id|CHAR(36)| *FOREIGN* key relating to the `clients` table, denotes which client should receive this command.
|command|VARCHAR|Command string, taken from the valid commands. Foreign key to the `actions` table where those are defined.|
|json_cmd|JSON| The JSON object containing this exact instance of the command and all its corresponding arguments|
|interval|CHAR| ISO interval string.
|time_next|TIMESTAMP| The next time the command should run (gets incremented by interval, if recurring)|
|time_logged|TIMESTAMP| The time at which the command was registered.
|time_sent|TIMESTAMP| The time at which the command in question was sent to the client.
|time_acknowledged|TIMESTAMP|The time at which the client posted back a result from the command.
|msg_id|CHAR(36)| Foreign key to `messages.msg_id`, for the response.

# TABLE Files
|column|type|description|
|---|---|---|
|file_id|CHAR(36)| UUID for this file.
|client_id|CHAR(36) | UUID for the client that originated the file, or to which it is destined.
|filename|VARCHAR| The reported name of the file
|path|VARCHAR| Path on Disk

# TABLE messages
The messages table contains any messages sent by the client to the server, including command responses or alerts.

|column|type|description|
|---|---|---|
|msg_id|CHAR(36)|UUID for the message. **PRIMARY**
|read|BIT|Flag indicating if the message has been read.
|body|NVARCHAR| Body of the returning message from the client.
|time|TIMESTAMP| Timestamp of the moment the message was received.

# TABLE users
This table manages user data (including auth capabilities and access level)

|column|type|description|
|---|---|---|
|user_id| CHAR(36)| UUID corresponding to a given user. **PRMARY**
|username|VARCHAR| Variable-length string granting a user's name.|
|fname|NVARCHAR|Variable-length string granting a user's first name - unicode capable|
|lname|NVARCHAR|Variable-length string granting a user's last name - unicode capable|
|passwd|BLOB|BCrypt-Salted hash of the user's password (creates maximum length limitation)|
|email|VARCHAR|An email address, used for sending off password reset emails.
|force_reset|BIT| If 1, the user should be forced to reset their password on the next successful login.
|bypass|VARCHAR|Bypass token used for password resets.
|bypass_expiry|TIMESTAMP|Timestamp at which the bypass token should reset. This should be very short lived - 24 hours perhaps.|
|bearer_token_key|BLOB| BCrypt-Salted hash of the key used to encrypt this particular bearer token.
|bearer_token_expiry|TIMESTAMP| Epoch Timestamp at which the bearer token expires.|
|refresh_token_key|BLOB| BCrypt-Salted hash of the key used to encrypt this particular refresh token.|
|refresh_token_expiry|TIMESTAMP| Epoch of the timestamp at which the refresh token would expire.
|Access|TINYINT|User access level. The number is parsed out bitwise  to get the state of various permission levels, see below.|

## Understanding User Access Levels:

- First Bit - The user can access the site.
- Second Bit - The user can interrogate the reporting API.
- Third Bit - The user can issue client commands.
- Fourth Bit - the user can issue client grants
- Fifth Bit - The user can add and remove users.