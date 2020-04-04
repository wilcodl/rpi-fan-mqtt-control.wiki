### Run
Test version:

```shell
./fan-manual.py
```

MQTT version:

```shell
./fan-mqtt.py
```

Start MQTT deamon with log file:

```shell
python3 -u fan-mqtt.py > fan-mqtt.log &
watch cat fan-mqtt.log
```

### Test through MQTT
https://mosquitto.org/download/

Put fan off

```shell
."c:\Program Files\mosquitto\mosquitto_pub.exe" -h [mqtt-broker-ip] -t ha/fan/forced_ventilation/on/set -m false
```

Get fan speed

```shell
."c:\Program Files\mosquitto\mosquitto_sub.exe" -h [mqtt-broker-ip] -t ha/fan/forced_ventilation/speed/state
```