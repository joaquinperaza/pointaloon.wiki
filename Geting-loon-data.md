#### Object loon
Object loon are the interface to provide balloon data.  
Our /loons GET Request provide a collection of loon objects from the active balloons at the sky.
 
Example:  
`{"HBAL020":{"alt":16093.439485009936,"lat":-6.3734,"lng":-78.456,"name":"HBAL020","seen":1500760514,"speed":7,"track":203}, "HBAL044":{"alt":17708.87943331586,"lat":-3.6557,"lng":-61.919,"name":"HBAL044","seen":1500760515,"speed":16,"track":119}, "HBAL051":{"alt":15819.119493788176,"lat":-0.478,"lng":37.6499,"name":"HBAL051","seen":1500760511,"speed":6,"track":270}...
}` 
Properties: 
- alt: height in meters above sea level
- lat: current latitude of the ballon
- lng: current longitude of the ballon
- name: balloon callsign
- seen: unix timestamp of data acquisition
- speed: balloon speed in knots
- track: balloon course in degrees from north

