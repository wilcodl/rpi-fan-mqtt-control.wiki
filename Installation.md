### Set up MQTT broker
Todo

### Install script on Raspberry Pi

Install the required Python modules:

```shell
sudo apt install python3-paho-mqtt python3-rpi.gpio python3-yaml
```

Clone the repository:

```shell
sudo apt install git
git clone https://github.com/wilcodl/rpi-fan-mqtt-control.git
```

Create and edit the config file:
```shell
cd rpi-fan-mqtt-control
cp config-example.yml config.yml
vi config.yml
```

Make file executable
```shell
chmod +x fan-*
```

### Home Assistant
https://www.home-assistant.io/integrations/fan.mqtt/

```yaml
mqtt:
  broker: [mqtt-broker-ip]

fan:
  - platform: mqtt
    name: "Mechanische ventilator"
    state_topic: "ha/fan/forced_ventilation/on/state"
    command_topic: "ha/fan/forced_ventilation/on/set"
    speed_state_topic: "ha/fan/forced_ventilation/speed/state"
    speed_command_topic: "ha/fan/forced_ventilation/speed/set"
    qos: 0
    payload_on: "true"
    payload_off: "false"
    payload_low_speed: "low"
    payload_medium_speed: "medium"
    payload_high_speed: "high"
    speeds:
      - low
      - medium
      - high
```

### Physical installation

![rPi-relay-fan](https://raw.githubusercontent.com/wilcodl/rpi-fan-mqtt-control/master/IMG_20200328_215258.jpg)