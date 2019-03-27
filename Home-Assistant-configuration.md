Configuring home-assistant to work with yi-hack-v4 is possible by just enabling the [ffmpeg:](https://www.home-assistant.io/components/ffmpeg/) component in your `configuration.yaml` and setting up the [camera.ffmpeg](https://www.home-assistant.io/components/camera.ffmpeg/) component
```
ffmpeg:
camera:
  - platform: ffmpeg
    name: yi_hack_v4
    input: -rtsp_transport tcp -i rtsp://<camera_ip>/ch0_0.h264
```
Obviously if you are using the sd_stream the correct channel is `/ch0_1.h264`.


If you are using `home-assistant` > `0.90.1` we can leverage the brand new [stream:](https://www.home-assistant.io/components/stream/) component.
The ffmpeg component is still needed in order to generate a still image for our [camera.generic](https://www.home-assistant.io/components/camera.generic/) component that we get trough a API call.

enable home-assistant to make API calls to itself
```
  auth_providers:
   - type: trusted_networks
     trusted_networks:
       - 127.0.0.1/32
```
and create two camera entities.
```
camera:
  - platform: ffmpeg
    name: yi_hack_v4_still
    input: -rtsp_transport tcp -i rtsp://<camera_ip>/ch0_0.h264
  - platform: generic
    name: yi_hack_v4
    still_image_url: http://127.0.0.1:8123/api/camera_proxy/camera.yi_hack_v4_still
    stream_source: rtsp://<camera_ip>/ch0_0.h264
```
also make sure you to add the `stream:` component your `configuration.yaml`

a proper MQTT Motion sensor is still in development, but once it's available, assuming you have `mqtt:` already setup, it shoulde as easy as:
```
  - platform: mqtt
    state_topic: "home/yihack_v4/motion_sensor"
    name: "yihack_v4_motion_sensor"
```
