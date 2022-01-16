### Status

Get board status and supported frequency intervals.

```
curl -u admin:dinrik18 -v http://192.168.1.219/status

< HTTP/1.1 200 OK
< Content-Type: application/json; charset=UTF-8
< Content-Length: 111
< Connection: close
{
	"status": "IDLE",
	"chipTemperature": 15,
	"lora": {
		"minFreq": 137,
		"maxFreq": 525
	},
	"fsk": {
		"minFreq": 137,
		"maxFreq": 525
	}
}
```

### LoRa RX start

Start receiving LoRa frames. All received frames will be stored in memory. In order to read them, use ```/rx/pull``` or ```/rx/stop``` REST calls.

```
curl -u admin:dinrik18 -X POST -H "Content-Type: application/json" -v http://192.168.1.19/lora/rx/start \
$    -d '{ \
$            "freq": 433.125, \
$            "bw": 500.0, \
$            "sf": 9, \
$            "cr": 7, \
$            "syncWord": 18, \
$            "preambleLength": 8, \
$            "gain": 0, \
$            "ldro": 0 \
$       }' \

< HTTP/1.1 200 OK
< Content-Type: application/json; charset=UTF-8
< Content-Length: 20
< Connection: close

{
	"status": "SUCCESS"
}

or

{
	"status": "FAILURE",
	"failureMessage": "unable to start lora"
}
```

### FSK and OOK RX start

These 2 modulations use the same configuration to start. Just change ```fsk``` URL to ```ook``` to receive on-off keying modulation.

```
curl -u admin:dinrik18 -X POST -H "Content-Type: application/json" -v http://192.168.1.19/fsk/rx/start \
$    -d '{ \
$          "freq": 433.125, \
$          "br": 4.8, \
$          "freqDev": 5.0, \
$          "rxBw": 125.0, \
$          "syncWord": "12AD", \
$          "preambleLength": 8, \
$          "sh": 0, \
$          "gain": 0 \
$       }' \

< HTTP/1.1 200 OK
< Content-Type: application/json; charset=UTF-8
< Content-Length: 20
< Connection: close

{
	"status": "SUCCESS"
}

or

{
	"status": "FAILURE",
	"failureMessage": "unable to start fsk"
}
```

### Pull

All received messages can be periodically pulled from r2lora using method ```/rx/pull```. After each pull received messages deleted from the memory.

```
curl -u admin:dinrik18 -v http://192.168.1.219/rx/pull

< HTTP/1.1 200 OK
< Content-Type: application/json; charset=UTF-8
< Content-Length: 148
< Connection: close

{
	"status": "SUCCESS",
	"frames": [
		{
			"data": "CAFE",
			"rssi": -121.75,
			"snr": -5.75,
			"frequencyError": -729.8089,
			"timestamp": 1641987504
		}
	]
}
```

### RX stop

Despite modulation scheme RX cannot be stopped using single method ```/rx/stop```.

```
curl -u admin:dinrik18 -X POST -v http://192.168.1.19/rx/stop

< HTTP/1.1 200 OK
< Content-Type: application/json; charset=UTF-8
< Content-Length: 148
< Connection: close

{
	"status": "SUCCESS",
	"frames": [
		{
			"data": "CAFE",
			"rssi": -121.75,
			"snr": -5.75,
			"frequencyError": -729.8089,
			"timestamp": 1641987504
		}
	]
}
```

### LoRa TX

TX should have the same parameters as RX plus actual data to send.

```
curl -u admin:dinrik18 -X POST -H "Content-Type: application/json" -v http://192.168.1.219/lora/tx/send \
$    -d '{ \
$            "freq": 433.125, \
$            "bw": 500.0, \
$            "sf": 9, \
$            "cr": 7, \
$            "syncWord": 18, \
$            "preambleLength": 8, \
$            "data": "cafe", \
$            "power": 10, \
$            "ldro": 0 \
$       }' \

< HTTP/1.1 200 OK
< Content-Type: application/json; charset=UTF-8
< Content-Length: 20
< Connection: close

{
	"status": "SUCCESS"
}

or

{
	"status": "FAILURE",
	"failureMessage": "unable to send"
}
```

### FSK and OOK TX

FSK and OOK TX has the same request except URL part. For OOK it should be ```/ook/tx/send```

```
curl -u admin:dinrik18 -X POST -H "Content-Type: application/json" -v http://192.168.1.19/fsk/tx/send \
$    -d '{ \
$          "freq": 433.125, \
$          "br": 4.8, \
$          "freqDev": 5.0, \
$          "rxBw": 125.0, \
$          "syncWord": "12AD", \
$          "preambleLength": 8, \
$          "sh": 0, \
$          "data": "cafe", \
$          "power": 10 \
$       }' \

< HTTP/1.1 200 OK
< Content-Type: application/json; charset=UTF-8
< Content-Length: 20
< Connection: close

{
	"status": "SUCCESS"
}

or

{
	"status": "FAILURE",
	"failureMessage": "unable to send"
}
```