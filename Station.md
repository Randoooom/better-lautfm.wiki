# Reference 

## Properties

| Property     | Description                            | Type           | Needs to get loaded using `#fetch` |
|--------------|----------------------------------------|----------------|------------------------------------|
| #name        | Internal LautFM name of the station    | String         | No                                 |
| #displayName | Public name of the station             | String         | Yes                                |
| #description | Description of the station             | String         | Yes                                |
| #djs         | DJ's of the station                    | String         | Yes                                |
| #location    | Location of the station (country etc.) | String or null | Yes                                |
| #color       | HEX-Color of the station               | String         | Yes                                |
| #updatedAt   | Timestamp of last update               | Date           | Yes                                |
| #active      | Active state of the station            | Boolean        | Yes                                |
| #position    | Position in the LautFM-ranks           | Number         | Yes                                |
| #genres      | List of all genres                     | String[]       | Yes                                |

## Getters

| Property     | Description                            | Type           | Needs to get loaded using `#fetch` |
|--------------|----------------------------------------|----------------|------------------------------------|
| #pageUrl     | PageUrl of the station                 | String         | No                                 |
| #streamUrl   | stream url of the station              | String         | No                                 |

## .build
**Description**: **Static** class factory  
**Returns**: Station  
**Parameters**: Object  

## #fetch
**Description**: Fetches the station-data from LautFM  
**Returns**: Station (this)  
**Parameters**: none  
**Example**:  
```ts
const station = new Station('bravefm')
await station.fetch()

// do here stuff with the data
```

Would be the same as:  
```ts
const station = await new Station('bravefm').fetch().then((value) => value)

// do here stuff with the data
```
