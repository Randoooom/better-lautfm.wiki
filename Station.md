## Constructor
```ts
// Stations are getting constructed by the internal lautfm name
const station = new Station('bravefm')
```

## Properties
| name        	| type     	| initial  	| description                                  	|
|-------------	|----------	|-------	|----------------------------------------------	|
| name        	| string   	| &check; 	| The internal name of the station             	|
| displayName 	| string?  	| &cross;  	| The fixed public display name of the station 	|
| description 	| string?  	| &cross;   	| The description of the station               	|
| djs         	| string?  	| &cross;   	| The dj's of the station                      	|
| location    	| string?  	| &cross;   	| geographical location of the station         	|
| color       	| string?  	| &cross;   	| The station color                            	|
| updatedAt   	| Date?    	| &cross;   	| Timestamp of last updated property           	|
| active      	| boolean? 	| &cross;   	| Station is marked as active                  	|
| position    	| number?  	| &cross;   	| Position in laut.fm Ranking                  	|
| genres      	| string[] 	| &cross;   	| Array of genres                              	|

**Note:** Non initial values are only after calling `Station#fetch()` available.

## Methods
### async fetch() -> Station
This function calls the lautFM station api and requests all remaining data to collect about the specific station.  
The station instance gets immediately updated after this and returns itself.