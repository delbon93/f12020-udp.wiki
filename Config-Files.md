# Config Files

The server application reads a JSON file named "config.json".

The following is an overview of all keys the server will recognize.
A '/' in the key name refers to JSON nested object structure.
Example: if the key is named 'key1/key2', it refers to the following structure within the config file:

`
{
  "key1": {  
    "key2": value  
  }  
}
`

However, if the key is literally named 'key1/key2' in the JSON file, it will still be recognized:

`
{
  "key1/key2": value
}
`

## Keys

### `configFiles`
###### Type: list of strings
List of paths to other JSON files that will be read just like the main config file. If other files contain different values for keys
in any previously read config file, the values will be replaced by new ones. The main config file will be read completely before
any additional config files are loaded.

### `sessions/lobbyPacketTimeout`
###### Type: float
Time in seconds before a session is no longer considered to be in the lobby after no longer receiving lobby packets.

### `sessions/sessionActiveTimeout`
###### Type: float
Time in seconds before a session is no longer considered to be active after no longer receiving any packets

### `client/udpPort`
###### Type: integer
Port on which the server will listen for UDP packets

### `client/checkingIntervall`
###### Type: float
Time in seconds, frequency with which the server will check for new best times and database transactions

### `client/stdout`
###### Type: boolean
If true, the server will log to the console

### `client/printIncomingBestTimes`
###### Type: boolean
If true, the server will log any incoming new best times from active sessions. Only does so if client/stdout is set to 'true'.

### `broker/source`
###### Type: string
IP-Address from which the UDP broker will receive incoming UDP packets

### `broker/targets`
###### Type: list of strings
List of IP-Addresses the broker will relay UDP packets to

### `db/connect`
###### Type: object
Connection information to connect to the database. Contains the following keys (all strings):
* #### `host`: name of the database server
* #### `dbname`: name of the database
* #### `user`: username for database login
* #### `password`: password for database login
