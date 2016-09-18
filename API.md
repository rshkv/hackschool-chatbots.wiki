# Examples
## General
### Access Token
For anything to work, you need an access token. Ask one of the helpers, they'll give you one. Enter it in your [config.js](https://github.com/rshkv/vbb-bot/blob/master/config.js).

### API
[VBB](http://vbb.de) thankfully provided access to their API. We provided a node module in which we wrote a couple of functions that call the API for you. Before you do anything, make sure you follow the installation instructions (getting node and the packages). Once done, your good to go:
```js
var api = require('./api.js')
api.getStations('rosenthaler')  // This returns a Promise
```

### Promises
JavaScript, asynchronous beauty it is, relies heavily on [Promises](https://spin.atomicobject.com/2016/02/16/how-javascript-promises-work/). We'll explain to you what those are. As a reminder, they work like this:
```js
api.getStations('rosenthaler')
    .then(response => console.log(response))
    .catch(error => console.error(error))
```
Calling `.then(responseHandler)` on a Promise will let the Promise know it should run the `responseHandler` function once it has your data. Calling `.catch(errorHandler)` lets the Promise know it should run the `errorHandler` function if anything goes wrong. You don't need `catch()`, but handling errors is good style 😎. 

## Finding a stop
You can find stops by searching their name:
### Request
```js
var query = 'rosenthaler'
api.getStations(query)
```
### Response
```json
{
  "stopLocationOrCoordLocation": [
    {
      "StopLocation": {
        "LocationNotes": {
          "LocationNote": [
            { "value": "Aufzug", "key": "AT", "type": "A" },
            { "value": "Blindenleitstreifen", "key": "BL", "type": "A" },
            { "value": "Fahrt für Touch&Travel zugelassen", "key": "TT", "type": "A" }
          ]
        },
        "id": "A=1@O=U Rosenthaler Platz (Berlin)@X=13401397@Y=52529778@U=86@L=009100023@B=1@V=3.9,@p=1474013583@",
        "extId": "009100023",
        "name": "U Rosenthaler Platz (Berlin)",
        "lon": 13.401397,
        "lat": 52.529778,
        "weight": 13290,
        "products": 14
      }
    },
    {
      "StopLocation": {
        "LocationNotes": {
          "LocationNote": [
            { "value": "Fahrt für Touch&Travel zugelassen", "key": "TT", "type": "A" }
          ]
        },
        "id": "A=1@O=Rosenthaler Str. (Berlin)@X=13433093@Y=52595857@U=86@L=009134501@B=1@V=3.9,@p=1474013583@",
        "extId": "009134501",
        "name": "Rosenthaler Str. (Berlin)",
        "lon": 13.433093,
        "lat": 52.595857,
        "weight": 1872,
        "products": 12
      }
    },
    "..." 
  ],
  "serverVersion": "1.7-SNAPSHOT",
  "dialectVersion": "1.23"
}
```