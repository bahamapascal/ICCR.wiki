# Overview
The root context path for all the ICCR Restful APIs resources is `/iccr/rs`. All responses to HTTP GET operations return JSON objects. All HTTP PUT operations that update server side properties require the payload in JSON format. There are no HTTP POST operations that create new server side objects. The ICCR Restful APIs only uses HTTP POST operations as a means to initiate a longer running action that has intended side effects such as stopping or starting the IOTA IRI or downloading a new IOTA IRI version.

All access of the ICCR Restful API is subject to authorization. Each request to the API must have an HTTP header entry `ICCR-API-KEY` with the value set to the value of the `iccrApiKey` property in the `iccr.properties` file. If a given HTTP request does not have an `ICCR-API-KEY` or if the `ICCR-API-KEY` header value does not match the configured value of the `iccr.properties` `iccrApiKey`, the request will be refused with an HTTP `unauthorized` status code.

Usage notes:

when the ICCR neighbors configuration property is updated, the updated neighbors will be automatically added to the IOTA IRI process;
when the IOTA download operation is done, the IOTA IRI process will be automatically started after download completes;
The ICCR's ReST API is defined by the following resource paths:

# Documentation
## ICCR configurations
### Read ICCR Configurations in bulk

Method : Get

URI : `http(s)://:ip:port/iccr/rs/app/config`

Normal Response codes : `200`

Error response codes : `500, 401`

Request header : `Content-Type : application/json`

Response (bodies) : 
```JSON
{
	"properties": [{
		"key": "iccrPortNumber",
		"value": "14266"
	}, {
		"key": "iotaPortNumber",
		"value": "14265"
	}, {
		"key": "iotaDownloadLink",
		"value": "http://85.93.93.110/iri-1.1.2.3.jar"
	}, {
		"key": "iotaDir",
		"value": "/opt/iota"
	}, {
		"key": "iotaStartCmd",
		"value": "java -jar IRI.jar -p"
	}, {
		"key": "iotaNeighborRefreshTime",
		"value": "10"
	}]
}
```
---
### Read ICCR Configurations individually

Method : Get

URI : `http(s)://:ip:port/iccr/rs/app/config/<config-name>`

Normal Response codes : `200`

Error response codes : `500, 401`

Request header : `Content-Type : application/json`

Response (bodies) : 
```JSON
{
	"key": "iccrPortNumber",
	"value": "14266"
}
```
---
### Update ICCR Configurations' value individually

Method : Put

URI : `http(s)://:ip:port/iccr/rs/app/config/<config-name>`

Normal Response codes : `200`

Error response codes : `500, 401`

Request header : `Content-Type : application/json`

Request body :
```JSON
{
	"key": "iccrPortNumber",
	"value": 14266
}
```

Response body : 
```JSON
{
    "success": true,
    "msg": "properties updated successfully"
}
```
---

### Read ICCR Neighbors` Configurations in bulk

Method : Get

URI : `http(s)://:ip:port/iccr/rs/app/config/iota/nbrs`

Normal Response codes : `200`

Error response codes : `500, 401`

Request header : `Content-Type : application/json`

Response (bodies) : 
```JSON
{
	"key": "iotaNeighbors",
	"nbrs": [{
		"active": true,
		"descr": "David Neighbor Node",
		"key": "david",
		"name": "nbr-David",
		"uri": "udp://192.168.0.0.1:14265",
		"numAt": 0,
		"numIt": 0,
		"numNt": 0
	}, {
		"active": true,
		"descr": "Johan Neighbor Node",
		"key": "johan",
		"name": "nbr-Johan",
		"uri": "udp://192.168.0.0.2:14265",
		"numAt": 0,
		"numIt": 0,
		"numNt": 0
	}, {
		"active": true,
		"descr": "Sebastian Neighbor Node",
		"key": "sebastian",
		"name": "nbr-sebastian",
		"uri": "udp://192.168.0.0.3:14265",
		"numAt": 0,
		"numIt": 0,
		"numNt": 0
	}]
}
```
---
### Update ICCR Configurations' value individually

Method : Put

URI : `http(s)://:ip:port/iccr/rs/app/config/iota/nbrs

Normal Response codes : `200`

Error response codes : `500, 401`

Request header : `Content-Type : application/json`

Request body :
```JSON
{
	"key": "iccrPortNumber",
	"value": 14266
}
```

Request body : 
```JSON
{
	"key": "iotaNeighbors",
	"nbrs": [{
		"key": "do1",
		"name": "do1",
		"descr": "do1",
		"uri": "udp://123.237.239.166:14265",
		"active": true
	}, {
		"key": "do2",
		"name": "do2",
		"descr": "do2",
		"uri": "udp://44.56.171.97:14265",
		"active": true
	}]
}
```
---
## ICCR Control commands
### Execute ICCR control commands

Method : Put

URI : `http(s)://:ip:port/iccr/rs/iccr/cmd/<value>

Possible values: `start, stop, status, restart`

Normal Response codes : `200`

Error response codes : `500, 401`

Request header : `Content-Type : application/json`

Request body : NaN

Response body : 
```JSON
 {
 	"success": true,
 	"msg": "process executed successfully",
 	"properties": [{
 		"key": "resultCode",
 		"value": "0"
 	}, {
 		"key": "restartIccr",
 		"value": "true"
 	}]
}
```
---

## ICCR Control commands
### Execute IOTA IRI control commands

Method : Put

URI : `http(s)://:ip:port/iccr/rs/iccr/cmd/<value>

Possible values: `start, stop, status, restart, delete, removeNeighbors, addNeighbors, deletedb`

Normal Response codes : `200`

Error response codes : `500, 401`

Request header : `Content-Type : application/json`

Request body : NaN

Response body : 
```JSON
 {
 	"success": true,
 	"msg": "process executed successfully",
 	"properties": [{
 		"key": "resultCode",
 		"value": "0"
 	}, {
 		"key": "stopIota",
 		"value": "true"
 	}]
 }
```
---