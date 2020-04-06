# Set up MQTT broker
A MQTT broker is necessary to publish the data to. The one I use is Eclipse Mosquitto.

### Install locally
https://mosquitto.org/download/

See the download page for installation options

### Install as Docker
https://hub.docker.com/_/eclipse-mosquitto

See this page how to run Mosquitto as an docker container. I use the simple install:

```shell
sudo docker run -d --name="mosquitto-mqtt" -p 1883:1883 -p 9001:9001 --restart always eclipse-mosquitto
```

# Install script on Raspberry Pi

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

# Physical installation

![rPi-relay-fan](images/rpi_relay.jpg)