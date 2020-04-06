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

### Physical installation

![rPi-relay-fan](images/rpi_relay.jpg)