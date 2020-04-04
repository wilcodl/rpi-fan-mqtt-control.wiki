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