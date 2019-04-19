Configuring home-assistant to work with yi-hack-v4 is possible by just enabling the [ffmpeg:](https://www.home-assistant.io/components/ffmpeg/) component in your `configuration.yaml` and setting up the [camera.ffmpeg](https://www.home-assistant.io/components/camera.ffmpeg/) component

I recommend using `home-assistant` > `0.91.0` in order to leverage the brand new [stream:](https://www.home-assistant.io/components/stream/) component.
```
ffmpeg:
camera:
  - platform: ffmpeg
    name: yi_hack_v4
    input: -rtsp_transport tcp -i rtsp://<camera_ip>/ch0_0.h264
```
Obviously if you are using the sd_stream the correct channel is `/ch0_1.h264`.
Also make sure you to add `stream:` component to your `configuration.yaml`

Once done, you can easily add your camera to your LoveLace config using a `picture-entity` card:
```
name: Yi Hack v4
type: picture-entity
entity: camera.yi_hack_v4
```

A proper MQTT Motion sensor is still in development, but once it's available, assuming you have `mqtt:` already setup, it should be as easy as:
```
binary_sensor:
  - platform: mqtt
    state_topic: "yicam/motion_sensor"
    name: "yihack_v4_motion_sensor"
    payload_on: "motion_start"
    payload_off: "motion_stop"
    device_class: motion
```
