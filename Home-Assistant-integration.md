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