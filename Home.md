Welcome to the HA-card-RTSP wiki!
=========CARD==HA==RTSP======= Sonoff GK-200MP2-B=========
type: custom:webrtc-camera
url: rtsp://xxxxxxxx:xxxxxxxxx@192.168.1.98:554/av_stream/ch0
mode: webrtc,webrtc/tcp,mse,hls,mjpeg
media: video,audio
server: http://192.168.1.49:1984/
ui: true
digital_ptz:
  mouse_drag_pan: true
  mouse_wheel_zoom: true
  mouse_double_click_zoom: true
  touch_drag_pan: true
  touch_pinch_zoom: true
  touch_tap_drag_zoom: true
  persist: true
title: Vhodnaya camera
poster: https://home-assistant.io/images/cast/splash.png
muted: true
intersection: 0.75
background: true
shortcuts:
  - name: Record
    icon: mdi:record-circle-outline
    service: switch.toggle
    service_data:
      entity_id: switch.camera_record
entity: camera.yi_hack_s_xxxxxxxx_cam
ptz:
  service: yi_hack.ptz
  data_left:
    entity_id: camera.yi_hack_s_xxxxxxxxx_cam
    movement: left
    travel_time: 0.3
  data_right:
    entity_id: camera.yi_hack_s_xxxxxxxxx_cam
    movement: right
    travel_time: 0.3
  data_up:
    entity_id: camera.yi_hack_s_xxxxxxxx_cam
    movement: up
    travel_time: 0.3
  data_down:
    entity_id: camera.yi_hack_s_xxxxxxxx_cam
    movement: down
    travel_time: 0.3
