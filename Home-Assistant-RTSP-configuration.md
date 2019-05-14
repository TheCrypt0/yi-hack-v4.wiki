Configuring home-assistant to work with yi-hack-v4 in RTSP is possible by enabling the `ffmpeg`  component in your `configuration.yaml` and setting up a `camera.ffmpeg` entity. The creation of a motion `binary_sensor` is also possible using `MQTT`.

**Note:**
In this configuration, ffmpeg is utilized solely for providing a still_image every 30 seconds.
 `home-assistant` > `0.91.0` is recommended in order to leverage the `stream:` component.
```
stream:
ffmpeg:
camera:
  - platform: ffmpeg
    name: yi_hack_v4
    input: -rtsp_transport tcp -i rtsp://<camera_ip>/ch0_0.h264
```
Obviously if you are using the RTSP  SD stream the correct channel is `/ch0_1.h264`.

Once done, you can easily add your camera to your LoveLace config using a `picture-entity` card:
```
name: Yi Hack v4
type: picture-entity
entity: camera.yi_hack_v4
```
**MQTT Motion Sensor:**

Configure your broker and authentication in the webUI under Configuration > MQTT.  
Assuming you have `mqtt:` already setup, it should be as easy as:
```
binary_sensor:
  - platform: mqtt
    state_topic: "yicam/motion_sensor"
    name: "yihack_v4_motion_sensor"
    payload_on: "motion_start"
    payload_off: "motion_stop"
    device_class: motion
```
The `binary_sensor.yihack_v4_motion_sensor`can be used as a trigger for automations, including calling for `camera.snapshot` and `camera.record` services.  
Beware that the state of a `binary_sensor` still changes from `on` to `off` even if is showed as `Detected` and `Clear` in Lovelace.

home-assistant docs:  
https://www.home-assistant.io/components/ffmpeg/  
https://www.home-assistant.io/components/camera.ffmpeg/  
https://www.home-assistant.io/components/stream/  
https://www.home-assistant.io/components/binary_sensor.mqtt/

